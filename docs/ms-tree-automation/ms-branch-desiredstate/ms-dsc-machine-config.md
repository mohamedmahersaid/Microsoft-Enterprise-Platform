---
id: 'ms-dsc-machine-config'
title: 'PowerShell DSC and Azure Machine Configuration for Windows Server Drift'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Estate Automation: PowerShell, Graph and Configuration'
branch: 'Desired State and Patch Orchestration'
---

# PowerShell DSC and Azure Machine Configuration for Windows Server Drift

**Level:** Advanced
**Tree:** [Microsoft Estate Automation: PowerShell, Graph and Configuration](../README.md)
**Branch:** [Desired State and Patch Orchestration](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# PowerShell DSC and Azure Machine Configuration for Windows Server Drift

Configuration drift is the gap between what a server is supposed to be and what it currently is, and on Windows it accumulates from three sources that nobody logs: manual fixes during incidents, application installers changing shared settings, and Group Policy applying only to what it was scoped to. Desired state configuration exists to make that gap **visible and self-correcting** rather than discovered during an audit.

## Declarative, and what that actually buys

A DSC configuration declares **what should be true** — this feature is present, this service is running, this registry value is set — rather than the steps to achieve it. The Local Configuration Manager on each node compares actual against desired and reports or corrects.

The important property is **idempotency**: applying the same configuration repeatedly produces the same result, so a run is safe regardless of current state. That is what makes scheduled enforcement possible at all.

**ApplyAndMonitor** reports drift without correcting it. **ApplyAndAutoCorrect** fixes it. Choosing between them is a real operational decision rather than a default: auto-correct on a server whose drift was a deliberate emergency fix will silently undo that fix, usually at 2 a.m. when the next consistency cycle runs.

## The generational problem you will actually meet

**DSC 1.1** ships in Windows and uses the Local Configuration Manager with MOF files, optionally with a pull server. **DSC 3** is cross-platform, runs on PowerShell 7 and does not use the LCM. **Azure Machine Configuration** — the Azure Policy guest configuration feature, reached through Azure Arc for non-Azure machines — is the managed successor and is where Microsoft's investment is.

A real estate frequently has DSC 1.1 in place and a mandate to move. The migration is not mechanical: the LCM concepts do not carry across, and resource modules need revalidation.

## Where DSC disappoints people

**It is not a substitute for Group Policy**, and running both against the same setting produces a fight that resolves differently depending on which ran last. Decide per setting which system owns it, and write that decision down.

**Resource quality varies.** Community DSC resources range from excellent to abandoned, and a resource that is not genuinely idempotent breaks the one property the whole model depends on.

**Reporting is the point, and it is the part teams skip.** A configuration applied once and never reported on is a deployment script with extra ceremony. The value is the continuous compliance signal — this many nodes compliant, these specific nodes drifted, this setting drifts most often — because that last figure tells you where a process is broken rather than where a server is.

## How it fits with the rest

Machine configuration integrates with **Azure Policy**, so Windows in-guest state appears in the same compliance view as cloud resource configuration. For an estate already governed by Azure Policy that is the strongest argument for it: one compliance dashboard rather than two, which is the same argument Azure Arc makes for inventory.

## Architecture and flow

```mermaid
flowchart TD
    D["Drift accumulates from three unlogged sources"] --> D1["Manual fixes during incidents"]
    D --> D2["Application installers changing shared settings"]
    D --> D3["Group Policy applying only where scoped"]
    C["Declarative configuration"] --> C1["Declares WHAT should be true, not the steps"]
    C --> C2["IDEMPOTENT - same config applied repeatedly = same result"]
    C2 --> C3["Which is what makes scheduled enforcement possible at all"]
    M{"Mode is an operational decision, not a default"} --> M1["ApplyAndMonitor - reports drift"]
    M --> M2["ApplyAndAutoCorrect - fixes drift"]
    M2 --> M3["Will silently undo a deliberate emergency fix at 2am"]
    G["Generations you will actually meet"] --> G1["DSC 1.1 - in-box, LCM + MOF, optional pull server"]
    G --> G2["DSC 3 - cross-platform, PowerShell 7, NO LCM"]
    G --> G3["Azure Machine Configuration - managed successor, via Azure Arc off-Azure"]
    G3 --> G4["Where Microsoft investment is"]
    W["Where it disappoints"] --> W1["NOT a Group Policy substitute"]
    W1 --> W2["Both on one setting = a fight resolved by whichever ran last"]
    W2 --> W3["Decide per setting which system OWNS it, and write it down"]
    W --> W4["Community resource quality varies; a non-idempotent resource breaks the model"]
    W --> W5["Reporting is the point and is the part teams skip"]
    W5 --> W6["Applied once, never reported = a deployment script with ceremony"]
    W5 --> W7["'Which setting drifts most often' names a broken PROCESS, not a broken server"]
    I["Integration"] --> I1["Machine config surfaces in Azure Policy compliance"]
    I1 --> I2["One dashboard for in-guest AND cloud resource state"]
```

## Commands

### Command 1

Show the LCM mode — ApplyAndMonitor versus ApplyAndAutoCorrect is the decision that determines whether drift is reported or silently reverted

```text
Get-DscLocalConfigurationManager | Select-Object ConfigurationMode,RefreshMode,ConfigurationModeFrequencyMins
```

### Command 2

List exactly which resources have drifted rather than only whether the node is compliant

```text
Test-DscConfiguration -Detailed | Select-Object -ExpandProperty ResourcesNotInDesiredState
```

### Command 3

Review the history of configuration runs, which is where a recurring drift pattern becomes visible

```text
Get-DscConfigurationStatus -All | Select-Object StartDate,Type,Status,NumberOfResources
```

### Command 4

Apply a compiled configuration interactively with full output, for validation before scheduling it

```text
Start-DscConfiguration -Path .\BaselineConfig -Wait -Verbose -Force
```

### Command 5

Assign a machine configuration policy so in-guest Windows state is evaluated by Azure Policy

```text
az policy assignment create --name win-baseline --policy <guestConfigPolicyId> --scope /subscriptions/<subId>
```

### Command 6

List machines whose in-guest configuration is non-compliant, in the same view as cloud resource compliance

```text
az policy state list --filter "complianceState eq 'NonCompliant'" --query "[?contains(policyDefinitionName,'GuestConfiguration')].{resource:resourceId,policy:policyDefinitionName}" --output table
```

### Command 7

Determine which DSC generation is installed, since 1.1 and 3.0 differ fundamentally rather than incrementally

```text
Get-Module -ListAvailable -Name PSDesiredStateConfiguration | Select-Object Name,Version
```

### Command 8

Confirm the guest configuration extension is present on an Arc-enabled server, without which nothing is evaluated

```text
az connectedmachine extension list --machine-name srv-onprem-01 --resource-group rg-arc --query "[?name=='AzurePolicyforWindows']" --output table
```

## Automation scripts

### Measure-ConfigurationDrift.ps1

```powershell
# Reports drift the way it is actually useful: not 'node X is non-compliant'
# but 'setting Y drifts on 40 nodes', because a setting that drifts everywhere
# is a broken PROCESS and a node that drifts alone is a broken node. Those need
# completely different responses and a per-node report cannot distinguish them.
[CmdletBinding()]
param(
    [Parameter(Mandatory)][string]$ComputerListPath,
    [string]$OutFile = 'drift-report.csv',
    [int]$ThrottleLimit = 32
)
$ErrorActionPreference = 'Stop'

$computers = Get-Content $ComputerListPath | Where-Object { $_ -and -not $_.StartsWith('#') }
if (-not $computers) { Write-Error 'Computer list is empty.'; exit 1 }

$sessionArgs = @{ ComputerName = $computers; ThrottleLimit = $ThrottleLimit; ErrorAction = 'SilentlyContinue'; ErrorVariable = 'sessionErrors' }
$sessions = New-PSSession @sessionArgs
Write-Host ("Reachable: {0}/{1}" -f @($sessions).Count, $computers.Count)
if (-not $sessions) { Write-Error 'No sessions established.'; exit 1 }

try {
    $results = Invoke-Command -Session $sessions -ScriptBlock {
        try {
            $lcm = Get-DscLocalConfigurationManager -ErrorAction Stop
            $test = Test-DscConfiguration -Detailed -ErrorAction Stop
            [pscustomobject]@{
                Node        = $env:COMPUTERNAME
                Mode        = $lcm.ConfigurationMode
                InDesired   = $test.InDesiredState
                Drifted     = @($test.ResourcesNotInDesiredState | ForEach-Object { $_.ResourceId }) -join ';'
                DriftCount  = @($test.ResourcesNotInDesiredState).Count
                Error       = $null
            }
        }
        catch {
            [pscustomobject]@{
                Node = $env:COMPUTERNAME; Mode = 'unknown'; InDesired = $null
                Drifted = ''; DriftCount = -1; Error = $_.Exception.Message
            }
        }
    }

    $clean = $results | Select-Object * -ExcludeProperty RunspaceId, PSShowComputerName, PSComputerName
    $clean | Export-Csv -Path $OutFile -NoTypeInformation

    $evaluated = @($clean | Where-Object { $_.DriftCount -ge 0 })
    $compliant = @($evaluated | Where-Object { $_.InDesired })
    Write-Host ''
    Write-Host ("Evaluated : {0}" -f $evaluated.Count)
    Write-Host ("Compliant : {0}" -f $compliant.Count)

    # The figure that actually directs action.
    $bySetting = @{}
    foreach ($r in $evaluated) {
        foreach ($d in ($r.Drifted -split ';' | Where-Object { $_ })) {
            if (-not $bySetting.ContainsKey($d)) { $bySetting[$d] = 0 }
            $bySetting[$d]++
        }
    }

    if ($bySetting.Count) {
        Write-Host ''
        Write-Host 'DRIFT BY SETTING (how many nodes each affects):'
        $bySetting.GetEnumerator() | Sort-Object Value -Descending | Select-Object -First 15 |
            ForEach-Object { Write-Host ("  {0,4}  {1}" -f $_.Value, $_.Key) }
        Write-Host ''
        Write-Host 'Read the top of that list as a PROCESS defect, not a server defect:'
        Write-Host 'a setting drifting on many nodes means something is routinely changing it -'
        Write-Host 'an installer, a runbook, a competing Group Policy - and re-applying the'
        Write-Host 'configuration treats the symptom every consistency cycle, forever.'
    }

    $autoCorrect = @($evaluated | Where-Object { $_.Mode -eq 'ApplyAndAutoCorrect' })
    if ($autoCorrect.Count) {
        Write-Host ''
        Write-Warning ("{0} node(s) are in ApplyAndAutoCorrect - deliberate emergency fixes on these will be reverted without notice." -f $autoCorrect.Count)
    }

    if (@($evaluated | Where-Object { -not $_.InDesired }).Count) { exit 1 }
}
finally { $sessions | Remove-PSSession -ErrorAction SilentlyContinue }
```

## Lab

**Objective:** Apply a configuration, cause drift deliberately, and demonstrate the difference between reporting drift and auto-correcting it — including the case where auto-correction is the wrong answer.

### Steps

1. Author a small configuration that ensures a Windows feature is present, a service is running and a registry value is set.
2. Compile it and apply it to a test server with the LCM in ApplyAndMonitor mode.
3. Change the registry value by hand and run Test-DscConfiguration, confirming the drift is reported and not corrected.
4. Switch the LCM to ApplyAndAutoCorrect, repeat the change, and confirm the next consistency run reverts it.
5. Simulate an emergency fix by making a change that is genuinely needed, then observe auto-correct undo it.
6. Apply the same configuration twice in succession and confirm the second run reports no changes, demonstrating idempotency.
7. Configure a Group Policy setting that conflicts with a DSC-managed setting and observe which one wins after each refresh.
8. Onboard the server to Azure Arc, assign a machine configuration policy, and confirm in-guest state appears in Azure Policy compliance.
9. Run the drift report across several nodes and identify any setting drifting on more than one node.

### Validation

Drift is reported in ApplyAndMonitor and corrected in ApplyAndAutoCorrect, demonstrated with the same change.,The deliberate emergency fix is reverted by auto-correct, showing why the mode is an operational decision.,A repeated apply reports no changes, proving idempotency.,The Group Policy conflict resolves differently depending on refresh order, and you can state which system should own that setting.,In-guest configuration compliance appears in the Azure Policy view alongside resource compliance.

## Operational automation

## Automating configuration state

**Report drift by setting, not only by node.** A setting drifting across many nodes is a process defect — an installer, a runbook or a competing Group Policy is changing it — and re-applying the configuration treats that symptom on every consistency cycle indefinitely. Per-node reporting cannot distinguish that from a single misbehaving server.

**Choose the LCM mode per server class and record the reason.** Auto-correct is right for a standardised web tier and wrong for a server where emergency changes are expected, and the failure mode of getting it wrong is silent and happens overnight.

**Assign one owner per setting between Group Policy and desired state.** Where both manage the same value the outcome depends on refresh order, which means it is non-deterministic in practice and impossible to reason about during an incident.

**Surface in-guest compliance in the same dashboard as resource compliance.** Machine configuration through Azure Policy is what makes that possible, and one compliance view is the whole practical argument for adopting it over standalone DSC.

## Troubleshooting

### Scenario 1: A deliberate emergency fix was silently reverted overnight

**Likely cause:** The node is in ApplyAndAutoCorrect and the consistency cycle restored the declared state

**Resolution:** Switch the affected server class to ApplyAndMonitor, or update the configuration to reflect the new intended state — an emergency fix that is not encoded in the configuration will be undone every cycle by design

### Scenario 2: A setting flips back and forth between two values

**Likely cause:** Group Policy and desired state configuration both manage that setting, so the winner is whichever refreshed last

**Resolution:** Assign a single owner per setting and remove it from the other system; do not attempt to make them agree, because refresh ordering is not something you control

### Scenario 3: Applying the same configuration twice produces different results

**Likely cause:** A resource in the configuration is not genuinely idempotent, which breaks the property the whole model depends on

**Resolution:** Test each resource by applying twice and comparing, and replace community resources that fail this — resource quality varies widely and an abandoned module is a liability

### Scenario 4: A DSC 1.1 configuration does not work after moving to DSC 3

**Likely cause:** DSC 3 is cross-platform, runs on PowerShell 7 and does not use the Local Configuration Manager, so LCM concepts and MOF workflows do not carry across

**Resolution:** Treat it as a migration requiring resource revalidation rather than a version bump, and plan it alongside any move to Azure machine configuration

### Scenario 5: Azure Policy shows no guest configuration results for an Arc-enabled server

**Likely cause:** The guest configuration extension is not installed, or the machine is disconnected so nothing evaluates

**Resolution:** Verify the extension with az connectedmachine extension list and confirm the machine reports Connected — a disconnected machine renders as stale rather than failed

### Scenario 6: Configuration was applied once and nobody can say whether the estate is compliant now

**Likely cause:** Reporting was never configured, so the deployment happened but the continuous signal does not exist

**Resolution:** Enable reporting or machine configuration compliance and treat the compliance percentage as the deliverable — a configuration applied once and never measured is a deployment script rather than state management

## Interview questions

### 1. What does declarative configuration actually buy you over a deployment script?

Idempotency, and everything follows from that. A configuration declares what should be true rather than the steps to make it true, so applying it repeatedly produces the same result regardless of the current state — which is what makes scheduled enforcement possible at all. A deployment script has to know what state it is starting from, or it does damage on the second run. From idempotency you get two capabilities a script cannot offer: continuous drift detection, because the system can compare actual against desired at any moment, and safe re-application, because running it on a healthy node is a no-op. The part teams undervalue is that the reporting is the real product. A configuration applied once and never reported on is a deployment script with extra ceremony; the value is the continuous compliance signal.

### 2. When is ApplyAndAutoCorrect the wrong choice?

When deliberate deviation is a normal part of operating that server. Auto-correct restores the declared state on every consistency cycle, so an emergency fix applied during an incident — a firewall rule opened to restore service, a setting changed to work around a bug — gets silently reverted, typically overnight when the next cycle runs and nobody is watching. The symptom then is a recurrence of the original incident with no obvious cause, which is expensive to diagnose. Auto-correct is right for a standardised, high-count tier where any deviation genuinely is drift; monitor-only is right where operators legitimately need to change things and where the correct response to drift is a conversation rather than an automatic revert. The decision belongs per server class, recorded with its reason, rather than being taken as a default.

### 3. How do DSC and Group Policy relate?

They overlap and they do not defer to each other, which is the problem. Both can set registry values, manage services and configure Windows features, and where both manage the same setting the outcome depends on which refreshed last — Group Policy on its interval, the LCM on its consistency cycle. That makes the effective state non-deterministic in practice and impossible to reason about during an incident, because the value you observe depends on when you looked. The fix is not to make them agree but to assign a single owner per setting and remove it from the other system entirely, then write that ownership down. Attempting to keep two systems synchronised on the same value is a maintenance burden with no upside, and it fails quietly rather than loudly.

### 4. What is Azure machine configuration and why would you move to it?

It is the guest configuration capability of Azure Policy — it evaluates and optionally remediates in-guest Windows and Linux state, reaching non-Azure machines through Azure Arc, and it is the managed successor to standalone DSC where Microsoft investment now sits. The practical argument for moving is not that the configuration language is better but that the compliance view is unified: in-guest settings appear in the same Azure Policy dashboard as cloud resource configuration, so an estate already governed by Azure Policy gets one compliance picture instead of two. That is the same argument Azure Arc makes for inventory, and it is the one that actually persuades auditors. The honest caveat is that migrating from DSC 1.1 is not mechanical — the Local Configuration Manager concepts do not carry across and resource modules need revalidation — so it should be planned as a migration rather than an upgrade.

## Certification alignment

- AZ-801 — Configuring Windows Server Hybrid Advanced Services
- AZ-800 — Administering Windows Server Hybrid Core Infrastructure
- AZ-104 — Microsoft Azure Administrator: implement and manage governance
- AZ-500 — Microsoft Azure Security Technologies: manage security posture

## References

- Microsoft Learn: Azure Automanage machine configuration overview
- Microsoft Learn: PowerShell Desired State Configuration 1.1 and 3.0 differences
- Microsoft Learn: Local Configuration Manager configuration modes
- Microsoft Learn: Azure Arc-enabled servers and the guest configuration extension

## Suggested video search

PowerShell DSC desired state configuration Azure machine configuration guest configuration Azure Policy drift Windows

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
