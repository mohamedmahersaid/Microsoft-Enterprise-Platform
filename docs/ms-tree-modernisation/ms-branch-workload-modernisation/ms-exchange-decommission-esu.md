---
id: 'ms-exchange-decommission-esu'
title: 'On-Premises Exchange Server Decommissioning and Extended Security Updates'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Estate Modernisation and End-of-Support'
branch: 'Workload Modernisation and Decommissioning'
---

# On-Premises Exchange Server Decommissioning and Extended Security Updates

**Level:** Advanced
**Tree:** [Microsoft Estate Modernisation and End-of-Support](../README.md)
**Branch:** [Workload Modernisation and Decommissioning](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# On-Premises Exchange Server Decommissioning and Extended Security Updates

A very large number of organisations have moved every mailbox to Exchange Online and still run an on-premises Exchange server. That server is usually the **highest-risk unpatched system in the estate**, and the reason it is still there is a genuine technical constraint that has to be understood before it can be removed.

## Why the last server exists

When directory synchronisation is in place, **Active Directory remains the authoritative source for mail-related attributes**. Attributes like proxyAddresses and mailNickname are synchronised upward, and historically the **only supported way to edit them was the Exchange management tools** — because the Exchange schema extension and its tooling own those attributes.

So the last Exchange server is retained not to route mail but to **manage recipients**. Teams describe it as *kept for management*, which is accurate and also describes a full Exchange installation with a full attack surface being maintained for an attribute editor.

That mattered enormously because Exchange has been the target of severe, actively exploited vulnerabilities — ProxyLogon and ProxyShell among them — where an internet-reachable unpatched server was compromised at scale. A neglected management server that nobody patches because *it does not do anything* is the worst possible version of this.

## What actually changed

Microsoft now supports managing recipients **without a full Exchange server**, through the **Exchange Management Tools installed in management-only mode**, which provides the cmdlets and schema awareness without the transport and client-access roles. That removes the justification for the last server in most estates.

The sequence is: confirm no mailboxes, public folders or mail-enabled objects remain on-premises; confirm no application relays through it; install the management tools; remove the Exchange server properly through its own uninstaller; and keep the schema and the recipient-management path intact.

## The dependency that actually blocks it

**SMTP relay.** Multifunction printers, monitoring systems, line-of-business applications and backup jobs relay mail through the on-premises server, usually anonymously, usually configured years ago by someone who has left. Removing the server breaks all of them silently — the mail simply stops.

The replacement options each have constraints worth knowing: **direct send** to Exchange Online works for internal recipients only; an **Exchange Online connector** with a static IP handles authenticated relay; **Azure Communication Services or an SMTP relay service** covers high-volume or external cases. Choosing among them requires knowing what each relay client actually sends and to whom, which means measuring the relay traffic before removal rather than after.

## Extended Security Updates

Where removal genuinely cannot happen in time, **ESU** buys patched time for a fee and a limited period. It is a bridge, not a plan, and it should carry an explicit end date and an owner. The failure mode is buying ESU and treating the problem as solved, which converts an urgent risk into a scheduled one that nobody re-examines until the ESU period ends.

## Architecture and flow

```mermaid
flowchart TD
    S["Every mailbox in Exchange Online, one Exchange server still on-premises"] --> S1["Usually the highest-risk unpatched system in the estate"]
    W["Why it exists"] --> W1["With directory sync, AD stays authoritative for mail attributes"]
    W1 --> W2["proxyAddresses, mailNickname synchronised upward"]
    W2 --> W3["Historically only the Exchange tools could edit them supportably"]
    W3 --> W4["So it is retained to MANAGE RECIPIENTS, not to route mail"]
    W4 --> W5["A full Exchange install with full attack surface, kept as an attribute editor"]
    R["Why that is dangerous"] --> R1["ProxyLogon / ProxyShell - severe, actively exploited"]
    R1 --> R2["Worst case: nobody patches it because 'it does not do anything'"]
    C["What changed"] --> C1["Exchange Management Tools in MANAGEMENT-ONLY mode"]
    C1 --> C2["Cmdlets and schema awareness, no transport or client access roles"]
    C2 --> C3["Removes the justification for the last server in most estates"]
    Q["Sequence"] --> Q1["1 Confirm no mailboxes, public folders, mail-enabled objects on-prem"]
    Q1 --> Q2["2 Confirm nothing relays through it"]
    Q2 --> Q3["3 Install management tools"]
    Q3 --> Q4["4 Uninstall Exchange properly - never just power it off"]
    B{"The real blocker: SMTP RELAY"} --> B1["Printers · monitoring · LOB apps · backup jobs"]
    B1 --> B2["Usually anonymous, configured years ago by someone who left"]
    B2 --> B3["Removal breaks them SILENTLY - mail just stops"]
    B3 --> O1["Direct send - internal recipients only"]
    B3 --> O2["EXO connector with static IP - authenticated relay"]
    B3 --> O3["ACS or SMTP relay service - high volume or external"]
    O3 --> M["Choosing requires MEASURING relay traffic first"]
    E["ESU"] --> E1["Buys patched time for a fee, limited period"]
    E1 --> E2["A bridge, not a plan - needs an end date and an owner"]
    E2 --> E3["Failure: buy ESU, treat as solved, revisit when it expires"]
```

## Commands

### Command 1

Confirm no mailboxes remain on-premises before any removal is contemplated

```text
Get-Mailbox -ResultSize Unlimited | Measure-Object
```

### Command 2

Check arbitration and public folder mailboxes, which block removal and are routinely forgotten

```text
Get-Mailbox -Arbitration; Get-Mailbox -PublicFolder -ResultSize Unlimited
```

### Command 3

Count remote mailboxes — these are the objects the management tools continue to administer after removal

```text
Get-RemoteMailbox -ResultSize Unlimited | Measure-Object
```

### Command 4

List receive connectors, where anonymous relay permissions for printers and applications are configured

```text
Get-ReceiveConnector | Select-Object Name,Bindings,RemoteIPRanges,PermissionGroups
```

### Command 5

Identify every device actually relaying through the server in the last week, which is the dependency inventory that matters

```text
Get-MessageTrackingLog -Start (Get-Date).AddDays(-7) -EventId RECEIVE -ResultSize Unlimited | Group-Object ClientIp | Sort-Object Count -Descending | Select-Object -First 30
```

### Command 6

Confirm which servers and roles exist and their patch level before planning

```text
Get-ExchangeServer | Select-Object Name,ServerRole,Edition,AdminDisplayVersion
```

### Command 7

Install management-only tools, which provide recipient management without transport or client access roles

```text
Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /Mode:Install /Role:ManagementTools
```

### Command 8

Review hybrid configuration objects that must be cleaned up as part of a supported decommission

```text
Get-HybridConfiguration; Get-OrganizationRelationship | Select-Object Name,DomainNames
```

## Automation scripts

### Get-SmtpRelayDependencies.ps1

```powershell
# Produces the inventory that decides whether the last Exchange server can be
# removed: WHO is relaying through it. This is the dependency that breaks
# silently on removal - printers, monitoring, backup jobs and line-of-business
# applications simply stop sending mail, and nobody reports it for days.
[CmdletBinding()]
param(
    [int]$Days = 7,
    [string]$OutFile = 'smtp-relay-dependencies.csv'
)
$ErrorActionPreference = 'Stop'

try { Get-ExchangeServer -ErrorAction Stop | Out-Null }
catch { Write-Error 'Run this from the Exchange Management Shell on the on-premises server.'; exit 1 }

Write-Host ("Reading message tracking logs for the last {0} days ..." -f $Days)
$logs = Get-MessageTrackingLog -Start (Get-Date).AddDays(-$Days) -EventId RECEIVE -ResultSize Unlimited |
    Where-Object { $_.Source -eq 'SMTP' -and $_.ClientIp }

if (-not $logs) { Write-Host 'No SMTP receive events found - nothing appears to relay through this server.'; return }

$byClient = $logs | Group-Object ClientIp | Sort-Object Count -Descending

$rows = New-Object System.Collections.Generic.List[object]
foreach ($g in $byClient) {
    $sample = $g.Group | Select-Object -First 1
    $recipients = $g.Group | ForEach-Object { $_.Recipients } | Where-Object { $_ }
    $external = @($recipients | Where-Object { $_ -notmatch '@contoso\\.com$' }).Count
    $name = try { [System.Net.Dns]::GetHostEntry($g.Name).HostName } catch { 'unresolved' }

    $rows.Add([pscustomobject]@{
        ClientIp        = $g.Name
        ResolvedName    = $name
        Messages        = $g.Count
        SampleSender    = $sample.Sender
        ExternalRecips  = $external
        LikelyOption    = if ($external -gt 0) { 'EXO connector or relay service (sends EXTERNAL)' }
                          else { 'Direct send may suffice (internal only)' }
    })
}

$rows | Export-Csv -Path $OutFile -NoTypeInformation

Write-Host ''
Write-Host ("RELAY CLIENTS FOUND: {0}" -f $rows.Count)
$rows | Select-Object -First 20 ClientIp, ResolvedName, Messages, ExternalRecips, LikelyOption |
    Format-Table -AutoSize -Wrap

$externalSenders = @($rows | Where-Object { $_.ExternalRecips -gt 0 })
Write-Host ''
Write-Host ("Clients sending to EXTERNAL recipients: {0}" -f $externalSenders.Count)
Write-Host 'Direct send to Exchange Online delivers to INTERNAL recipients only, so every'
Write-Host 'client above with external recipients needs a connector with a static IP, or a'
Write-Host 'relay service. Getting this wrong means mail silently stops for those senders.'

Write-Host ''
Write-Host 'Each row is an owner conversation before removal, not after.'
Write-Host ("Written to {0}" -f $OutFile)

if ($rows.Count) { exit 1 }
```

## Lab

**Objective:** Establish whether the last Exchange server can be removed by inventorying what actually depends on it, and demonstrate that recipient management survives its removal.

### Steps

1. Confirm no user, arbitration or public folder mailboxes remain on the on-premises server.
2. Run the relay dependency inventory over a week of message tracking logs.
3. Classify each relay client as internal-only or external-sending and choose a replacement path for each.
4. Configure one printer or application to use direct send and verify internal delivery.
5. Configure one external-sending client through an Exchange Online connector with a static IP and verify external delivery.
6. Attempt to modify a remote mailbox attribute using only Active Directory Users and Computers and note the supportability problem.
7. Install the Exchange Management Tools in management-only mode on a separate server.
8. Modify the same attribute using the management tools and confirm it synchronises to Exchange Online.
9. Run the Exchange uninstaller on the last server and confirm recipient management still works afterwards.

### Validation

The relay inventory names specific clients with resolved hostnames rather than reporting a count.,Internal-only and external-sending clients are demonstrably handled by different replacement paths.,Recipient attribute changes made through the management tools synchronise correctly to Exchange Online.,Exchange is removed via its own uninstaller rather than by powering the server off, and recipient management continues to function.

## Operational automation

## Automating the decommission

**Inventory relay clients from message tracking logs, not from memory.** Every relay dependency is recorded in the logs and almost none of them is documented anywhere else, and this is the inventory that determines whether removal is safe.

**Alert on new anonymous relay after the inventory is taken.** A dependency added during the programme extends it, and catching one at creation is trivially cheaper than at cutover.

**Track ESU as a dated risk item with an owner.** Extended Security Updates buy time for a fee; treated as a solution they convert an urgent risk into a scheduled one nobody re-examines until it expires.

**Monitor the remaining server as a security asset, not as an idle one.** A management-only server that nobody patches because it does not do anything is the exact profile of the systems compromised at scale in ProxyLogon and ProxyShell.

## Troubleshooting

### Scenario 1: Printers and scanners stopped emailing after the Exchange server was removed

**Likely cause:** They relayed anonymously through the on-premises receive connector, and nothing replaced it

**Resolution:** Inventory relay clients from message tracking logs before removal, then move internal-only senders to direct send and external senders to an Exchange Online connector with a static IP or a relay service

### Scenario 2: Recipient attributes cannot be edited after removing Exchange

**Likely cause:** Directory synchronisation keeps AD authoritative for mail attributes and the supported tooling was uninstalled with the server

**Resolution:** Install the Exchange Management Tools in management-only mode, which provides the recipient cmdlets without transport or client access roles

### Scenario 3: The Exchange uninstall fails because objects still exist

**Likely cause:** Arbitration mailboxes, public folder mailboxes or mail-enabled objects remain on-premises

**Resolution:** Enumerate arbitration and public folder mailboxes explicitly and migrate or remove them; these are the objects most often missed because ordinary mailbox counts read zero

### Scenario 4: The server was powered off rather than uninstalled and problems followed

**Likely cause:** Exchange configuration remains in Active Directory, leaving orphaned objects and an inconsistent organisation

**Resolution:** Recover the server or use a supported removal path; Exchange must be removed through its own uninstaller so directory configuration is cleaned up

### Scenario 5: Mail from an application began failing intermittently after moving to direct send

**Likely cause:** Direct send delivers to internal recipients only, so any external recipient fails while internal ones succeed — which reads as intermittent

**Resolution:** Move that sender to an Exchange Online connector with a static IP or a relay service, based on whether it sends externally

### Scenario 6: Extended Security Updates were purchased and the server is still present a year later

**Likely cause:** ESU was treated as a resolution rather than as a bridge with an end date

**Resolution:** Record ESU as a dated risk acceptance with a named owner and an expiry that triggers reopening, and report the remaining time as a programme metric

## Interview questions

### 1. Why do organisations still run an Exchange server after moving every mailbox to the cloud?

Because with directory synchronisation in place, Active Directory remains authoritative for mail-related attributes such as proxyAddresses and mailNickname, and historically the only supported way to edit those was the Exchange management tooling, since the Exchange schema extension owns them. So the last server is retained to manage recipients rather than to route mail. Teams describe it as kept for management, which is accurate and also describes maintaining a complete Exchange installation, with its full attack surface, to act as an attribute editor. That matters because Exchange has been the target of severe, actively exploited vulnerabilities — ProxyLogon and ProxyShell — and the worst version of this is a server nobody patches precisely because it does not appear to do anything.

### 2. What actually blocks the removal in practice?

SMTP relay, almost always. Multifunction printers, monitoring systems, backup jobs and line-of-business applications relay mail through the on-premises server, usually anonymously, usually configured years ago by someone who has since left, and documented nowhere. Removing the server breaks every one of them silently — the mail simply stops, and it often takes days before anyone notices a report that did not arrive. The dependency is fully recoverable from message tracking logs, which is the point: it is measurable rather than a matter of asking around. The replacement path then differs per client, because direct send to Exchange Online only delivers to internal recipients, so anything sending externally needs a connector with a static IP or a relay service. Getting that distinction wrong produces a failure that looks intermittent.

### 3. What changed to make removal possible?

Microsoft now supports installing the Exchange Management Tools in management-only mode, which provides the recipient management cmdlets and schema awareness without the transport and client access roles. That removes the technical justification for the last full server in most estates: you keep the ability to manage AD-authoritative mail attributes supportably, and you lose the internet-facing attack surface. The sequence is to confirm no mailboxes, arbitration mailboxes or public folder mailboxes remain, confirm nothing relays through the server, install the management tools, and then remove Exchange through its own uninstaller. That last point matters — the server must be uninstalled properly rather than powered off, because Exchange configuration lives in Active Directory and simply switching it off leaves orphaned objects and an inconsistent organisation that is harder to clean up afterwards.

### 4. How should Extended Security Updates be positioned?

As a bridge with an end date, never as a resolution. ESU buys patched time for a fee over a limited period, which is genuinely useful when removal cannot be completed before support ends — a validation freeze, a dependency that needs a vendor release. The failure mode is buying it and treating the problem as solved, which converts an urgent, visible risk into a scheduled one that nobody re-examines until the ESU period is nearly over and the same time pressure returns. I would record it exactly as a risk acceptance: a named accepting party, the compensating controls, and an expiry that automatically reopens the item. And I would report remaining ESU time as a programme metric, because a number counting down is far more likely to sustain attention than a line in a risk register.

## Certification alignment

- MS-102 — Microsoft 365 Administrator
- SC-200 — Microsoft Security Operations Analyst
- AZ-800 — Administering Windows Server Hybrid Core Infrastructure
- MS-203 — Microsoft 365 Messaging (retired, still the reference body of knowledge)

## References

- Microsoft Learn: Decommission on-premises Exchange servers in a hybrid deployment
- Microsoft Learn: Install Exchange Management Tools in management-only mode
- Microsoft Learn: How to set up a multifunction device or application to send email
- Microsoft Security: ProxyLogon and ProxyShell advisories and Exchange Server ESU

## Suggested video search

Exchange Server decommission last Exchange server management tools SMTP relay Exchange Online connector ProxyShell ESU

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
