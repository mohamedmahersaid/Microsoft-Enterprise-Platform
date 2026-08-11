---
id: 'ms-entra-connect-sync'
title: 'Entra Connect Sync and Cloud Sync'
level: 'Intermediate'
forest: 'Microsoft Ecosystem'
tree: 'Windows Server & Hybrid Identity'
branch: 'Entra ID & Hybrid Identity'
---

# Entra Connect Sync and Cloud Sync

**Level:** Intermediate
**Tree:** [Windows Server & Hybrid Identity](../README.md)
**Branch:** [Entra ID & Hybrid Identity](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Entra Connect Sync and Cloud Sync

Hybrid identity projects on-premises AD objects into Entra ID so one identity works across Microsoft 365, Azure, and SaaS. Two engines exist. **Entra Connect Sync** is the full-featured on-premises appliance: declarative provisioning rules, filtering by OU/attribute, password hash sync (PHS), pass-through authentication (PTA), federation integration, Exchange hybrid writeback, and device writeback. **Entra Cloud Sync** runs lightweight agents and moves the sync logic to the cloud; it supports multi-forest disconnected topologies and lightweight HA by just installing more agents, but lacks some advanced features (for example device writeback and complex custom rules).

Authentication choice is an architecture decision:

- **PHS** - hashes of hashes synced to Entra; simplest, enables leaked-credential detection, and keeps sign-in working if on-premises is down. Recommended default.
- **PTA** - validation against on-prem DCs via agents; no password data in cloud, but availability depends on agents and DCs.
- **Federation (AD FS)** - only for hard requirements like smartcard-only or third-party MFA on-premises; adds an entire farm to operate and is being actively retired by most enterprises.

Critical operational facts: the sourceAnchor (ms-DS-ConsistencyGuid) binds objects across systems; soft-match uses SMTP/UPN. Sync cycles run every 30 minutes; staging-mode servers give warm standby. Always enable PHS as a backup even with PTA or federation, and protect the Connect server as Tier 0 because it holds credentials able to write to both directories.

## Architecture and flow

```mermaid
flowchart LR
    subgraph OnPrem[On-premises]
      AD[(AD DS)] --> SYNC[Entra Connect Sync Server - Tier 0]
      AD --> AG1[Cloud Sync Agent 1]
      AD --> AG2[Cloud Sync Agent 2]
    end
    SYNC -- PHS / PTA config --> EID[Entra ID Tenant]
    AG1 --> EID
    AG2 --> EID
    EID --> M365[Microsoft 365]
    EID --> AZ[Azure RBAC]
    EID --> SAAS[SAML/OIDC SaaS Apps]
```

## Commands

### Command 1

Trigger an immediate delta synchronization cycle.

```text
Start-ADSyncSyncCycle -PolicyType Delta
```

### Command 2

Show sync interval, next cycle, and whether the scheduler is suspended.

```text
Get-ADSyncScheduler
```

### Command 3

Check whether a sync run is currently in progress.

```text
Get-ADSyncConnectorRunStatus
```

### Command 4

Diagnose password hash synchronization health end to end.

```text
Invoke-ADSyncDiagnostics -PasswordSync
```

### Command 5

Verify the sourceAnchor binding of a synced user via Microsoft Graph PowerShell.

```text
Get-EntraUser -UserId user@contoso.com | Select-Object OnPremisesImmutableId
```

## Automation scripts

### Test-HybridIdentityHealth.ps1

```powershell
[CmdletBinding()]
param(
    [int]$MaxSyncAgeMinutes = 45,
    [string]$ReportPath = "C:\Reports\hybrid-health.json"
)
$ErrorActionPreference = "Stop"
$report = [ordered]@{ Timestamp = (Get-Date).ToString("o"); Checks = @() }

function Add-Check([string]$name, [bool]$ok, [string]$detail) {
    $script:report.Checks += [ordered]@{ Name = $name; Healthy = $ok; Detail = $detail }
}

try {
    $sched = Get-ADSyncScheduler
    Add-Check "SchedulerEnabled" (-not $sched.SyncCycleEnabled -eq $false) ("SyncCycleEnabled=" + $sched.SyncCycleEnabled)

    $lastRun = Get-ADSyncRunProfileResult -NumberRequested 1 | Select-Object -First 1
    if ($lastRun) {
        $ageMin = [int]((Get-Date) - $lastRun.EndDate).TotalMinutes
        Add-Check "RecentSyncRun" ($ageMin -le $MaxSyncAgeMinutes) ("Last run " + $ageMin + " minutes ago, result " + $lastRun.Result)
        Add-Check "LastRunSuccess" ($lastRun.Result -eq "success") ("Result=" + $lastRun.Result)
    } else {
        Add-Check "RecentSyncRun" $false "No run history found"
    }

    $errors = Get-ADSyncConnector | ForEach-Object {
        Get-ADSyncCSObject -ConnectorName $_.Name -StartIndex 0 -MaxResultCount 1 -ErrorAction SilentlyContinue
    }
    Add-Check "ConnectorsReadable" ($null -ne $errors) "Connector spaces enumerable"
}
catch {
    Add-Check "EngineReachable" $false $_.Exception.Message
}

New-Item -ItemType Directory -Path (Split-Path $ReportPath) -Force | Out-Null
$report | ConvertTo-Json -Depth 4 | Set-Content -Path $ReportPath -Encoding UTF8
$bad = @($report.Checks | Where-Object { -not $_.Healthy })
if ($bad.Count -gt 0) {
    Write-Error ("Hybrid identity health FAILED: " + (($bad | ForEach-Object Name) -join ", "))
}
Write-Output ("Health report written to " + $ReportPath)
```

## Lab

**Objective:** Deploy Entra Connect in a lab tenant with PHS, OU filtering, and a staging server, then test failover.

### Steps

1. Prepare a lab AD forest and a trial Entra tenant with a verified routable UPN suffix.
2. Run IdFix to find attribute problems, then install Entra Connect with custom settings, PHS, and OU filtering to a Sync-Scope OU.
3. Confirm users appear in Entra with correct UPNs and immutable IDs.
4. Install a second Connect server in staging mode from the same config export.
5. Simulate primary failure: disable its scheduler, take the staging server out of staging, and verify sync resumes.

### Validation

Start-ADSyncSyncCycle Delta completes with result success on the active server.,A password change on-premises signs in to portal.office.com within a few minutes.,Staging server shows identical pending exports (none unexpected) before promotion.,Get-EntraUser shows OnPremisesSyncEnabled true for scoped users only.

## Operational automation

## Automating hybrid identity operations

- Monitor with **Entra Connect Health** and alert on sync errors and agent outages; supplement with the health script above on a 15-minute schedule.
- Export server configuration JSON after every change and commit to Git for disaster recovery rebuilds.
- Use Microsoft Graph PowerShell in pipelines to reconcile expected vs actual synced object counts.
- For Cloud Sync, manage provisioning configuration through the Graph API so scoping filters are code-reviewed before deployment.

## Troubleshooting

### Scenario 1: User exists on-premises but never appears in Entra ID.

**Likely cause:** Object is outside the sync OU scope, filtered by attribute (for example adminDescription), or has a duplicate proxyAddress/UPN causing an export error.

**Resolution:** Check connector space with CSExport or the Synchronization Service Manager, fix scoping or the duplicate attribute, run a delta sync.

### Scenario 2: Sign-in fails cloud-side right after on-prem password change.

**Likely cause:** Password hash sync delay or PHS failure for that object.

**Resolution:** Run Invoke-ADSyncDiagnostics -PasswordSync, verify the AD account is not excluded (adminCount=1 accounts with inheritance issues), force a full password sync for the connector if needed.

### Scenario 3: Duplicate user in Entra after Exchange migration (user_conflict).

**Likely cause:** Soft-match failed because SMTP/UPN differ, creating a second cloud object.

**Resolution:** Set the correct immutable ID via a hard-match: clear the cloud duplicate, set OnPremisesImmutableId from ms-DS-ConsistencyGuid, resync.

### Scenario 4: All sync stopped; scheduler shows suspended.

**Likely cause:** An upgrade or admin left the scheduler suspended, or the run profile is stuck.

**Resolution:** Set-ADSyncScheduler -SyncCycleEnabled 1 after confirming no run in progress with Get-ADSyncConnectorRunStatus.

## Interview questions

### 1. Compare PHS, PTA, and federation and give your default recommendation.

PHS syncs salted, iterated hash derivatives to Entra: resilient (cloud auth survives on-prem outage), enables Entra ID Protection leaked-credential detection, minimal infrastructure. PTA keeps validation on-premises via outbound-only agents: satisfies do-not-store-passwords-in-cloud policies but inherits on-prem availability risk. Federation (AD FS) supports advanced claims scenarios and on-prem MFA but adds a certificate- and farm-management burden and a larger attack surface. Default: PHS with staged rollout; PTA only for explicit policy; federation only for immovable requirements, with PHS enabled as fallback in every case.

### 2. What is sourceAnchor and why does it matter during migrations?

sourceAnchor (immutable ID) is the durable join key between an AD object and its Entra object, by default derived from ms-DS-ConsistencyGuid. During forest migrations or Connect rebuilds it must be preserved, otherwise objects hard-fail to match and you get duplicates or, worse, mismatched identities. ms-DS-ConsistencyGuid was chosen over objectGUID precisely so it can be written to the new object in cross-forest moves.

### 3. How do you make Entra Connect highly available?

Connect Sync supports one active server plus any number of staging-mode servers holding full state but not exporting. HA is a documented manual or scripted failover: verify staging health, disable the failed server, switch staging off. For genuine active-active resilience, Cloud Sync agents provide it natively, so some architects run Cloud Sync for simple user/group sync and keep Connect Sync only for features that require it.

### 4. Why must the Connect server be treated as Tier 0?

It stores credentials for an AD account with directory replication rights (for PHS it can DCSync all password hashes) and an Entra account with directory write powers. Compromise equals full hybrid takeover. Therefore: dedicated hardened server, no internet browsing, Tier 0 admin access only from PAWs, local firewall, TPM/BitLocker, and monitoring of its service account usage for DCSync-like behavior from unexpected hosts.

## Certification alignment

- SC-300 - Implement and manage hybrid identity
- AZ-800 - Integrate AD DS with Entra ID (hybrid identity)
- MS-102 - Manage identity synchronization for Microsoft 365

## References

- Microsoft Learn - What is Entra Connect Sync / Cloud Sync
- Microsoft Learn - Choose the right authentication method for Entra hybrid identity
- Microsoft Learn - Entra Connect: staging server and disaster recovery

## Suggested video search

Entra Connect sync vs cloud sync hybrid identity architecture

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
