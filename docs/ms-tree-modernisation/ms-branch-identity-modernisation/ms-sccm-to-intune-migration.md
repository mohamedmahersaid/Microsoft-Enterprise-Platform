---
id: 'ms-sccm-to-intune-migration'
title: 'Configuration Manager to Intune Modern Management Migration'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Estate Modernisation and End-of-Support'
branch: 'Identity and Device Modernisation'
---

# Configuration Manager to Intune Modern Management Migration

**Level:** Advanced
**Tree:** [Microsoft Estate Modernisation and End-of-Support](../README.md)
**Branch:** [Identity and Device Modernisation](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Configuration Manager to Intune Modern Management Migration

The useful thing to understand first is that this is rarely a cutover and almost always a **long co-managed period**, because ConfigMgr and Intune are genuinely good at different things and the workloads move independently.

## Co-management is the mechanism, not a compromise

Enabling co-management gives a device **two management authorities at once**, and each **workload** is assigned to one of them: compliance policies, device configuration, Endpoint Protection, Resource Access, client apps, Office Click-to-Run, and Windows Update policies. A workload slider set to Intune means Intune wins for that workload; ConfigMgr continues to own the rest.

That granularity is what makes the migration survivable. You move Windows Update policy first because it is low-risk and immediately valuable, then compliance, then device configuration, and you leave application deployment — usually the hardest — until last.

## What Intune genuinely does better, and what it does not

**Intune is better** at managing devices that are rarely or never on the corporate network, at zero-touch provisioning through Autopilot, and at identity-driven policy tied to Conditional Access.

**ConfigMgr is still better** at complex application deployment with dependencies and detection logic, at OS deployment for imaging scenarios, at bandwidth-sensitive content distribution through distribution points, and at very large software inventory and reporting.

The common failure is starting with application deployment because it feels like the core of ConfigMgr, discovering that a complex application with task-sequence-like logic does not translate cleanly to a Win32 app, and concluding the migration is not viable — when the correct sequence would have delivered value from three other workloads first.

## The parts that take the time

**Application repackaging.** Every ConfigMgr application must be rebuilt as an Intune Win32 app with its own detection rule, requirements and dependencies. Detection logic is where most of the effort lands, and an application whose ConfigMgr detection relied on a script needs that script rewritten.

**Content delivery.** ConfigMgr distribution points are replaced by **Delivery Optimization** peer caching and **Microsoft Connected Cache**. On a constrained branch link this is the change most likely to be felt by users, and it needs measuring rather than assuming.

**Reporting.** ConfigMgr reporting is deep and mature; Intune reporting is different and in places shallower. Teams that depend on specific ConfigMgr reports need those requirements captured before, not after.

## Deciding when it is done

The endpoint is not necessarily zero ConfigMgr. Many estates land on Intune for the client fleet and ConfigMgr retained for servers and a small set of complex applications — and, as with directory modernisation, that is a legitimate architecture provided it is chosen and documented rather than reached by exhaustion.

## Architecture and flow

```mermaid
flowchart TD
    C["Co-management is the MECHANISM, not a compromise"] --> C1["Device has TWO authorities at once"]
    C1 --> C2["Each WORKLOAD assigned to one of them"]
    C2 --> W1["Compliance policies"]
    C2 --> W2["Device configuration"]
    C2 --> W3["Endpoint Protection"]
    C2 --> W4["Resource Access"]
    C2 --> W5["Client apps"]
    C2 --> W6["Office Click-to-Run"]
    C2 --> W7["Windows Update policies"]
    O["Order that works"] --> O1["1 Windows Update - low risk, immediate value"]
    O1 --> O2["2 Compliance"]
    O2 --> O3["3 Device configuration"]
    O3 --> O4["4 Client apps LAST - usually hardest"]
    F["The common failure"] --> F1["Start with app deployment because it feels like the core of ConfigMgr"]
    F1 --> F2["Complex app does not translate to a Win32 app cleanly"]
    F2 --> F3["Conclude migration is not viable"]
    F3 --> F4["...having skipped three workloads that would have delivered value first"]
    B{"Genuinely better at"} --> B1["INTUNE: off-network devices · Autopilot · identity-driven policy + CA"]
    B --> B2["CONFIGMGR: complex app deployment · OS imaging · bandwidth-sensitive DPs · deep reporting"]
    T["What takes the time"] --> T1["App repackaging - DETECTION LOGIC is where effort lands"]
    T --> T2["Content: DPs -> Delivery Optimization + Connected Cache"]
    T2 --> T3["Most likely change users FEEL on a constrained branch link - measure it"]
    T --> T4["Reporting differs and is shallower in places - capture requirements BEFORE"]
    E["Endpoint"] --> E1["Not necessarily zero ConfigMgr"]
    E1 --> E2["Intune for clients + ConfigMgr for servers and complex apps is legitimate"]
    E2 --> E3["...if chosen and documented, not reached by exhaustion"]
```

## Commands

### Command 1

Baseline the ConfigMgr client count before starting, so progress has a denominator

```text
Get-CMDevice | Where-Object { $_.IsClient -eq $true } | Measure-Object
```

### Command 2

Rank applications by actual deployment footprint — repackaging effort should follow usage, not the alphabet

```text
Get-CMApplication | Select-Object LocalizedDisplayName,NumberOfDeploymentTypes,NumberOfDevicesWithApp | Sort-Object NumberOfDevicesWithApp -Descending
```

### Command 3

Inspect deployment types and technology, which determines how cleanly an application converts to a Win32 app

```text
Get-CMDeploymentType -ApplicationName "<app>" | Select-Object LocalizedDisplayName,Technology
```

### Command 4

Show how devices are actually managed — configurationManagerClientMdm indicates co-management

```text
Get-MgDeviceManagementManagedDevice -All -Property DeviceName,ManagementAgent,ComplianceState | Group-Object ManagementAgent
```

### Command 5

List Intune configuration profiles as they are built out to replace GPO and ConfigMgr settings

```text
Get-MgDeviceManagementDeviceConfiguration -All | Select-Object DisplayName,Id
```

### Command 6

List compliance policies, which is usually the second workload to move and feeds Conditional Access

```text
Get-MgDeviceManagementDeviceCompliancePolicy -All | Select-Object DisplayName,Id
```

### Command 7

Package an application into the .intunewin format required for Win32 app deployment

```text
IntuneWinAppUtil.exe -c .\source -s setup.exe -o .\output
```

### Command 8

List proactive remediation scripts, which replace much of what ConfigMgr configuration items provided

```text
Get-MgDeviceManagementDeviceHealthScript -All | Select-Object DisplayName,RunAsAccount
```

## Automation scripts

### Measure-CoManagementProgress.ps1

```powershell
# Tracks the migration by WORKLOAD rather than by device count, because a device
# can be 'co-managed' with every workload still on ConfigMgr - which looks like
# progress on a dashboard and represents none. Also ranks remaining applications
# by real footprint, so repackaging effort follows usage.
[CmdletBinding()]
param(
    [string]$OutFile = 'comanagement-progress.csv'
)
$ErrorActionPreference = 'Stop'

if (-not (Get-MgContext)) {
    Write-Error 'Not connected. Run: Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All","DeviceManagementConfiguration.Read.All"'
    exit 1
}

$devices = Get-MgDeviceManagementManagedDevice -All -Property DeviceName,ManagementAgent,ComplianceState,OperatingSystem
if (-not $devices) { Write-Warning 'No managed devices returned.'; return }

$byAgent = $devices | Group-Object ManagementAgent | Sort-Object Count -Descending
Write-Host 'DEVICES BY MANAGEMENT AGENT'
$byAgent | ForEach-Object { Write-Host ("  {0,6}  {1}" -f $_.Count, $_.Name) }

$total    = @($devices).Count
$intune   = @($devices | Where-Object { $_.ManagementAgent -eq 'mdm' }).Count
$coManaged= @($devices | Where-Object { $_.ManagementAgent -eq 'configurationManagerClientMdm' }).Count
$cmOnly   = @($devices | Where-Object { $_.ManagementAgent -eq 'configurationManagerClient' }).Count

Write-Host ''
Write-Host ("Total managed devices : {0}" -f $total)
Write-Host ("  Intune only         : {0}" -f $intune)
Write-Host ("  Co-managed          : {0}" -f $coManaged)
Write-Host ("  ConfigMgr only      : {0}" -f $cmOnly)

Write-Host ''
Write-Host 'IMPORTANT: co-managed is not migrated.'
Write-Host 'A device can be co-managed with every workload slider still on ConfigMgr.'
Write-Host 'Progress is measured by WORKLOADS MOVED, which must be read from the'
Write-Host 'co-management settings in the ConfigMgr console - the device count alone'
Write-Host 'will show a large jump on day one and then nothing meaningful for months.'

$devices | Select-Object DeviceName, OperatingSystem, ManagementAgent, ComplianceState |
    Export-Csv -Path $OutFile -NoTypeInformation
Write-Host ''
Write-Host ("Written to {0}" -f $OutFile)

$nonCompliant = @($devices | Where-Object { $_.ComplianceState -ne 'compliant' })
if ($nonCompliant.Count) {
    Write-Warning ("{0} device(s) are not compliant - these will be blocked by Conditional Access once compliance is enforced." -f $nonCompliant.Count)
    Write-Host 'Resolve compliance BEFORE moving the compliance workload, not after.'
    exit 1
}
```

## Lab

**Objective:** Enable co-management, move workloads in the order that de-risks the programme, and demonstrate that device count is the wrong progress metric.

### Steps

1. Baseline the ConfigMgr client count and the Intune managed device count.
2. Enable co-management with all workload sliders left on ConfigMgr.
3. Confirm devices now report as co-managed while no workload has actually moved.
4. Move the Windows Update policies workload to Intune and verify update policy now originates there.
5. Move compliance policies to Intune, then attach a Conditional Access policy requiring compliance.
6. Identify any device that is non-compliant and observe that enforcing Conditional Access would block it.
7. Rank ConfigMgr applications by device footprint and pick the highest-usage one.
8. Repackage it as an Intune Win32 app including a detection rule, and deploy it to a pilot group.
9. Compare content delivery behaviour with and without Delivery Optimization peer caching on a constrained link.

### Validation

Devices report co-managed while every workload is still on ConfigMgr, proving the device count overstates progress.,Windows Update policy demonstrably originates from Intune after the slider moves.,A non-compliant device is identified before Conditional Access enforcement rather than after.,The repackaged application installs and its detection rule correctly reports installed state.,Content delivery behaviour on the constrained link is measured rather than assumed.

## Operational automation

## Automating the migration

**Measure progress by workloads moved, not by devices co-managed.** Enabling co-management moves the device count on day one and represents no migration at all, which produces a dashboard that looks excellent and stalls invisibly for months.

**Rank repackaging by deployment footprint.** Effort should follow the applications people actually have, and a footprint-ranked list is trivially generated from ConfigMgr and almost never used.

**Resolve compliance before moving the compliance workload.** Once Conditional Access requires compliance, every non-compliant device becomes a lockout, and doing that discovery afterwards turns a migration step into an incident.

**Capture required ConfigMgr reports as explicit requirements at the start.** Intune reporting is different and shallower in places, and the teams who depend on specific reports find out at the moment those reports disappear.

## Troubleshooting

### Scenario 1: Co-management was enabled months ago but nothing has actually migrated

**Likely cause:** Every workload slider is still on ConfigMgr — enabling co-management alone moves no authority

**Resolution:** Track workloads moved as the progress metric and move Windows Update policy first as the low-risk starting point

### Scenario 2: A repackaged application installs but Intune reports it as failed or repeatedly reinstalls

**Likely cause:** The Win32 app detection rule does not correctly identify the installed state

**Resolution:** Build the detection rule against something durable such as a file version, registry value or MSI product code, and test it on a machine where the application is already present

### Scenario 3: Branch office users report slow application installs after moving to Intune

**Likely cause:** ConfigMgr distribution points were providing local content and the replacement peer caching is not configured or not effective on that link

**Resolution:** Configure Delivery Optimization groups and evaluate Microsoft Connected Cache for constrained sites, and measure rather than assume the improvement

### Scenario 4: Enforcing a compliance-based Conditional Access policy locked users out

**Likely cause:** Devices were non-compliant before the policy was enforced, and compliance state was never reviewed

**Resolution:** Report and remediate non-compliant devices first, then enforce in report-only mode before enabling, so the blast radius is known in advance

### Scenario 5: Reporting that existed in ConfigMgr cannot be reproduced in Intune

**Likely cause:** Intune reporting is a different model and is shallower for some software inventory scenarios

**Resolution:** Capture the specific report requirements before the migration, and where Intune cannot meet them use Log Analytics export or retain ConfigMgr for that reporting function deliberately

### Scenario 6: OS deployment scenarios do not work in Intune

**Likely cause:** Intune uses Autopilot provisioning rather than imaging, which is a different model rather than a feature gap

**Resolution:** Redesign for Autopilot with a hardware-vendor-supplied device registration path, and retain ConfigMgr task sequences only for genuine imaging scenarios such as refurbishment

## Interview questions

### 1. What is co-management and why does it matter to the migration plan?

It lets a device be managed by ConfigMgr and Intune simultaneously, with each of seven workloads — compliance policies, device configuration, Endpoint Protection, Resource Access, client apps, Office Click-to-Run and Windows Update policies — independently assigned to one authority. That granularity is what makes the migration survivable, because you can move a low-risk high-value workload first and leave the hardest until last. It also creates the most common measurement error: enabling co-management moves the device count immediately while moving no authority at all, so a dashboard counting co-managed devices shows a large jump on day one and then nothing meaningful for months. Progress has to be measured by workloads moved, read from the co-management settings, not by how many devices are nominally co-managed.

### 2. In what order would you move the workloads, and why?

Windows Update policies first, because it is low risk, immediately valuable and does not depend on anything else being finished. Then compliance policies, because compliance state feeds Conditional Access and is the foundation of identity-driven security. Then device configuration, which is the bulk of the settings work. Client apps last, because application repackaging is the hardest and slowest part. The failure I would specifically avoid is starting with application deployment because it feels like the heart of ConfigMgr — teams do that, hit a complex application with task-sequence-like logic that does not convert cleanly into a Win32 app, and conclude the whole migration is unviable, having skipped three workloads that would have delivered real value in the meantime and built confidence.

### 3. What does ConfigMgr still do better?

Complex application deployment with dependency chains and sophisticated detection logic; OS deployment where genuine imaging is required rather than Autopilot provisioning; bandwidth-sensitive content distribution through distribution points, which matters on constrained branch links; and deep software inventory and reporting. Intune is better at devices that are rarely or never on the corporate network, at zero-touch provisioning through Autopilot, and at identity-driven policy tied to Conditional Access. Being straight about that asymmetry is what makes the plan credible, because the alternative is promising parity and then explaining a regression. It also leads to a defensible endpoint: many estates land on Intune for the client fleet with ConfigMgr retained for servers and a handful of complex applications, which is a legitimate architecture if it is chosen and documented rather than reached by exhaustion.

### 4. What takes the most effort in practice?

Application repackaging, and within it the detection rules specifically. Every ConfigMgr application becomes an Intune Win32 app with its own detection rule, requirements and dependencies, and detection is where the effort concentrates — an application whose ConfigMgr detection relied on a custom script needs that logic rewritten and tested against a machine where the application is already installed, which is a step teams skip and then see repeated reinstall loops. After that, content delivery is the change users are most likely to feel: distribution points are replaced by Delivery Optimization peer caching and Connected Cache, and on a constrained branch link that needs measuring rather than assuming. Reporting is the third, and it is worth capturing which specific ConfigMgr reports people depend on before the migration rather than discovering the dependency when the report disappears.

## Certification alignment

- MD-102 — Endpoint Administrator
- MS-102 — Microsoft 365 Administrator
- SC-300 — Microsoft Identity and Access Administrator
- AZ-800 — Administering Windows Server Hybrid Core Infrastructure

## References

- Microsoft Learn: What is co-management and workload transition
- Microsoft Learn: Win32 app management and detection rules in Intune
- Microsoft Learn: Delivery Optimization and Microsoft Connected Cache
- Microsoft Learn: Windows Autopilot deployment scenarios

## Suggested video search

ConfigMgr Intune co-management workload sliders Win32 app packaging detection rules Delivery Optimization migration

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
