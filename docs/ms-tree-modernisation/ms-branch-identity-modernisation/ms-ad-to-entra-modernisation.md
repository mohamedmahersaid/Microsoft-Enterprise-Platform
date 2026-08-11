---
id: 'ms-ad-to-entra-modernisation'
title: 'Active Directory Domain Services to Entra ID Cloud-Only Identity Modernisation'
level: 'Enterprise'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Estate Modernisation and End-of-Support'
branch: 'Identity and Device Modernisation'
---

# Active Directory Domain Services to Entra ID Cloud-Only Identity Modernisation

**Level:** Enterprise
**Tree:** [Microsoft Estate Modernisation and End-of-Support](../README.md)
**Branch:** [Identity and Device Modernisation](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Active Directory Domain Services to Entra ID Cloud-Only Identity Modernisation

Most organisations describe this programme as *moving to Entra*, which is misleading in a way that shapes the whole plan badly. Entra ID is **not a cloud version of Active Directory**. It is a different directory with a different protocol surface, and the work is not a migration so much as a **dependency retirement exercise**.

## What actually differs

AD DS speaks **LDAP and Kerberos**, holds a hierarchical structure of OUs, and applies configuration through **Group Policy**. Entra ID speaks **OAuth, SAML, OIDC and SCIM**, is flat with groups and administrative units rather than an OU tree, and configures devices through **Intune**, not GPO.

That means an application authenticating over LDAP or Kerberos does not become an Entra application by moving the user object. It needs a different authentication method, or a compatibility layer — **Entra Domain Services**, which provides managed LDAP and Kerberos in Azure and is a bridge rather than a destination.

## The real sequence

The programme is best understood as four workstreams, and the order matters because each unlocks the next:

1. **Inventory the dependencies on AD itself** — not the users, the *things that need AD*: LDAP-bound applications, Kerberos-authenticated file shares and SQL connections, certificate auto-enrolment, GPO-delivered configuration, printers, and legacy line-of-business systems nobody owns.
2. **Move device management to Intune** and replace GPO with configuration profiles. This is usually the longest workstream and it is where the settings inventory turns out to be much larger than expected.
3. **Re-platform the authentication dependencies** — modern auth for applications that support it, Entra Domain Services or a retained small AD footprint for those that never will.
4. **Retire the domain controllers**, which is the last step and often never fully happens.

## The honest position on the endpoint

**Full cloud-only is achievable for a greenfield or an information-worker estate and frequently is not achievable for an estate with manufacturing, laboratory or legacy systems.** A permanently hybrid outcome, with a deliberately small AD footprint carrying the workloads that genuinely cannot move, is a legitimate architecture and not a failed migration — but it has to be *chosen and documented* rather than arrived at by the programme quietly stalling.

## Where these programmes fail

**Underestimating GPO.** A mature estate has hundreds of settings accumulated over a decade, many of which nobody can explain. Every one needs a decision: reproduce in Intune, drop, or keep on-premises. Skipping this produces devices that are managed on paper and unconfigured in practice.

**Treating Entra Domain Services as the destination.** It is a compatibility layer that keeps legacy authentication working during transition. Building new dependencies on it recreates the problem in a new location.

**Forgetting the certificate estate.** AD CS auto-enrolment silently underpins Wi-Fi, VPN and device authentication, and it is discovered when certificates stop renewing rather than during planning.

## Architecture and flow

```mermaid
flowchart TD
    F["'Moving to Entra' is a misleading frame"] --> F1["Entra is NOT a cloud version of AD"]
    F1 --> F2["Different directory, different protocols"]
    F2 --> F3["The work is DEPENDENCY RETIREMENT, not migration"]
    D["What differs"] --> D1["AD DS: LDAP + Kerberos · OU tree · Group Policy"]
    D --> D2["Entra: OAuth/SAML/OIDC/SCIM · flat + groups + admin units · Intune"]
    D2 --> D3["An LDAP app does not become an Entra app by moving the user object"]
    S["Four workstreams, in this order"] --> S1["1 Inventory what NEEDS AD - not the users"]
    S1 --> S1a["LDAP apps · Kerberos shares and SQL · cert auto-enrolment · GPO · printers · unowned LOB"]
    S --> S2["2 Device management to Intune; GPO -> configuration profiles"]
    S2 --> S2a["Longest workstream; settings inventory larger than expected"]
    S --> S3["3 Re-platform auth dependencies"]
    S3 --> S3a["Modern auth where possible · Entra Domain Services or small retained AD where never"]
    S --> S4["4 Retire domain controllers - last, and often never fully happens"]
    H{"Honest endpoint"} --> H1["Cloud-only: achievable greenfield / information-worker"]
    H --> H2["Often NOT achievable with manufacturing, lab, legacy systems"]
    H2 --> H3["A small deliberate AD footprint is a legitimate ARCHITECTURE"]
    H3 --> H4["...if CHOSEN and documented, not arrived at by the programme stalling"]
    W["Where these fail"] --> W1["Underestimating GPO - hundreds of settings nobody can explain"]
    W1 --> W2["Managed on paper, unconfigured in practice"]
    W --> W3["Treating Entra Domain Services as the DESTINATION"]
    W3 --> W4["It is a bridge; new dependencies on it recreate the problem"]
    W --> W5["Forgetting AD CS auto-enrolment under Wi-Fi, VPN, device auth"]
    W5 --> W6["Discovered when certificates stop renewing"]
```

## Commands

### Command 1

Find accounts carrying SPNs — every one is a Kerberos dependency that will not move by itself

```text
Get-ADObject -LDAPFilter "(objectClass=user)" -Properties servicePrincipalName | Where-Object servicePrincipalName
```

### Command 2

Enumerate every GPO with last-modified date; the oldest are usually the ones nobody can explain

```text
Get-GPO -All | Select-Object DisplayName,CreationTime,ModificationTime | Sort-Object ModificationTime
```

### Command 3

Export the full policy set so each setting can be triaged as reproduce, drop or retain

```text
Get-GPOReport -All -ReportType Xml -Path gpo-inventory.xml
```

### Command 4

Profile the device estate by OS, which determines how much can move to Intune management at all

```text
Get-ADComputer -Filter * -Properties OperatingSystem,LastLogonDate | Group-Object OperatingSystem | Sort-Object Count -Descending
```

### Command 5

List certificate templates — auto-enrolment silently underpins Wi-Fi, VPN and device authentication

```text
Get-CATemplate | Select-Object Name,OID
```

### Command 6

Show device join state in Entra: Azure AD joined, hybrid joined or registered, which is the real progress metric

```text
Get-MgDevice -All -Property DisplayName,TrustType,OperatingSystem | Group-Object TrustType
```

### Command 7

On a client, show its join and registration state, and whether it holds a PRT — the definitive per-device answer

```text
dsregcmd /status
```

### Command 8

Find legacy authentication still in use, which blocks Conditional Access and indicates unmigrated applications

```text
Get-MgAuditLogSignIn -Filter "clientAppUsed eq 'Other clients'" -Top 100 | Select-Object UserPrincipalName,AppDisplayName,CreatedDateTime
```

## Automation scripts

### Get-AdDependencyInventory.ps1

```powershell
# Inventories what DEPENDS ON Active Directory, which is the actual scope of a
# cloud-only programme. Counting users tells you nothing: users move trivially.
# The programme length is set by LDAP apps, Kerberos SPNs, certificate templates
# and the GPO estate - and every one of those is discovered late by default.
[CmdletBinding()]
param(
    [string]$OutDir = 'ad-dependencies'
)
$ErrorActionPreference = 'Stop'
New-Item -ItemType Directory -Path $OutDir -Force | Out-Null
$summary = New-Object System.Collections.Generic.List[object]

function Add-Finding($area, $count, $note) {
    $summary.Add([pscustomobject]@{ Area = $area; Count = $count; Note = $note })
}

try {
    Import-Module ActiveDirectory -ErrorAction Stop

    # 1. Kerberos service dependencies
    $spns = Get-ADObject -LDAPFilter '(servicePrincipalName=*)' -Properties servicePrincipalName, objectClass
    $spns | Select-Object Name, objectClass, @{n='SPNs';e={$_.servicePrincipalName -join ';'}} |
        Export-Csv "$OutDir\kerberos-spns.csv" -NoTypeInformation
    Add-Finding 'Kerberos SPNs' @($spns).Count 'Each is a service authenticating by Kerberos - needs modern auth or a retained AD path'

    # 2. Group Policy estate
    Import-Module GroupPolicy -ErrorAction SilentlyContinue
    $gpos = @()
    try { $gpos = Get-GPO -All } catch { Write-Warning 'GroupPolicy module unavailable.' }
    $gpos | Select-Object DisplayName, CreationTime, ModificationTime, GpoStatus |
        Export-Csv "$OutDir\gpo-inventory.csv" -NoTypeInformation
    $stale = @($gpos | Where-Object { $_.ModificationTime -lt (Get-Date).AddYears(-3) })
    Add-Finding 'Group Policy Objects' @($gpos).Count "$($stale.Count) unmodified for 3+ years - these are the ones nobody can explain"

    # 3. Certificate templates (the silently load-bearing one)
    $templates = @()
    try { $templates = Get-CATemplate -ErrorAction Stop } catch { }
    if ($templates) {
        $templates | Export-Csv "$OutDir\certificate-templates.csv" -NoTypeInformation
        Add-Finding 'Certificate templates' @($templates).Count 'Auto-enrolment underpins Wi-Fi, VPN and device auth - discovered when renewals stop'
    }

    # 4. Device estate by OS - determines what Intune can actually manage
    $computers = Get-ADComputer -Filter * -Properties OperatingSystem, LastLogonDate
    $computers | Select-Object Name, OperatingSystem, LastLogonDate |
        Export-Csv "$OutDir\computers.csv" -NoTypeInformation
    $legacy = @($computers | Where-Object { $_.OperatingSystem -and $_.OperatingSystem -notmatch 'Windows (10|11)|Server (2019|2022|2025)' })
    Add-Finding 'Domain-joined computers' @($computers).Count "$($legacy.Count) on legacy OS - these bound the achievable endpoint"

    # 5. Service accounts - the ones that break silently
    $svc = Get-ADUser -Filter 'PasswordNeverExpires -eq $true' -Properties PasswordNeverExpires, Description
    Add-Finding 'Non-expiring accounts' @($svc).Count 'Typically service accounts with unknown consumers'

    Write-Host ''
    Write-Host 'AD DEPENDENCY INVENTORY'
    $summary | Format-Table -AutoSize -Wrap
    $summary | Export-Csv "$OutDir\summary.csv" -NoTypeInformation

    Write-Host ''
    Write-Host 'Programme scope is set by this table, not by the user count.'
    Write-Host 'For each GPO setting decide: reproduce in Intune, drop, or retain on-premises.'
    Write-Host 'Any row you cannot assign an owner to is the row that stalls the programme.'
}
catch {
    Write-Error "Inventory failed: $($_.Exception.Message)"
    exit 1
}
```

## Lab

**Objective:** Produce the dependency inventory that actually scopes a cloud-only programme, and prove that moving a user object does not move an application authentication dependency.

### Steps

1. Run the dependency inventory against a lab domain and record counts for SPNs, GPOs, certificate templates and legacy-OS devices.
2. Pick one GPO and classify every setting in it as reproduce in Intune, drop, or retain on-premises.
3. Stand up an application that authenticates over LDAP against the domain and confirm it works.
4. Synchronise the user to Entra ID and confirm the user can sign in to a cloud application.
5. Confirm the LDAP application still requires the domain controller and did not become cloud-authenticating.
6. Deploy Entra Domain Services, repoint the LDAP application at it, and confirm it works without your own domain controllers.
7. State explicitly why that is a bridge rather than a destination.
8. Hybrid-join a device, run dsregcmd /status, and identify its join type and PRT state.
9. Query sign-in logs for legacy authentication and identify at least one application that would block Conditional Access.

### Validation

You have counts for the four dependency classes and can state which one determines programme length.,The LDAP application continues to require a domain controller after the user is synchronised, demonstrating that identity sync is not application migration.,Entra Domain Services carries the LDAP application, and you can articulate why building new dependencies on it is wrong.,dsregcmd reports the device join type, and legacy authentication is identified from sign-in logs.

## Operational automation

## Automating the modernisation programme

**Generate the dependency inventory on a schedule, not once at kickoff.** New Kerberos SPNs and GPOs appear during a multi-year programme, and a scope baselined at the start is wrong by the second year.

**Track device join state as the progress metric.** Users synchronised is a vanity number that moves early and means little; hybrid-joined versus Entra-joined device counts track the work that actually retires the domain.

**Alert on new legacy authentication.** Every new LDAP or NTLM dependency introduced during the programme extends it, and catching one at introduction is trivially cheaper than finding it at cutover.

**Report the GPO triage as three counts — reproduced, dropped, retained — rather than a percentage.** The retained count is the one that predicts whether cloud-only is reachable, and it is the number that tends to be quietly omitted.

## Troubleshooting

### Scenario 1: An application broke after the user account was moved to cloud-only

**Likely cause:** The application authenticates over LDAP or Kerberos, which Entra ID does not provide — identity synchronisation does not change an application protocol

**Resolution:** Re-platform the application to modern authentication where it supports it, or place it behind Entra Domain Services or a retained AD footprint; treat this as an application project rather than an identity task

### Scenario 2: Devices are enrolled in Intune but large parts of their configuration are missing

**Likely cause:** GPO settings were never triaged, so configuration that Group Policy was silently delivering has no Intune equivalent

**Resolution:** Export the full GPO report, decide reproduce, drop or retain for every setting, and track the three counts; a device managed on paper and unconfigured in practice is the standard outcome of skipping this

### Scenario 3: Wi-Fi and VPN authentication failed weeks into the programme

**Likely cause:** AD CS auto-enrolment was quietly issuing the device certificates and was not in the dependency inventory

**Resolution:** Inventory certificate templates explicitly and plan a replacement issuance path such as Intune SCEP or PKCS before touching the CA

### Scenario 4: The programme stalled with domain controllers still in place indefinitely

**Likely cause:** A residual set of applications genuinely cannot use modern authentication, and no decision was taken about them

**Resolution:** Make the permanently hybrid outcome an explicit architectural decision with a defined and minimal AD footprint, rather than leaving the programme nominally open — a chosen hybrid endpoint is legitimate, a stalled one is not

### Scenario 5: Conditional Access cannot be enforced for some users

**Likely cause:** Legacy authentication protocols bypass Conditional Access and are still in use by unmigrated clients or applications

**Resolution:** Identify legacy auth from sign-in logs, migrate or retire those clients, then block legacy authentication tenant-wide

### Scenario 6: Entra Domain Services became a permanent dependency with new applications built against it

**Likely cause:** It was adopted as a destination rather than as a transition bridge

**Resolution:** Classify it explicitly as transitional, forbid new dependencies on it in architecture review, and track the count of applications still bound to it as a programme metric that should trend to zero

## Interview questions

### 1. Why is "moving to Entra ID" a misleading description of this programme?

Because Entra ID is not a cloud version of Active Directory, and the framing leads people to plan a migration when the work is dependency retirement. AD DS speaks LDAP and Kerberos, has a hierarchical OU structure and delivers configuration through Group Policy. Entra ID speaks OAuth, SAML, OIDC and SCIM, is flat with groups and administrative units, and configures devices through Intune. So synchronising a user object to the cloud does not make an LDAP-bound application into an Entra application — the application still needs a domain controller, and discovering that after the identity workstream is declared complete is a common and expensive surprise. The scope of the programme is set by what depends on AD: LDAP applications, Kerberos SPNs, certificate auto-enrolment, the GPO estate and unowned line-of-business systems. It is not set by the user count, which is the number most plans lead with.

### 2. What usually determines how long this programme takes?

The Group Policy estate and the residual applications, in that order. A mature domain has hundreds of GPO settings accumulated over a decade, and each one needs an explicit decision — reproduce in Intune, drop, or retain on-premises. That triage is slow because many settings have no current owner and nobody can say what breaks if they are removed, and skipping it produces devices that are enrolled and managed on paper while being unconfigured in practice. The second constraint is applications that will never support modern authentication, typically manufacturing, laboratory or vendor-supplied systems. Those set the achievable endpoint rather than the schedule, which is why the honest answer to how long it takes often includes the phrase never fully.

### 3. Is a permanently hybrid outcome a failure?

No, provided it was chosen. Full cloud-only is realistic for greenfield estates and information-worker organisations, and frequently unrealistic where manufacturing, laboratory or legacy systems exist that cannot use modern authentication and cannot be replaced on any reasonable horizon. A deliberately small AD footprint carrying exactly those workloads, with everything else cloud-native, is a legitimate architecture and I would defend it. What is not legitimate is arriving there by the programme quietly stalling — domain controllers still running, no decision recorded, everyone assuming the migration is still in progress years later. The difference between those two outcomes is entirely documentation: naming the residual workloads, stating why each cannot move, minimising the footprint deliberately, and setting a review date rather than leaving it open.

### 4. What is Entra Domain Services and how should it be positioned?

It is a managed service providing LDAP and Kerberos in Azure without you running domain controllers, and it exists so that legacy applications keep authenticating during a transition. The right position is explicitly transitional — a bridge that buys time for applications to be re-platformed. The failure I would guard against is treating it as the destination, because teams then start building new dependencies against it, which recreates exactly the legacy authentication problem the programme was meant to remove, just in a location where it is somebody else infrastructure. Practically that means classifying it as transitional in the architecture decision record, forbidding new dependencies on it at review, and tracking the count of applications still bound to it as a programme metric that should trend toward zero rather than sitting flat.

## Certification alignment

- SC-300 — Microsoft Identity and Access Administrator
- AZ-800 — Administering Windows Server Hybrid Core Infrastructure
- MD-102 — Endpoint Administrator
- MS-102 — Microsoft 365 Administrator

## References

- Microsoft Learn: Compare Active Directory to Microsoft Entra ID
- Microsoft Learn: Microsoft Entra Domain Services overview and scenarios
- Microsoft Learn: Group Policy analytics and migration to Intune settings catalog
- Microsoft Learn: Block legacy authentication with Conditional Access

## Suggested video search

Active Directory to Entra ID migration cloud-only identity GPO to Intune Entra Domain Services dependency inventory

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
