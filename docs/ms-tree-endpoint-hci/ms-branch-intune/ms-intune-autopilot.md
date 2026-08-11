---
id: 'ms-intune-autopilot'
title: 'Windows Autopilot and Intune Zero-Touch Device Provisioning'
level: 'Intermediate'
forest: 'Microsoft Ecosystem'
tree: 'Intune/SCCM & Azure Stack HCI'
branch: 'Intune Modern Management'
---

# Windows Autopilot and Intune Zero-Touch Device Provisioning

**Level:** Intermediate
**Tree:** [Intune/SCCM & Azure Stack HCI](../README.md)
**Branch:** [Intune Modern Management](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Windows Autopilot and Zero-Touch Provisioning

Windows Autopilot transforms device provisioning from image-and-ship to cloud-driven zero-touch: OEM or reseller registers device hardware hashes to the tenant, the user (or a technician) powers on, connects to network, and the device configures itself - Entra join, Intune enrollment, apps, policies, and BitLocker - without IT touching it.

Deployment profiles define the experience. **User-driven mode** (most common): user authenticates during OOBE, device Entra-joins (or hybrid-joins, discouraged for new designs) and enrolls; the Enrollment Status Page (ESP) blocks desktop access until security-critical apps and policies land. **Pre-provisioning** (white glove): technician performs the device-phase ahead of time so the user phase is minutes. **Self-deploying** for kiosks/shared devices with no user auth (TPM attestation required). **Autopilot device preparation** is the newer simplified flow with improved reliability and reporting.

Architect guidance:

- Prefer **Entra join + Intune** over hybrid join; hybrid Autopilot adds connectivity dependencies (domain reachability during provisioning) and fragility. Solve on-prem resource access with Cloud Kerberos trust / Windows Hello for Business instead.
- Scope ESP-blocking apps to the true security baseline (endpoint protection, VPN, core config) to keep provisioning under 30-45 minutes; deliver the rest post-desktop.
- Group targeting via dynamic groups on ZTDID/group tags per persona.
- Plan network prerequisites: OOBE needs unauthenticated access to Microsoft endpoints (avoid SSL inspection on those).

Pair with OneDrive Known Folder Move and Windows Update rings/Autopatch, and device replacement becomes a logistics event, not an IT project.

## Architecture and flow

```mermaid
flowchart LR
    OEM[OEM/Reseller] -->|Hardware hash| AP[Autopilot Service]
    AP --> TEN[Entra Tenant - Device Registered]
    USER[User unboxes device] --> OOBE[OOBE contacts Autopilot]
    OOBE -->|Profile assigned| JOIN[Entra Join + Intune Enroll]
    JOIN --> ESP[Enrollment Status Page]
    ESP -->|Blocking apps + policies| SEC[Defender, BitLocker, Baseline]
    SEC --> DESK[Desktop ready]
    DESK --> POST[Non-blocking apps deploy in background]
```

## Commands

### Command 1

Install the community script used to capture a device hardware hash.

```text
Install-Script -Name Get-WindowsAutopilotInfo -Force
```

### Command 2

Capture the running device hash and upload it directly to the tenant (requires Graph auth).

```text
Get-WindowsAutopilotInfo -Online
```

### Command 3

List registered Autopilot devices with enrollment state via Graph PowerShell.

```text
Get-MgDeviceManagementWindowsAutopilotDeviceIdentity -All | Select-Object SerialNumber, GroupTag, EnrollmentState
```

### Command 4

Review enrolled Windows devices in Intune.

```text
Get-MgDeviceManagementManagedDevice -Filter "operatingSystem eq 'Windows'" -Top 20
```

## Automation scripts

### Import-AutopilotDevices.ps1

```powershell
#Requires -Modules Microsoft.Graph.DeviceManagement.Enrollment
[CmdletBinding(SupportsShouldProcess)]
param(
    [Parameter(Mandatory)] [string]$CsvPath,       # Columns: SerialNumber, WindowsProductId, HardwareHash, GroupTag
    [string]$DefaultGroupTag = "Corp-Standard"
)
$ErrorActionPreference = "Stop"
if (-not (Test-Path $CsvPath)) { throw ("CSV not found: " + $CsvPath) }
Connect-MgGraph -Scopes "DeviceManagementServiceConfig.ReadWrite.All" -NoWelcome

$rows = Import-Csv $CsvPath
$required = @("SerialNumber","HardwareHash")
foreach ($col in $required) {
    if (-not ($rows | Get-Member -Name $col)) { throw ("CSV missing required column: " + $col) }
}

$ok = 0; $fail = @()
foreach ($r in $rows) {
    $tag = if ($r.GroupTag) { $r.GroupTag } else { $DefaultGroupTag }
    $body = @{
        serialNumber = $r.SerialNumber
        productKey = $r.WindowsProductId
        hardwareIdentifier = $r.HardwareHash
        groupTag = $tag
    }
    if ($PSCmdlet.ShouldProcess($r.SerialNumber, "Import Autopilot identity")) {
        try {
            New-MgDeviceManagementImportedWindowsAutopilotDeviceIdentity -BodyParameter $body | Out-Null
            $ok++
        }
        catch {
            $fail += [pscustomobject]@{ Serial = $r.SerialNumber; Error = $_.Exception.Message }
        }
    }
}
Write-Output ("Imported " + $ok + " of " + $rows.Count + " devices.")
if ($fail) {
    $fail | Format-Table -AutoSize | Out-String | Write-Warning
    Write-Error "Some devices failed to import - review warnings."
}
```

## Lab

**Objective:** Provision a VM through user-driven Autopilot with ESP enforcing a security baseline app.

### Steps

1. Create a Windows 11 VM, boot to OOBE, capture the hash with Get-WindowsAutopilotInfo, and import it with a group tag Lab-Pilot.
2. Create a dynamic device group matching the group tag.
3. Create an Autopilot deployment profile (user-driven, Entra join) and assign to the group.
4. Configure an ESP profile blocking on a Win32 test app and Defender policy.
5. Reset the VM (Autopilot Reset or reinstall) and complete provisioning as a test user with an Intune license.
6. Review the deployment in Autopilot deployment report.

### Validation

OOBE shows the organization branding and enrolls without local account creation.,Desktop is blocked until the Win32 app installs (verify timestamps in IntuneManagementExtension.log).,Device appears Entra-joined and compliant in Intune with BitLocker enabled.,Autopilot deployment report shows a successful deployment under 45 minutes.

## Operational automation

## Automating device provisioning

- Push OEM/reseller registration into the purchase process so hashes never touch IT hands; group tags per persona drive all downstream assignment automatically via dynamic groups.
- Import script (above) covers exceptions and lab devices; run it in a pipeline with certificate-based Graph auth.
- Use Graph to bulk-assign users to devices pre-shipment for a name-on-box experience.
- Lifecycle automation: Autopilot Reset for reassignment, retirement flows that wipe, remove Autopilot registration, and update asset systems via Graph + ITSM webhooks.

## Troubleshooting

### Scenario 1: Device skips Autopilot and shows standard OOBE.

**Likely cause:** Hash not registered, profile not assigned (check ZTDID group membership), or device lacks internet before the Autopilot check.

**Resolution:** Verify the device in Autopilot devices with a profile-assigned state; confirm network reaches ztd.dds.microsoft.com; re-sync and reboot into OOBE.

### Scenario 2: ESP times out at Securing your device.

**Likely cause:** A blocking Win32 app fails or takes longer than the ESP timeout; common with large apps or dependency chains.

**Resolution:** Check IntuneManagementExtension.log on the device; trim blocking-app list, raise timeout, fix app detection rules.

### Scenario 3: Hybrid Autopilot fails at domain join.

**Likely cause:** Offline domain join blob delivery requires line of sight to a DC and healthy Intune connector.

**Resolution:** Validate connector health and DC reachability from the provisioning network - or migrate the design to Entra join with Cloud Kerberos trust.

### Scenario 4: Wrong apps/policies land on a persona's device.

**Likely cause:** Group tag missing or dynamic group rule mismatch.

**Resolution:** Correct the group tag on the Autopilot object, verify dynamic membership evaluation, and re-provision.

## Interview questions

### 1. Why is Entra join preferred over hybrid join for Autopilot?

Hybrid Autopilot needs DC line-of-sight and the offline-domain-join connector during provisioning - fragile for remote users and adds failure modes. Entra join removes those dependencies; on-prem resource access is solved with Windows Hello for Business Cloud Kerberos trust, which issues Kerberos tickets against AD without the device being domain-joined. Microsoft's direction and reliability data both favor Entra join; hybrid remains only for legacy app constraints that hard-require domain-joined state.

### 2. How do you keep Autopilot provisioning times acceptable?

Ruthlessly minimize ESP blocking apps to the security-critical set; deliver everything else post-desktop. Package large apps efficiently (Win32 with good detection, no MSI-inside-MSI), avoid app dependency chains in the blocking set, use pre-provisioning for technician-staged devices to move the heavy device phase out of the user's unboxing, and monitor the Autopilot deployment report to catch profile or app regressions early.

### 3. How does device-based targeting work from purchase to policy?

The reseller registers the hash with a group tag reflecting the persona (for example Kiosk-Retail). A dynamic Entra group matches the tag through the device's physical IDs attribute. That group is assigned the Autopilot profile, ESP profile, compliance policies, configuration profiles, and app assignments. The result: procurement metadata alone determines the device's entire configuration - no manual IT step per device.

## Certification alignment

- MD-102 - Deploy Windows client with Autopilot
- MS-102 - Plan Microsoft 365 device services rollout
- SC-300 - Device identities and join types in Entra

## References

- Microsoft Learn - Windows Autopilot documentation
- Microsoft Learn - Enrollment Status Page configuration
- Microsoft Learn - Cloud Kerberos trust deployment

## Suggested video search

Windows Autopilot user driven Entra join end to end setup

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
