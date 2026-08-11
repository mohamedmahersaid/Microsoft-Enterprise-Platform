---
id: 'ms-sccm-comanagement'
title: 'ConfigMgr and Intune Co-management for Windows Workload Transition'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Intune/SCCM & Azure Stack HCI'
branch: 'Intune Modern Management'
---

# ConfigMgr and Intune Co-management for Windows Workload Transition

**Level:** Advanced
**Tree:** [Intune/SCCM & Azure Stack HCI](../README.md)
**Branch:** [Intune Modern Management](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# ConfigMgr Co-management and Workload Transition

Co-management attaches Configuration Manager (ConfigMgr/SCCM) clients to Intune simultaneously, letting you shift management **workloads** (Compliance Policies, Device Configuration, Windows Update, Endpoint Protection, Client Apps, Office Click-to-Run, Resource Access) from ConfigMgr to Intune per collection, at your pace. It is the sanctioned bridge from on-prem management to cloud-native - not the destination.

Mechanics: devices must be ConfigMgr clients plus Entra hybrid-joined or Entra-joined, and Intune-enrolled (auto-enrollment via GPO/ConfigMgr for existing fleets). Each workload has a slider: ConfigMgr, Pilot Intune (specific collections), or Intune. When a workload moves, the ConfigMgr client stops processing that area and defers to MDM policy. The **cloud management gateway** (CMG) extends ConfigMgr management to internet clients through an Azure-hosted service, essential during the transition for remote fleets.

A pragmatic transition sequence: Compliance Policies first (feeds Conditional Access), then Windows Update (rings/Autopatch), Endpoint Protection (Defender via Intune), Device Configuration (translate GPO/ConfigMgr baselines to Settings Catalog - use Group Policy Analytics), and Client Apps last (repackage to Win32 in Intune; app migration is the long pole). Tenant attach, distinct from co-management, uploads devices to the Intune admin center for console actions without moving workloads - enable it on day one, it is low risk.

End state for most organizations: new devices go straight Entra join + Autopilot + Intune (never touching ConfigMgr), while the existing estate transitions workload by workload until ConfigMgr is decommissioned or retained only for niche needs (complex task sequences, on-prem OSD).

## Architecture and flow

```mermaid
flowchart TD
    subgraph Fleet[Existing Fleet]
      CM[ConfigMgr Client] --- COMGMT[Co-management]
      COMGMT --- IN[Intune Enrollment]
    end
    COMGMT --> W1[Compliance -> Intune]
    COMGMT --> W2[Updates -> Intune/Autopatch]
    COMGMT --> W3[Endpoint Protection -> Intune]
    COMGMT --> W4[Device Config -> Settings Catalog]
    COMGMT --> W5[Apps -> Win32 Intune - last]
    CMG[Cloud Management Gateway] --- CM
    NEW[New Devices] --> AP[Autopilot + Entra Join + Intune only]
    W5 --> RETIRE[ConfigMgr retirement decision]
```

## Commands

### Command 1

Show co-management enablement and workload configuration from the ConfigMgr console host.

```text
Get-CMCoManagementState
```

### Command 2

Confirm the ConfigMgr client version on a device.

```text
Get-WmiObject -Namespace root\ccm -Class SMS_Client
```

### Command 3

Verify Entra join/hybrid join state and PRT presence on a device.

```text
dsregcmd /status
```

### Command 4

List co-managed devices as seen by Intune via Graph.

```text
Get-MgDeviceManagementManagedDevice -Filter "managementAgent eq 'configurationManagerClientMdm'" -Top 20
```

### Command 5

Trigger machine policy refresh on a ConfigMgr client.

```text
Invoke-CMClientAction -DeviceName PC01 -ActionType ClientNotificationRequestMachinePolicyNow
```

## Automation scripts

### Get-CoMgmtReadiness.ps1

```powershell
[CmdletBinding()]
param(
    [Parameter(Mandatory)] [string[]]$ComputerName,
    [string]$OutCsv = "C:\Reports\comgmt-readiness.csv"
)
$ErrorActionPreference = "Stop"
$results = foreach ($c in $ComputerName) {
    try {
        $r = Invoke-Command -ComputerName $c -ScriptBlock {
            $ds = & dsregcmd /status
            $azureJoined = ($ds | Select-String "AzureAdJoined\s*:\s*YES") -ne $null
            $prt = ($ds | Select-String "AzureAdPrt\s*:\s*YES") -ne $null
            $ccm = Get-CimInstance -Namespace root\ccm -ClassName SMS_Client -ErrorAction SilentlyContinue
            $mdmUrl = (Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Enrollments\*" -ErrorAction SilentlyContinue |
                       Where-Object { $_.ProviderID -eq "MS DM Server" }) -ne $null
            [pscustomobject]@{
                Computer = $env:COMPUTERNAME
                EntraJoined = $azureJoined
                PrtPresent = $prt
                CcmVersion = if ($ccm) { $ccm.ClientVersion } else { "MISSING" }
                IntuneEnrolled = $mdmUrl
                OsBuild = (Get-CimInstance Win32_OperatingSystem).BuildNumber
            }
        } -ErrorAction Stop
        $r | Add-Member -NotePropertyName Status -NotePropertyValue "OK" -PassThru
    }
    catch {
        [pscustomobject]@{ Computer = $c; EntraJoined = $null; PrtPresent = $null; CcmVersion = $null; IntuneEnrolled = $null; OsBuild = $null; Status = $_.Exception.Message }
    }
}
New-Item -ItemType Directory -Path (Split-Path $OutCsv) -Force | Out-Null
$results | Export-Csv -Path $OutCsv -NoTypeInformation
$ready = @($results | Where-Object { $_.EntraJoined -and $_.CcmVersion -ne "MISSING" -and $_.IntuneEnrolled })
Write-Output ("Ready for co-management: " + $ready.Count + " / " + $results.Count + ". Report: " + $OutCsv)
```

## Lab

**Objective:** Enable co-management in a lab hierarchy and move the Compliance and Update workloads to Intune for a pilot collection.

### Steps

1. Prepare a ConfigMgr lab site with two hybrid-joined Windows 11 clients and working auto-enrollment GPO.
2. Run the readiness script against the clients and remediate gaps.
3. Enable co-management in the console with automatic enrollment for a pilot collection.
4. Move Compliance Policies slider to Pilot Intune; create an Intune compliance policy (BitLocker, Defender, min OS).
5. Move Windows Update workload to Pilot; configure update rings.
6. Confirm ConfigMgr stops applying its versions of those workloads.

### Validation

CoManagementHandler.log shows the workload flags applied to pilot devices.,Devices report compliance state to Intune and it feeds Conditional Access device.isCompliant.,Update ring policy visible in Settings and ConfigMgr software updates no longer offered.,Non-pilot devices remain fully ConfigMgr-managed for those workloads.

## Operational automation

## Automating the transition

- Drive workload moves per collection via the ConfigMgr PowerShell module (Set-CMCoManagementPolicy equivalents) inside change-controlled scripts.
- Use **Group Policy Analytics** in Intune to score GPO migratability and generate Settings Catalog policies; track coverage percentage as the migration KPI.
- Repackaging factory: pipeline that wraps installers into .intunewin with standardized detection and requirement scripts.
- Report co-management state estate-wide with Graph + ConfigMgr SQL views joined in Power BI to show workload posture per business unit.

## Troubleshooting

### Scenario 1: Devices never become co-managed despite the policy.

**Likely cause:** Auto-enrollment fails: no PRT (hybrid join broken), user lacks Intune license, or MDM scope not set to the user's group.

**Resolution:** Check dsregcmd /status for hybrid state and PRT, verify MDM user scope, review DeviceManagement event logs (Enrollment errors) on the client.

### Scenario 2: Conflicting settings after moving Device Configuration.

**Likely cause:** GPO still applies overlapping settings; MDM vs GPO precedence historically favors GP unless MDMWinsOverGP is set.

**Resolution:** Inventory conflicts with Group Policy Analytics, retire migrated GPOs, use the ControlPolicyConflict CSP consciously.

### Scenario 3: Internet clients unmanaged after office closure.

**Likely cause:** No CMG and the workloads still on ConfigMgr with VPN-dependent management.

**Resolution:** Deploy a CMG for the transition or accelerate the affected workloads to Intune.

### Scenario 4: Endpoint Protection workload moved but Defender settings not applying.

**Likely cause:** Devices need the workload flag plus applicable Intune AV profile assignment; conflicts with legacy ConfigMgr antimalware policy remnants.

**Resolution:** Confirm workload state in CoManagementHandler.log, assign Intune endpoint security AV profile, remove legacy policy from the collection.

## Interview questions

### 1. Co-management vs tenant attach - when do you use each?

Tenant attach uploads ConfigMgr devices into the Intune admin center enabling console actions, scripts, and CMPivot from the cloud with minimal prerequisites - enable it immediately for visibility, it moves no management authority. Co-management enrolls devices in both systems and shifts workload authority per slider - it is the actual migration mechanism. Strategy: tenant attach day one for the whole estate, co-management progressively per collection as each workload's Intune replacement is validated.

### 2. What order do you move workloads and why apps last?

Compliance first - low risk, unlocks Conditional Access device compliance quickly. Updates second - rings/Autopatch simplify operations fast. Endpoint Protection third to unify Defender management in one console. Device Configuration fourth, gated on translating GPO baselines. Client Apps last because app estates are large, packaging to Win32 is labor-intensive, dependency/supersedence models differ, and user disruption risk is highest - it needs a factory approach and months of runway.

### 3. How do you finally retire ConfigMgr - what blocks the last mile?

Typical blockers: OSD task sequences for specialized imaging (replace with Autopilot plus per-app provisioning or keep a small imaging island), complex app dependencies not yet repackaged, on-prem-only servers being managed by ConfigMgr (move to Azure Arc/Update Manager), reporting consumers of ConfigMgr SQL views (rebuild in Graph/Log Analytics), and third-party patching integrations. The decommission is a project with an inventory of every consumer of the site system - shut down gradually with the CMG last.

## Certification alignment

- MD-102 - Manage devices with co-management and Intune
- MS-102 - Plan device management transition
- AZ-801 - Hybrid Windows Server and client management context

## References

- Microsoft Learn - Co-management for Windows devices
- Microsoft Learn - Group Policy analytics in Intune
- Microsoft Learn - Cloud management gateway planning

## Suggested video search

SCCM Intune co-management workload transition strategy

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
