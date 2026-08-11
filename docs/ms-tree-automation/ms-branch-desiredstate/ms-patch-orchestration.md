---
id: 'ms-patch-orchestration'
title: 'WSUS, Azure Update Manager and Windows Autopatch Patch Orchestration'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Estate Automation: PowerShell, Graph and Configuration'
branch: 'Desired State and Patch Orchestration'
---

# WSUS, Azure Update Manager and Windows Autopatch Patch Orchestration

**Level:** Advanced
**Tree:** [Microsoft Estate Automation: PowerShell, Graph and Configuration](../README.md)
**Branch:** [Desired State and Patch Orchestration](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# WSUS, Azure Update Manager and Windows Autopatch Patch Orchestration

Patching is the most consequential recurring operation in a Windows estate and the one most often measured wrongly. The number that matters is not *how many updates were installed* but **how much of the estate is currently within its patch SLA, and which machines are not** — because an unmanaged machine reports nothing and therefore looks perfect in any installed-count metric.

## Three products for three different estates

**WSUS** is the on-premises classic: an approval workflow, computer groups, and clients pointed at it by Group Policy. It works, it is being wound down by Microsoft, and its characteristic failure is a database that grows unmaintained until synchronisation and console operations become unusably slow. WSUS needs scheduled cleanup as a first-class task, not an occasional one.

**Azure Update Manager** is the cloud-native successor for servers, covering Azure VMs and — through **Azure Arc** — on-premises and other-cloud machines. It brings maintenance configurations, scheduled patching windows, dynamic scoping by tag, and assessment on demand, with results in the same Azure compliance view as everything else.

**Windows Autopatch** targets **clients**, not servers: Microsoft operates the ring progression, deferrals and rollback for Windows and Microsoft 365 Apps updates on Intune-managed devices. You configure policy and exceptions; Microsoft runs the schedule.

## Rings are the control that makes patching safe

A patch programme without rings is a bet that this month's update is fine. Rings — pilot, broad, critical — deploy progressively with a soak period between them, so a bad update is discovered on a small population.

Two things make rings real rather than nominal. The **soak period must be long enough to surface the failure mode you care about**: a driver problem appears at reboot, a memory leak appears three days later, and a ring interval shorter than that catches nothing. And the **pilot ring must be representative** — a ring made of IT staff laptops tests nothing about the finance team's line-of-business application.

## Servers are not clients

Server patching adds constraints clients do not have: **maintenance windows** tied to business hours, **cluster-aware updating** so failover clustering nodes patch one at a time without dropping the service, **ordering** across tiers so a database is patched before or after its application deliberately, and **reboot coordination** — the reboot, not the installation, is the outage.

## What to actually measure

- **Coverage**: machines reporting in, against the machines that exist. This is the number that catches unmanaged hosts, and it is the one that is missing from most patch reports.
- **Compliance against SLA**: percentage within the required window per severity, not raw installed counts.
- **Age of the oldest missing critical update** on any machine, which is the real exposure figure.
- **Failed and pending-reboot machines**, because a patch installed but not rebooted is not applied.

And the exception process matters more than the tooling: a machine that genuinely cannot be patched on schedule needs a recorded owner, a compensating control and an expiry date — otherwise it becomes a permanent silent gap, exactly as an unexpiring risk acceptance does.

## Architecture and flow

```mermaid
flowchart TD
    M["The number that matters"] --> M1["NOT how many updates installed"]
    M --> M2["How much of the estate is within SLA - and WHICH machines are not"]
    M2 --> M3["An unmanaged machine reports nothing and looks perfect in installed counts"]
    P["Three products, three estates"] --> P1["WSUS - on-prem classic, approvals + computer groups via GPO"]
    P1 --> P2["Being wound down; DB grows unmaintained until console is unusable"]
    P2 --> P3["Scheduled cleanup is a FIRST-CLASS task"]
    P --> P4["Azure Update Manager - servers, Azure + Arc for on-prem/other cloud"]
    P4 --> P5["Maintenance configs, dynamic scoping by tag, one compliance view"]
    P --> P6["Windows Autopatch - CLIENTS on Intune; Microsoft runs the rings"]
    R["Rings make patching safe"] --> R1["pilot -> broad -> critical, with a SOAK between"]
    R --> R2["Soak must outlast the failure mode you care about"]
    R2 --> R3["Driver fault at reboot · memory leak at day 3 · shorter ring catches nothing"]
    R --> R4["Pilot must be REPRESENTATIVE"]
    R4 --> R5["A ring of IT laptops tests nothing about finance's LOB app"]
    S["Servers are not clients"] --> S1["Maintenance windows tied to business hours"]
    S --> S2["Cluster-aware updating - nodes one at a time, service stays up"]
    S --> S3["Deliberate ordering across tiers"]
    S --> S4["THE REBOOT is the outage, not the install"]
    W["Measure"] --> W1["COVERAGE - reporting machines vs machines that exist"]
    W --> W2["Compliance against SLA per severity"]
    W --> W3["Age of oldest missing critical update = real exposure"]
    W --> W4["Failed and pending-reboot: installed but not rebooted is NOT applied"]
    E["Exceptions"] --> E1["Owner + compensating control + EXPIRY"]
    E1 --> E2["Without expiry it becomes a permanent silent gap"]
```

## Commands

### Command 1

Create a maintenance configuration defining when patching may occur and for how long

```text
az maintenance configuration create --resource-group rg-ops --resource-name mc-monthly-servers --maintenance-scope InGuestPatch --location uaenorth --duration 03:00 --recur-every "Month Third Saturday"
```

### Command 2

Assign a maintenance configuration to a machine so patching happens in a controlled window

```text
az maintenance assignment create --resource-group rg-ops --resource-name <vm> --resource-type virtualMachines --provider-name Microsoft.Compute --configuration-assignment-name assign-monthly --maintenance-configuration-id <configId>
```

### Command 3

Run an on-demand assessment to see missing updates by classification before a window opens

```text
az vm assess-patches --resource-group rg-prod --name vm-app-01
```

### Command 4

Query patch assessment across the estate with Resource Graph, which is how coverage is measured at scale

```text
az rest --method post --uri "https://management.azure.com/subscriptions/<subId>/providers/Microsoft.ResourceGraph/resources?api-version=2021-03-01" --body '{"query":"patchassessmentresources | where type has \"patchassessmentresults/softwarepatches\" | summarize count() by tostring(properties.classifications[0])"}'
```

### Command 5

Find WSUS clients that have stopped reporting — these are the machines missing from every compliance figure

```text
Get-WsusServer | Get-WsusComputer | Where-Object { $_.LastReportedStatusTime -lt (Get-Date).AddDays(-14) } | Select-Object FullDomainName,LastReportedStatusTime
```

### Command 6

Run WSUS cleanup, which must be scheduled rather than occasional or the database degrades until the console is unusable

```text
Invoke-WsusServerCleanup -CleanupObsoleteUpdates -CleanupUnneededContentFiles -CompressUpdates -DeclineExpiredUpdates
```

### Command 7

Patch a failover cluster one node at a time with cluster-aware updating so the service stays available

```text
Invoke-CauRun -ClusterName clu-sql-01 -CauPluginName Microsoft.WindowsUpdatePlugin -MaxFailedNodes 1 -Force
```

### Command 8

Inspect update history on a single machine when estate-level reporting disagrees with reality

```text
Get-WindowsUpdateLog; Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
```

## Automation scripts

### Measure-PatchCoverage.ps1

```powershell
# Measures the figure most patch reports omit: COVERAGE. Compliance percentages
# are computed over machines that report, so an unmanaged machine improves the
# number by being absent. This reconciles reporting machines against a source of
# truth for machines that EXIST, and treats the difference as the finding.
[CmdletBinding()]
param(
    [Parameter(Mandatory)][string]$ExpectedInventoryPath,   # source of truth: AD, CMDB export
    [int]$StaleDays = 14,
    [int]$SlaDaysCritical = 14,
    [string]$OutFile = 'patch-coverage.csv'
)
$ErrorActionPreference = 'Stop'

if (-not (Test-Path $ExpectedInventoryPath)) {
    Write-Error "Expected inventory not found: $ExpectedInventoryPath"; exit 1
}
$expected = Get-Content $ExpectedInventoryPath |
    Where-Object { $_ -and -not $_.StartsWith('#') } |
    ForEach-Object { $_.Trim().ToLower() }

Write-Host ("Machines that should exist : {0}" -f $expected.Count)

$reporting = @()
try {
    $reporting = Get-WsusServer | Get-WsusComputer | ForEach-Object {
        [pscustomobject]@{
            Name        = $_.FullDomainName.ToLower()
            LastReport  = $_.LastReportedStatusTime
            Stale       = ($_.LastReportedStatusTime -lt (Get-Date).AddDays(-$StaleDays))
        }
    }
}
catch {
    Write-Warning "WSUS not reachable: $($_.Exception.Message)"
    Write-Warning 'Substitute Azure Update Manager assessment data for a cloud-managed estate.'
}

Write-Host ("Machines reporting in      : {0}" -f @($reporting).Count)

$reportingNames = @($reporting | ForEach-Object { $_.Name })
$missing = @($expected | Where-Object { $reportingNames -notcontains $_ })
$stale   = @($reporting | Where-Object { $_.Stale })

$coverage = if ($expected.Count) {
    [math]::Round(((@($reporting).Count - $stale.Count) / $expected.Count) * 100, 1)
} else { 0 }

$rows = New-Object System.Collections.Generic.List[object]
foreach ($m in $missing) {
    $rows.Add([pscustomobject]@{ Machine = $m; State = 'NOT REPORTING'; LastReport = $null })
}
foreach ($s in $stale) {
    $rows.Add([pscustomobject]@{ Machine = $s.Name; State = "STALE (> $StaleDays days)"; LastReport = $s.LastReport })
}
$rows | Export-Csv -Path $OutFile -NoTypeInformation

Write-Host ''
Write-Host ("COVERAGE: {0}% of known machines are actively reporting patch state" -f $coverage)
Write-Host ("  never reported : {0}" -f $missing.Count)
Write-Host ("  stale reports  : {0}" -f $stale.Count)

if ($missing.Count -or $stale.Count) {
    Write-Host ''
    Write-Host 'These machines are excluded from every compliance percentage you publish.'
    Write-Host 'A patch report that says 98% compliant over the machines that report is not'
    Write-Host 'a statement about the estate - and an unmanaged host improves that number by'
    Write-Host 'being absent, which is the wrong incentive entirely.'
    Write-Host ''
    Write-Host ("Written to {0}" -f $OutFile)
    exit 1
}

Write-Host 'Every known machine is reporting current patch state.'
```

## Lab

**Objective:** Build a ring-based patch cycle, prove that coverage and compliance are different numbers, and patch a clustered service without dropping it.

### Steps

1. Define three deployment rings with a soak interval between each, and document what failure mode each soak is long enough to catch.
2. Assign a representative pilot population that is not made only of IT staff machines.
3. Create a maintenance configuration with a defined window and assign it to a group of servers.
4. Run an on-demand assessment and record missing updates by classification before patching.
5. Patch the pilot ring and record installation results, failures and pending reboots separately.
6. Deliberately exclude one machine from management, then generate a compliance report and observe that it does not appear.
7. Reconcile the report against an authoritative machine list and calculate coverage as distinct from compliance.
8. Patch a two-node failover cluster with cluster-aware updating and confirm the clustered service stays available throughout.
9. Record an exception for one machine that cannot be patched, with an owner, a compensating control and an expiry date.

### Validation

Compliance and coverage are two different figures, and you can state both.,The unmanaged machine is absent from the compliance report entirely, demonstrating why installed-count metrics mislead.,Pending-reboot machines are counted separately from patched machines.,The clustered service remains available while both nodes are patched.,The exception has an owner and an expiry date rather than being open-ended.

## Operational automation

## Automating patch operations

**Report coverage before compliance, every time.** Compliance is computed over machines that report, so an unmanaged machine improves the number by being absent — which is precisely the wrong incentive. Reconcile against an authoritative inventory and treat the difference as the headline finding.

**Expire patch exceptions automatically.** An exception without an expiry becomes a permanent silent gap, and a scheduled job that reopens expired ones is what keeps the exception list honest between audits.

**Schedule WSUS cleanup as a recurring job.** The database degrades until synchronisation and the console become unusable, and this failure is entirely predictable and entirely preventable.

**Use dynamic scoping by tag rather than static machine groups.** A new server joins the correct patch schedule at creation instead of when someone remembers to add it, which removes the most common route to an unmanaged host.

**Alert on pending reboot separately from patch installation.** An update installed and not rebooted is not applied, and conflating the two overstates compliance by exactly the machines most likely to be running critical workloads.

## Troubleshooting

### Scenario 1: Patch compliance reports 98 percent but an audit found unpatched machines

**Likely cause:** The percentage is computed over machines that report; unmanaged machines are excluded from the denominator entirely

**Resolution:** Reconcile the reporting population against an authoritative inventory such as AD or a CMDB, publish coverage alongside compliance, and treat never-reporting machines as the priority finding

### Scenario 2: The WSUS console times out and synchronisation takes hours

**Likely cause:** The WSUS database has accumulated obsolete updates and unneeded content because cleanup was never scheduled

**Resolution:** Run the server cleanup wizard including declining expired updates and compressing revisions, then schedule it monthly and monitor database size as a routine metric

### Scenario 3: A bad update reached production despite a ring structure

**Likely cause:** The soak period was shorter than the time the failure takes to appear, or the pilot ring was not representative of the affected population

**Resolution:** Set soak length against the slowest failure mode you care about, and build pilot rings from real user populations including line-of-business application users rather than IT staff

### Scenario 4: Patching a failover cluster caused an outage

**Likely cause:** Nodes were patched and rebooted concurrently rather than one at a time

**Resolution:** Use cluster-aware updating so nodes drain, patch and rejoin sequentially, and validate that the clustered role actually fails over before relying on it during a real window

### Scenario 5: Machines show as patched but the vulnerability scanner still flags them

**Likely cause:** Updates were installed but the machines have not rebooted, so the fix is staged rather than applied

**Resolution:** Track pending reboot as a distinct state, exclude those machines from compliant counts, and schedule reboot windows explicitly since the reboot is the outage rather than the installation

### Scenario 6: A new server was never patched and nobody noticed for months

**Likely cause:** Patch groups are static, so the machine was only ever going to be included if a human added it

**Resolution:** Move to dynamic scoping by tag or query so membership follows creation automatically, and alert on any machine that exists in inventory but matches no patch scope

## Interview questions

### 1. What is the right way to measure patch compliance?

Coverage first, then compliance, and most reports omit the first one. Compliance percentages are computed over the machines that report in, which means an unmanaged machine improves the number by being absent — a report saying 98 percent compliant is a statement about the reporting population, not about the estate, and the machines missing from it are exactly the ones most likely to be unpatched. So the first figure is coverage: machines actively reporting current state, reconciled against an authoritative inventory such as Active Directory or a CMDB. After that, compliance should be expressed against the SLA per severity rather than as raw installed counts, and pending-reboot machines counted separately, because an update installed without a reboot is staged rather than applied. The single most useful exposure number is the age of the oldest missing critical update on any machine.

### 2. What makes a deployment ring real rather than nominal?

Two things, and both are commonly wrong. The soak period between rings has to be longer than the time the failure mode you care about takes to appear — a driver problem shows up at the next reboot, a memory leak takes three days, and a ring interval of twenty-four hours catches the first and is blind to the second. Teams often set ring intervals for schedule convenience rather than from the failure modes, which produces the appearance of progressive rollout with none of the protection. The second is representativeness: a pilot ring composed of IT staff machines tests nothing about the finance team line-of-business application, and those applications are where update breakage actually lands. A representative pilot has to include real user populations running real applications, which is organisationally harder than picking volunteers and is the whole point.

### 3. How does server patching differ from client patching?

Servers add constraints that clients do not have, and the tooling reflects that — Windows Autopatch targets Intune-managed clients while Azure Update Manager targets servers including on-premises ones through Azure Arc. The constraints are maintenance windows tied to business hours rather than user convenience; ordering across tiers, so a database is patched before or after its application deliberately rather than incidentally; cluster-aware updating so failover cluster nodes drain, patch and rejoin one at a time without dropping the clustered service; and reboot coordination, because on a server the reboot is the outage rather than the installation. That last point changes the whole shape of the schedule: you are not planning when to install updates, you are planning when the service can be unavailable, and those are different conversations with different stakeholders.

### 4. How should patch exceptions be handled?

Exactly like risk acceptances, because that is what they are. A machine that genuinely cannot be patched on schedule — a vendor-certified appliance, a system in a validation freeze — needs three things recorded: a named owner, a compensating control describing what reduces the risk in the meantime, and an expiry date. The expiry is the part that gets omitted and the part that matters most, because an exception without one becomes permanent by default and is indistinguishable a year later from a machine nobody is managing. I would run a scheduled job that reopens expired exceptions automatically rather than relying on a review cycle, and I would report the count and age of open exceptions alongside coverage and compliance, so the exception list is visible as a standing exposure rather than as a footnote.

## Certification alignment

- AZ-801 — Configuring Windows Server Hybrid Advanced Services
- MD-102 — Endpoint Administrator
- AZ-800 — Administering Windows Server Hybrid Core Infrastructure
- MS-102 — Microsoft 365 Administrator

## References

- Microsoft Learn: Azure Update Manager overview and maintenance configurations
- Microsoft Learn: Windows Autopatch deployment rings and update management
- Microsoft Learn: WSUS server cleanup and database maintenance
- Microsoft Learn: Cluster-Aware Updating for failover clusters

## Suggested video search

WSUS cleanup Azure Update Manager maintenance configuration Windows Autopatch rings cluster aware updating patch compliance

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
