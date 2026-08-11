---
id: 'ms-defender-xdr-identity'
title: 'Microsoft Defender XDR and Defender for Identity Active Directory Attack Detection'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Defender, Sentinel and Purview Governance'
branch: 'Defender XDR and Sentinel Operations'
---

# Microsoft Defender XDR and Defender for Identity Active Directory Attack Detection

**Level:** Advanced
**Tree:** [Microsoft Defender, Sentinel and Purview Governance](../README.md)
**Branch:** [Defender XDR and Sentinel Operations](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Microsoft Defender XDR and Defender for Identity

The Defender products are usually described as a suite, which undersells the thing that actually matters. **XDR is a correlation layer**, and its value is not that it detects more but that it **joins signals that individually look benign** into one incident with a narrative.

## What each component sees

**Defender for Endpoint** watches process execution, file and registry activity, and network connections on the device. **Defender for Identity** sits on domain controllers and watches **Active Directory itself** — authentication patterns, directory queries, replication requests. **Defender for Office 365** watches mail and collaboration. **Defender for Cloud Apps** watches SaaS usage and session activity.

Each alone produces alerts that are individually ambiguous. A user opening an attachment is normal. A process spawning PowerShell is normal. A directory enumeration query is normal. An authentication from a new device is normal. **Correlated into a single incident**, those four become a recognisable intrusion, and that correlation is the entire product thesis.

## Why Defender for Identity deserves separate attention

AD attacks are **protocol abuse rather than exploitation**, which means they leave no malware and frequently no failed logins. **Kerberoasting** requests service tickets and cracks them offline — the request itself is a legitimate operation. **Pass-the-hash** and **pass-the-ticket** reuse valid credential material. **DCSync** asks a domain controller to replicate secrets using a legitimate replication API, and to the directory it looks like another DC doing its job. **Golden ticket** forges a TGT with the krbtgt hash and is indistinguishable from real authentication.

No endpoint agent catches these reliably, because nothing malicious executes. They are visible only from the domain controller's own view of authentication behaviour, which is exactly where Defender for Identity sits. That is why it is not simply another sensor.

## Deployment realities

The sensor runs **on the domain controllers**, which makes it a change-controlled deployment on the most sensitive machines in the estate — and coverage must be **every** DC, since one unmonitored controller is where an attacker will happily operate.

Detection quality depends on a **learning period** during which the product baselines normal behaviour, so early alerts are noisier and judging the product in week one is a mistake.

**Honeytoken accounts** — deliberately attractive, never-used accounts — turn enumeration into a high-confidence signal, because any authentication attempt against one is unambiguous.

## Where XDR disappoints

**Licensing determines what correlates.** The unified incident view depends on which Defender workloads you actually own, and a partial estate produces partial correlation — which looks like the product underperforming rather than like a coverage gap.

**Automated investigation and response needs a decided posture.** Full automation acting on a false positive isolates a production server; no automation means the analyst does the triage the product could have done. Choose per device group rather than tenant-wide.

**Incidents still need owners.** Correlation reduces alert volume dramatically and does not answer who responds, and an unowned incident queue behaves exactly like an unowned findings backlog.

## Architecture and flow

```mermaid
flowchart TD
    X["XDR is a CORRELATION layer"] --> X1["Value is not detecting more"]
    X1 --> X2["It is JOINING signals that individually look benign"]
    C["What each component sees"] --> C1["Defender for Endpoint - process, file, registry, network ON THE DEVICE"]
    C --> C2["Defender for Identity - ACTIVE DIRECTORY ITSELF, on the DCs"]
    C --> C3["Defender for Office 365 - mail and collaboration"]
    C --> C4["Defender for Cloud Apps - SaaS usage and sessions"]
    B["Individually benign"] --> B1["User opens an attachment"]
    B --> B2["Process spawns PowerShell"]
    B --> B3["Directory enumeration query"]
    B --> B4["Auth from a new device"]
    B1 --> N["Correlated = a recognisable intrusion with a narrative"]
    B2 --> N
    B3 --> N
    B4 --> N
    I{"Why Identity is not just another sensor"} --> I1["AD attacks are PROTOCOL ABUSE, not exploitation"]
    I1 --> I2["Kerberoasting - requesting service tickets IS legitimate"]
    I1 --> I3["Pass-the-hash / pass-the-ticket - valid credential material"]
    I1 --> I4["DCSync - legitimate replication API; looks like another DC working"]
    I1 --> I5["Golden ticket - forged TGT, indistinguishable from real auth"]
    I5 --> I6["No malware executes, so no endpoint agent catches them reliably"]
    I6 --> I7["Visible only from the DC's own view of authentication behaviour"]
    D["Deployment realities"] --> D1["Sensor runs ON domain controllers - change-controlled, most sensitive machines"]
    D --> D2["Coverage must be EVERY DC - one unmonitored DC is where the attacker works"]
    D --> D3["Learning period baselines normal - judging it in week one is a mistake"]
    D --> D4["Honeytoken accounts turn enumeration into an unambiguous signal"]
    W["Where XDR disappoints"] --> W1["LICENSING determines what correlates - partial estate, partial correlation"]
    W1 --> W2["Looks like underperformance; is a coverage gap"]
    W --> W3["AIR posture must be decided per device group, not tenant-wide"]
    W --> W4["Incidents still need OWNERS - correlation does not answer who responds"]
```

## Commands

### Command 1

List open XDR incidents — the correlated unit, as distinct from the raw alerts beneath them

```text
Get-MgSecurityIncident -All -Property Id,DisplayName,Severity,Status,AssignedTo | Where-Object { $_.Status -ne 'resolved' }
```

### Command 2

Count unowned incidents; correlation reduces volume but does not answer who responds

```text
Get-MgSecurityIncident -All | Where-Object { -not $_.AssignedTo } | Measure-Object
```

### Command 3

Show which Defender workloads are actually producing signal, which reveals coverage gaps directly

```text
Get-MgSecurityAlertV2 -All -Property Id,Title,Severity,DetectionSource | Group-Object DetectionSource | Sort-Object Count -Descending
```

### Command 4

Enumerate every domain controller — Defender for Identity coverage must reach all of them without exception

```text
Get-ADDomainController -Filter * | Select-Object HostName,Site,OperatingSystem
```

### Command 5

Verify the sensor is actually running on each DC rather than merely deployed

```text
Get-Service -Name AATPSensor -ComputerName (Get-ADDomainController -Filter *).HostName -ErrorAction SilentlyContinue | Select-Object MachineName,Status
```

### Command 6

Find privileged accounts carrying SPNs — these are the prime Kerberoasting targets and should be reviewed first

```text
Get-ADUser -Filter {AdminCount -eq 1} -Properties AdminCount,LastLogonDate,ServicePrincipalName | Where-Object ServicePrincipalName
```

### Command 7

List service accounts by password age; old passwords on SPN accounts are what makes offline cracking viable

```text
Get-ADUser -Filter {ServicePrincipalName -like "*"} -Properties PasswordLastSet,ServicePrincipalName | Sort-Object PasswordLastSet | Select-Object -First 20
```

### Command 8

Baseline directory object counts so an enumeration spike has something to be measured against

```text
Get-ADObject -Filter {ObjectClass -eq "user"} -SearchBase (Get-ADDomain).DistinguishedName -Properties msDS-KeyVersionNumber | Measure-Object
```

## Automation scripts

### Test-DefenderIdentityCoverage.ps1

```powershell
# Two questions that decide whether Defender for Identity is actually protecting
# the directory, neither of which a portal dashboard answers directly:
#   1. is the sensor running on EVERY domain controller, including the forgotten one
#   2. which privileged accounts are realistically Kerberoastable right now
[CmdletBinding()]
param(
    [int]$StalePasswordDays = 365,
    [string]$OutFile = 'defender-identity-coverage.csv'
)
$ErrorActionPreference = 'Stop'
Import-Module ActiveDirectory -ErrorAction Stop

$findings = New-Object System.Collections.Generic.List[object]

Write-Host '== 1. Sensor coverage across every domain controller =='
$dcs = Get-ADDomainController -Filter *
Write-Host ("Domain controllers found: {0}" -f @($dcs).Count)

$uncovered = @()
foreach ($dc in $dcs) {
    $svc = $null
    try { $svc = Get-Service -Name 'AATPSensor' -ComputerName $dc.HostName -ErrorAction Stop } catch { }
    $state = if ($svc) { $svc.Status } else { 'NOT INSTALLED' }
    if (-not $svc -or $svc.Status -ne 'Running') {
        $uncovered += $dc.HostName
        $findings.Add([pscustomobject]@{ Type='SENSOR'; Item=$dc.HostName; Detail=$state })
    }
    Write-Host ("  {0,-40} {1}" -f $dc.HostName, $state)
}

if ($uncovered.Count) {
    Write-Warning ("{0} domain controller(s) without a running sensor." -f $uncovered.Count)
    Write-Host '  A single unmonitored DC is where an attacker will operate by preference -'
    Write-Host '  partial coverage of the directory is close to no coverage of the directory.'
}

Write-Host ''
Write-Host '== 2. Kerberoastable privileged accounts =='
$spnUsers = Get-ADUser -Filter { ServicePrincipalName -like '*' } -Properties ServicePrincipalName, PasswordLastSet, AdminCount, MemberOf

foreach ($u in $spnUsers) {
    $ageDays = if ($u.PasswordLastSet) { [int]((Get-Date) - $u.PasswordLastSet).TotalDays } else { 9999 }
    $privileged = ($u.AdminCount -eq 1)
    if ($privileged -or $ageDays -gt $StalePasswordDays) {
        $findings.Add([pscustomobject]@{
            Type   = 'KERBEROASTABLE'
            Item   = $u.SamAccountName
            Detail = "privileged=$privileged passwordAgeDays=$ageDays spns=$(@($u.ServicePrincipalName).Count)"
        })
    }
}

$roastable = @($findings | Where-Object { $_.Type -eq 'KERBEROASTABLE' })
Write-Host ("Accounts with SPNs: {0}   flagged: {1}" -f @($spnUsers).Count, $roastable.Count)
$roastable | Select-Object -First 15 Item, Detail | Format-Table -AutoSize

if ($roastable.Count) {
    Write-Host ''
    Write-Host 'Requesting a service ticket for these is a LEGITIMATE operation, so the'
    Write-Host 'request is not itself suspicious - the cracking happens offline where'
    Write-Host 'nothing observes it. Long, machine-generated passwords or group managed'
    Write-Host 'service accounts remove the attack; detection alone does not.'
}

$findings | Export-Csv -Path $OutFile -NoTypeInformation
Write-Host ''
Write-Host ("Written to {0}" -f $OutFile)
if ($findings.Count) { exit 1 }
```

## Lab

**Objective:** Demonstrate that correlation is the product rather than detection, and that an AD protocol attack is invisible to endpoint telemetry and visible from the domain controller.

### Steps

1. Verify the Defender for Identity sensor is running on every domain controller and identify any that is not.
2. Create a honeytoken account, mark it as such, and confirm it has never been used legitimately.
3. From a workstation, enumerate directory objects and observe whether endpoint telemetry alone flags anything.
4. Attempt authentication against the honeytoken account and confirm a high-confidence alert is raised.
5. Request service tickets for accounts carrying SPNs and observe that the request itself is a normal operation.
6. Review the resulting Defender for Identity alert and note what made it suspicious beyond the request.
7. Trigger a benign-looking sequence across two workloads — a mail event and an endpoint process event — and confirm they correlate into one incident.
8. Compare the alert count with the incident count to quantify the correlation ratio.
9. Check how many open incidents have no assigned owner.

### Validation

Sensor coverage is confirmed per domain controller, with any gap named.,The honeytoken authentication produces an unambiguous alert while ordinary enumeration does not.,The service-ticket request is shown to be a legitimate operation, demonstrating why endpoint agents miss Kerberoasting.,Two separate workload signals appear as a single correlated incident, and the alert-to-incident ratio is measured.,The count of unowned incidents is recorded as a finding.

## Operational automation

## Automating Defender operations

**Alert on sensor coverage, not only on detections.** A domain controller without a running sensor produces no alerts, which looks identical to a quiet domain controller. Coverage has to be measured against the authoritative DC list.

**Deploy honeytokens deliberately and monitor them as high-confidence signals.** An account that no legitimate process ever touches turns ambiguous enumeration into an unambiguous event, and it costs almost nothing to create.

**Set automated investigation posture per device group.** Full automation on a production database server can isolate it on a false positive; no automation anywhere means analysts do triage the product could have done. This is a decision per group with a recorded rationale, not a tenant-wide toggle.

**Route incidents to owners automatically and report the unowned count.** Correlation reduces volume by an order of magnitude and does not answer who responds — an unowned incident queue behaves exactly like an unowned findings backlog.

## Troubleshooting

### Scenario 1: An Active Directory attack was confirmed but no endpoint alert ever fired

**Likely cause:** AD attacks such as Kerberoasting, DCSync and pass-the-ticket are protocol abuse — nothing malicious executes on an endpoint, so endpoint telemetry has nothing to observe

**Resolution:** Deploy Defender for Identity sensors on every domain controller, since these behaviours are only visible from the directory own authentication view

### Scenario 2: Alert volume is very high in the first weeks after deployment

**Likely cause:** The product is still in its learning period and has not yet baselined normal behaviour for the environment

**Resolution:** Allow the learning period to complete before tuning aggressively, and avoid judging detection quality in week one

### Scenario 3: Incidents contain alerts from only one workload despite owning several

**Likely cause:** Correlation depends on which Defender workloads are actually licensed and onboarded; partial coverage produces partial correlation

**Resolution:** Audit which workloads emit signal using alert detection sources, and treat missing workloads as a coverage gap rather than as product underperformance

### Scenario 4: An automated response isolated a production server unnecessarily

**Likely cause:** Automated investigation and response was set to full automation tenant-wide rather than per device group

**Resolution:** Configure automation level per device group, with lower automation on production infrastructure and higher automation on standard user endpoints

### Scenario 5: A domain controller shows no alerts and appears healthy

**Likely cause:** The sensor is not installed or not running, so silence indicates absence of monitoring rather than absence of activity

**Resolution:** Reconcile running sensors against the authoritative domain controller list and alert on any DC without one

### Scenario 6: Correlated incidents accumulate unactioned

**Likely cause:** Incidents have no assigned owner, and correlation reduced volume without establishing responsibility

**Resolution:** Automate assignment by scope or severity and report the unowned incident count as a standing operational metric

## Interview questions

### 1. What is the actual value of XDR over separate security products?

Correlation. Each component sees its own layer — Defender for Endpoint watches process, file and network activity on the device, Defender for Identity watches Active Directory authentication behaviour from the domain controllers, Defender for Office watches mail and collaboration, Defender for Cloud Apps watches SaaS sessions. Individually each produces alerts that are genuinely ambiguous: a user opening an attachment is normal, a process spawning PowerShell is normal, a directory enumeration query is normal, an authentication from a new device is normal. Joined into a single incident, those four become a recognisable intrusion with a narrative an analyst can act on. So the value is not that it detects more things, it is that it turns a stream of individually unactionable alerts into a much smaller number of incidents that carry meaning — which is why the alert-to-incident ratio is the metric worth reporting.

### 2. Why does Defender for Identity need its own sensor on domain controllers?

Because Active Directory attacks are protocol abuse rather than exploitation, so there is nothing for an endpoint agent to observe. Kerberoasting requests service tickets and cracks them offline — the request is a legitimate Kerberos operation and the cracking happens somewhere nothing is watching. Pass-the-hash and pass-the-ticket reuse valid credential material. DCSync asks a domain controller to replicate secrets through a legitimate replication API, and from the directory point of view it looks like another domain controller doing its job. Golden ticket forges a TGT with the krbtgt hash and is essentially indistinguishable from real authentication. None of these drops malware or triggers a failed logon, so they are visible only from the domain controller own view of authentication patterns and directory queries — which is exactly where the sensor sits, and why coverage has to be every DC rather than most.

### 3. What is a honeytoken and why is it disproportionately useful?

A deliberately attractive account that no legitimate process ever uses — an old-looking privileged-sounding account, often with an SPN to make it appear Kerberoastable. Its value is that it converts an ambiguous signal into an unambiguous one. Directory enumeration is a normal operation and generating an alert on it produces noise; an authentication attempt against an account that by construction nobody should ever touch has no benign explanation, so it is high confidence by design rather than by tuning. That makes it one of the cheapest detections available: it costs an account object and a monitoring rule, it produces almost no false positives, and it fires specifically during the reconnaissance phase, which is early enough to matter. I would deploy several across different tiers rather than one.

### 4. What determines whether an XDR deployment actually performs?

Three things, and only one of them is the product. Licensing and onboarding coverage determines what can correlate at all — a tenant owning endpoint and office but not identity gets partial incidents, which reads as the product underperforming when it is really a coverage gap, and the way to see it is to group alerts by detection source and notice which workloads are silent. Sensor coverage on every domain controller matters for the same reason, and an unmonitored DC produces silence that looks exactly like quiet. And ownership: correlation reduces alert volume by an order of magnitude but does not answer who responds, so an unowned incident queue behaves precisely like an unowned findings backlog, which is the same constraint that defeats cost allocation and security triage elsewhere. The product handles the correlation; the organisation still has to handle the routing.

## Certification alignment

- SC-200 — Microsoft Security Operations Analyst
- SC-100 — Microsoft Cybersecurity Architect
- MS-102 — Microsoft 365 Administrator: security and threat management
- AZ-500 — Microsoft Azure Security Technologies

## References

- Microsoft Learn: Microsoft Defender XDR incidents and alert correlation
- Microsoft Learn: Microsoft Defender for Identity sensor deployment and prerequisites
- Microsoft Learn: Defender for Identity honeytoken entity tags
- Microsoft Learn: Automated investigation and response configuration

## Suggested video search

Microsoft Defender XDR unified incidents Defender for Identity kerberoasting DCSync golden ticket honeytoken deployment

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
