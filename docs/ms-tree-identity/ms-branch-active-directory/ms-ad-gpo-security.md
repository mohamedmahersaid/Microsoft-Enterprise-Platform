---
id: 'ms-ad-gpo-security'
title: 'Group Policy (GPO), Kerberos and LAPS Hardening for Windows Active Directory'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Windows Server & Hybrid Identity'
branch: 'Active Directory Domain Services'
---

# Group Policy (GPO), Kerberos and LAPS Hardening for Windows Active Directory

**Level:** Advanced
**Tree:** [Windows Server & Hybrid Identity](../README.md)
**Branch:** [Active Directory Domain Services](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Group Policy and AD Security Hardening

Group Policy is the primary configuration and security enforcement engine for domain-joined Windows. GPOs live in two parts: the Group Policy Container in AD and the Group Policy Template in SYSVOL, replicated by DFSR. Processing order is Local, Site, Domain, OU (LSDOU), with later links winning; Enforced links and Block Inheritance modify the flow, and security filtering or WMI filters scope targeting.

An architect treats GPO sprawl as technical debt. Best practice is a small set of purpose-named GPOs (for example SEC-Baseline-Server2022, SEC-Tier0-Restrictions) mapped to a tiered OU model, with Microsoft Security Baselines imported via the Security Compliance Toolkit and LGPO.exe. Central Store in SYSVOL guarantees consistent ADMX templates.

Hardening priorities:

- **Credential protection** - enforce LAPS (Windows LAPS in 2022+/Entra), disable NTLMv1 and LM, enable Credential Guard, and restrict cached credentials on servers.
- **Tiering** - deny logon rights across tiers (Tier 0 accounts cannot log on to Tier 1/2 machines) using User Rights Assignment GPOs.
- **Kerberos hygiene** - enforce AES-only, set short lifetimes for privileged accounts, protect against Kerberoasting by using gMSAs or 25+ character service account passwords.
- **Attack surface** - disable SMBv1, restrict RPC/WMI where possible, enable audit policies matching the Microsoft recommended baseline, and forward events to a SIEM such as Sentinel.

Validate changes with gpresult, Group Policy Modeling, and pilot OUs before broad linking. Every GPO change should flow through change control with a documented rollback (backup with Backup-GPO before edits).

## Architecture and flow

```mermaid
flowchart TD
    A[GPO Authoring - Central Store ADMX] --> B[Test OU Pilot]
    B -->|gpresult validation| C{Pilot healthy?}
    C -->|Yes| D[Link to Production OU]
    C -->|No| E[Rollback via Restore-GPO]
    D --> F[Tier0 OU - Restriction GPOs]
    D --> G[Tier1 Servers - Baseline GPO]
    D --> H[Tier2 Workstations - Baseline + LAPS]
    F --> I[SIEM Audit Forwarding]
    G --> I
    H --> I
```

## Commands

### Command 1

Generate an HTML resultant-set-of-policy report for the computer.

```text
gpresult /h C:\temp\rsop.html /scope computer
```

### Command 2

Force reapplication of all GPOs and reboot if required by a setting.

```text
gpupdate /force /boot
```

### Command 3

Back up every GPO in the domain before a change window.

```text
Backup-GPO -All -Path C:\GpoBackups
```

### Command 4

Export all GPO settings for offline review or diffing.

```text
Get-GPOReport -All -ReportType Xml -Path C:\temp\allgpos.xml
```

### Command 5

Enable auditing of Windows LAPS password reads on an OU.

```text
Set-LapsADAuditing -Identity 'OU=Tier2,DC=corp,DC=contoso,DC=com'
```

## Automation scripts

### Invoke-GpoBackupAndReport.ps1

```powershell
#Requires -Modules GroupPolicy
[CmdletBinding()]
param(
    [Parameter(Mandatory)] [string]$BackupRoot,
    [int]$RetentionDays = 90
)
$ErrorActionPreference = "Stop"
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"
$dest = Join-Path $BackupRoot $stamp
New-Item -ItemType Directory -Path $dest -Force | Out-Null

$results = @()
foreach ($gpo in Get-GPO -All) {
    try {
        $b = Backup-GPO -Guid $gpo.Id -Path $dest
        $results += [pscustomobject]@{ Name = $gpo.DisplayName; Id = $gpo.Id; BackupId = $b.Id; Status = "OK" }
    }
    catch {
        $results += [pscustomobject]@{ Name = $gpo.DisplayName; Id = $gpo.Id; BackupId = $null; Status = $_.Exception.Message }
    }
}
$results | Export-Csv -Path (Join-Path $dest "backup-report.csv") -NoTypeInformation

# Retention cleanup with safety check
Get-ChildItem -Path $BackupRoot -Directory |
    Where-Object { $_.Name -match "^\d{8}-\d{6}$" -and $_.CreationTime -lt (Get-Date).AddDays(-$RetentionDays) } |
    Remove-Item -Recurse -Force -Confirm:$false

$failed = $results | Where-Object Status -ne "OK"
if ($failed) {
    Write-Error ("GPO backup completed with failures: " + ($failed.Name -join ", "))
} else {
    Write-Output ("Backed up " + $results.Count + " GPOs to " + $dest)
}
```

## Lab

**Objective:** Import the Microsoft security baseline, implement tiered logon restrictions, and prove rollback works.

### Steps

1. Download the Security Compliance Toolkit and copy ADMX files to the SYSVOL Central Store.
2. Import the Windows Server 2022 Member Server baseline into a new GPO with LGPO.exe or Import-GPO.
3. Create SEC-Tier0-DenyLogon GPO denying interactive and network logon for Tier1/Tier2 admin groups on Tier 0 OU.
4. Deploy Windows LAPS policy to the Tier2 workstations OU.
5. Back up all GPOs, then intentionally misconfigure the baseline and restore from backup.

### Validation

gpresult /h on a member server shows the baseline GPO applied and winning.,A Tier2 admin attempting RDP to a DC receives a logon denied error.,Get-LapsADPassword returns a managed password for a pilot workstation.,Restore-GPO returns the modified GPO to its previous settings, confirmed via Get-GPOReport diff.

## Operational automation

## Automating Group Policy

- Nightly Backup-GPO to a versioned share plus Git commit of Get-GPOReport XML gives you diffable GPO history.
- Use the **PolicyFileEditor** or LGPO.exe in pipelines to stamp registry-based settings into baseline GPOs.
- Drift detection: scheduled script compares production GPO reports against approved XML in Git and opens a ticket on mismatch.
- For cloud-managed devices, translate GPO baselines to Intune Settings Catalog with Group Policy Analytics to plan migration.

## Troubleshooting

### Scenario 1: GPO shows in gpresult under Denied with reason Inaccessible.

**Likely cause:** Authenticated Users lost Read on the GPO after aggressive security filtering (post-MS16-072 computer context reads).

**Resolution:** Re-add Authenticated Users (or Domain Computers) with Read (not Apply) on the GPO delegation tab.

### Scenario 2: New settings never reach clients in one site.

**Likely cause:** SYSVOL DFSR backlog so the GPT version lags the GPC version.

**Resolution:** Compare version numbers in AD vs SYSVOL (gpotool or Get-GPO), resolve DFSR backlog, event 4012 recovery if needed.

### Scenario 3: WMI-filtered GPO applies to no machines.

**Likely cause:** WMI query is invalid or evaluates false on targets (for example wrong ProductType).

**Resolution:** Test the query with Get-CimInstance on a target, correct the filter, and re-run gpupdate.

### Scenario 4: Users complain of slow logons after a new GPO.

**Likely cause:** Synchronous processing forced by drive maps/folder redirection or a script that waits on network.

**Resolution:** Review Group Policy operational log timings (event 8000/5326), remove legacy logon scripts, prefer asynchronous-safe settings.

## Interview questions

### 1. Explain GPO precedence and how Enforced and Block Inheritance interact.

Processing is Local, Site, Domain, OU with the closest OU link applied last and winning conflicts. Block Inheritance on an OU discards links from above; Enforced on a link overrides Block Inheritance and also wins conflicts against lower links. Loopback processing further replaces or merges user settings based on the computer location, common on RDS hosts and kiosks.

### 2. How do you prevent Kerberoasting in an AD environment?

Kerberoasting abuses RC4 TGS tickets for accounts with SPNs whose passwords are crackable offline. Mitigations: migrate services to group managed service accounts with 240-byte rotating secrets, enforce AES-only on service accounts, use 25+ character random passwords where gMSA is impossible, monitor event 4769 for RC4 requests, and place honeypot SPN accounts to alert on enumeration.

### 3. What is your rollback plan for a bad security baseline change?

Before linking, Backup-GPO the target and export an XML report. Pilot on a test OU with representative workloads. If production breaks, unlink first (fast, non-destructive), then Restore-GPO from the pre-change backup if edits were in-place. Because unlink removal is immediate at next refresh, most incidents resolve within one gpupdate cycle; document the change and add the failing setting to the pilot test matrix.

### 4. How does Windows LAPS improve on legacy LAPS?

Windows LAPS is built into the OS (no MSI), can back passwords up to Entra ID or AD, supports password encryption in AD, automatic rotation after authenticated use, DSRM account management on DCs, and richer auditing of retrievals. It removes the legacy AdmPwd schema dependency and integrates with Intune policy for cloud-managed devices.

## Certification alignment

- AZ-801 - Secure Windows Server (baselines, LAPS, credential protection)
- SC-300 - Plan and implement identity governance controls
- MD-102 - Manage device configuration with policy

## References

- Microsoft Security Compliance Toolkit documentation
- Microsoft Learn - Windows LAPS overview
- Microsoft Learn - Group Policy processing order and precedence

## Suggested video search

Group Policy security baseline hardening Active Directory tiering

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
