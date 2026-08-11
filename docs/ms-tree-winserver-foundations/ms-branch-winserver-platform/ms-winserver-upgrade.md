---
id: 'ms-winserver-upgrade'
title: 'Windows Server In-Place Upgrade and Migration Path Planning'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Windows Server Platform Foundations'
branch: 'Roles, Features and Web Workload Hosting'
---

# Windows Server In-Place Upgrade and Migration Path Planning

**Level:** Advanced
**Tree:** [Windows Server Platform Foundations](../README.md)
**Branch:** [Roles, Features and Web Workload Hosting](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Windows Server Upgrade and Migration Paths

The constraint that shapes every plan: **in-place upgrade supports a limited version jump**, generally two releases. An estate on a much older release cannot reach current in one step, and a chain of upgrades multiplies risk rather than dividing it.

That is why **the realistic answer for an old estate is rebuild, not upgrade** — and discovering that late is what turns a refresh into an overrun.

## Four paths, and they are not equally good

**In-place upgrade** preserves the machine, its configuration and its installed software. Fast for a stateful server, and it inherits everything: configuration drift, hand-installed software, and any existing problem.

**Rebuild and migrate the role** — build current, move the workload, decommission. Cleaner, and it depends on automation being complete.

**Migrate the role to a new server**, which for infrastructure roles is genuinely supported: DHCP, file services, AD DS and DNS all have documented migration paths that are better than an upgrade.

**Replace the workload entirely** — move a file server to Azure Files, an application server to App Service or a container. The strategic answer, and the one with the longest lead time.

## Domain controllers are a special and easier case

A DC should almost never be upgraded in place. **Promote a new one, let replication populate it, transfer FSMO roles, demote the old one.** The directory replicates so there is no data migration, and rollback is simply demoting the new controller.

The checks that matter are **functional level** — raising it is one-way and blocks older DCs from joining — and confirming replication is healthy before you start, because an upgrade on a broken replication topology propagates the problem.

## What breaks, and it is rarely Windows

The operating system upgrade generally works. What fails is above it:

**Third-party agents** — backup, antivirus, monitoring — that support only the previous version. Support matrices are the usual blocker and the most predictable one.

**Applications with hard version dependencies**, particularly anything with a kernel-mode driver.

**Removed features.** A feature deprecated two releases ago is gone, and configuration referencing it simply fails.

**TLS and cipher changes**, where a newer release disables an algorithm an old client depends on — which presents as a client that can no longer connect rather than as an upgrade failure.

## Doing it safely

**Snapshot or image before starting**, and confirm the rollback restores a bootable machine rather than assuming it. A failed in-place upgrade commonly leaves an unusable server.

**Run the compatibility check** and read the report rather than clicking past it.

**Upgrade a representative server first**, not the easiest one — the easy server teaches you nothing about the estate.

**Check application vendor support before scheduling anything**, because that converts the most likely blocker into a known date.

**Plan the residue.** Something always remains on the old release, and the plan is incomplete until that population has a decision with an owner: extended support, isolation, or accepted risk.

## Architecture and flow

```mermaid
flowchart TD
    C["The constraint that shapes every plan"] --> C1["In-place supports a LIMITED version jump"]
    C1 --> C2["Generally two releases"]
    C2 --> C3["An old estate cannot reach current in one step"]
    C3 --> C4["A chain of upgrades MULTIPLIES risk"]
    C4 --> C5["So for an old estate the answer is REBUILD"]
    C5 --> C6["Discovering that late turns a refresh into an overrun"]
    P{"Four paths, not equally good"} --> P1["IN-PLACE - preserves machine, config, installed software"]
    P1 --> P1a["Fast for a stateful server"]
    P1a --> P1b["Inherits drift, hand-installed software, existing problems"]
    P --> P2["REBUILD AND MIGRATE THE ROLE"]
    P2 --> P2a["Cleaner; depends on automation being complete"]
    P --> P3["MIGRATE THE ROLE to a new server"]
    P3 --> P3a["DHCP, file services, AD DS, DNS have documented paths"]
    P3a --> P3b["Better than an upgrade for infrastructure roles"]
    P --> P4["REPLACE THE WORKLOAD - Azure Files, App Service, containers"]
    P4 --> P4a["Strategic, and the longest lead time"]
    D["Domain controllers are special AND easier"] --> D1["Almost never upgrade one in place"]
    D1 --> D2["Promote new · let replication populate · transfer FSMO · demote old"]
    D2 --> D3["The directory replicates - no data migration"]
    D3 --> D4["Rollback is simply demoting the new controller"]
    D --> D5["Check FUNCTIONAL LEVEL - raising is ONE-WAY"]
    D5 --> D6["Blocks older DCs from joining"]
    D --> D7["Confirm replication is healthy FIRST"]
    D7 --> D8["An upgrade on broken replication propagates the problem"]
    W["What breaks - rarely Windows"] --> W1["THIRD-PARTY AGENTS: backup, AV, monitoring"]
    W1 --> W1a["Support matrices: usual blocker, most predictable"]
    W --> W2["Applications with hard version dependencies"]
    W2 --> W2a["Especially anything with a kernel-mode driver"]
    W --> W3["REMOVED FEATURES - deprecated two releases ago is gone"]
    W3 --> W3a["Configuration referencing it simply fails"]
    W --> W4["TLS and cipher changes"]
    W4 --> W4a["A newer release disables an algorithm an old client needs"]
    W4a --> W4b["Presents as a client that cannot connect, not an upgrade failure"]
    S["Doing it safely"] --> S1["Snapshot, and CONFIRM the rollback boots"]
    S1 --> S2["A failed in-place upgrade commonly leaves an unusable server"]
    S --> S3["Run the compatibility check and READ the report"]
    S --> S4["Upgrade a REPRESENTATIVE server first, not the easiest"]
    S4 --> S5["The easy server teaches you nothing"]
    S --> S6["Check vendor support BEFORE scheduling"]
    S6 --> S7["Converts the likeliest blocker into a known date"]
    S --> S8["Plan the RESIDUE - something always remains"]
    S8 --> S9["Extended support, isolation, or accepted risk WITH AN OWNER"]
```

## Commands

### Command 1

Establish the current release and installation type, which together determine which upgrade paths exist

```text
Get-ComputerInfo -Property WindowsProductName, OsVersion, WindowsInstallationType
```

### Command 2

Read domain and forest functional levels, since raising them is one-way and blocks older controllers

```text
Get-ADDomain | Select-Object DomainMode; Get-ADForest | Select-Object ForestMode
```

### Command 3

Confirm replication is healthy before touching a domain controller, because an upgrade propagates existing problems

```text
repadmin /replsummary; dcdiag /test:replications /q
```

### Command 4

Enumerate third-party software whose vendor support matrix is the usual upgrade blocker

```text
Get-WmiObject Win32_Product | Where-Object { $_.Vendor -notmatch "Microsoft" } | Select-Object Name, Vendor, Version
```

### Command 5

List third-party drivers, since kernel-mode dependencies are the hardest compatibility problem to work around

```text
Get-WindowsDriver -Online | Where-Object { $_.ProviderName -notmatch "Microsoft" } | Select-Object Driver, ProviderName, Version | Select-Object -First 20
```

### Command 6

Record the current TLS position, since a newer release disabling an algorithm presents as clients failing to connect

```text
Get-TlsCipherSuite | Select-Object -ExpandProperty Name | Select-Object -First 20; Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\*\*" -ErrorAction SilentlyContinue
```

### Command 7

Read the setup log and locate the upgrade staging directory, which is where the compatibility report to actually read lives

```text
Get-Content (Join-Path $env:SystemRoot 'Panther\setupact.log') -Tail 40 -ErrorAction SilentlyContinue; Get-ChildItem 'C:\' -Filter '*WINDOWS.~BT*' -Force -ErrorAction SilentlyContinue | Select-Object Name, LastWriteTime
```

## Automation scripts

### plan-winserver-upgrade.ps1

```powershell
# Assesses whether a Windows Server can be upgraded in place, and recommends a path when
# it cannot - leading with the constraint that decides most of these plans.
#
# IN-PLACE UPGRADE SUPPORTS A LIMITED VERSION JUMP, generally two releases. An estate on a
# much older release cannot reach current in one step, and chaining upgrades multiplies risk
# rather than dividing it. So for an old estate the realistic answer is rebuild rather than
# upgrade, and discovering that late is what turns a refresh programme into an overrun.
#
# What actually breaks is rarely Windows. It is third-party agents whose vendor supports
# only the previous version - support matrices are the usual blocker and the most
# predictable one, which means checking them early converts a surprise into a date.
#
# Domain controllers are a special case and an easier one: promote a new controller, let
# replication populate it, transfer FSMO roles, demote the old one. There is no data
# migration because the directory replicates, and rollback is simply demoting the new one.

[CmdletBinding()]
param(
    [string]$TargetVersion = '2022',
    [switch]$SkipInventory
)
$ErrorActionPreference = 'Stop'
$findings = 0

$info = Get-ComputerInfo -Property WindowsProductName, OsVersion, WindowsInstallationType
Write-Host ('CURRENT : {0}' -f $info.WindowsProductName)
Write-Host ('VERSION : {0}' -f $info.OsVersion)
Write-Host ('TYPE    : {0}' -f $info.WindowsInstallationType)
Write-Host ('TARGET  : Windows Server {0}' -f $TargetVersion)
Write-Host ''

# --- version jump ---------------------------------------------------------------------------
Write-Host '1. VERSION JUMP'
$releases = @{ '2012' = 0; '2012 R2' = 1; '2016' = 2; '2019' = 3; '2022' = 4; '2025' = 5 }
$currentKey = ($releases.Keys | Where-Object { $info.WindowsProductName -match [regex]::Escape($_) } |
               Sort-Object { $releases[$_] } -Descending | Select-Object -First 1)
if ($currentKey -and $releases.ContainsKey($TargetVersion)) {
    $jump = $releases[$TargetVersion] - $releases[$currentKey]
    Write-Host ('   {0} -> {1} is a {2}-release jump' -f $currentKey, $TargetVersion, $jump)
    if ($jump -gt 2) {
        Write-Host '   EXCEEDS THE SUPPORTED IN-PLACE JUMP. Reaching the target requires either'
        Write-Host '   a chain of upgrades - which multiplies risk rather than dividing it - or'
        Write-Host '   a rebuild. For an estate this old, rebuild is the realistic answer, and'
        Write-Host '   deciding that now rather than after two failed upgrades saves the'
        Write-Host '   programme.'
        $findings++
    } elseif ($jump -le 0) {
        Write-Host '   already at or beyond the target'
    } else {
        Write-Host '   within the supported in-place range'
    }
} else {
    Write-Host '   could not determine the release - check manually against supported paths'
}

# --- domain controller ----------------------------------------------------------------------
Write-Host ''
Write-Host '2. ROLE'
$isDC = $false
try {
    $isDC = (Get-WmiObject Win32_ComputerSystem).DomainRole -in 4, 5
} catch { }

if ($isDC) {
    Write-Host '   THIS IS A DOMAIN CONTROLLER.'
    Write-Host '   Do not upgrade in place. Promote a new controller, let replication populate'
    Write-Host '   it, transfer FSMO roles, demote the old one. There is no data migration'
    Write-Host '   because the directory replicates, and rollback is simply demoting the new'
    Write-Host '   controller - which makes this both safer and easier than an upgrade.'
    try {
        $dm = (Get-ADDomain).DomainMode
        $fm = (Get-ADForest).ForestMode
        Write-Host ('   domain mode {0} · forest mode {1}' -f $dm, $fm)
        Write-Host '   Raising functional level is ONE-WAY and blocks older controllers from'
        Write-Host '   joining. Confirm every remaining DC can live at the new level first.'
    } catch { }

    $repl = repadmin /replsummary 2>$null | Select-String -Pattern 'error|fail' -SimpleMatch
    if ($repl) {
        Write-Host '   REPLICATION ERRORS PRESENT:'
        $repl | Select-Object -First 5 | ForEach-Object { Write-Host ('     {0}' -f $_.Line.Trim()) }
        Write-Host '   Fix replication before changing anything. An upgrade on a broken topology'
        Write-Host '   propagates the problem rather than resolving it.'
        $findings++
    } else {
        Write-Host '   replication reports no errors'
    }
} else {
    $roles = Get-WindowsFeature | Where-Object { $_.Installed -and $_.FeatureType -eq 'Role' }
    Write-Host ('   installed roles: {0}' -f (($roles.Name) -join ', '))
    foreach ($r in $roles) {
        switch -Wildcard ($r.Name) {
            'DHCP'      { Write-Host '   DHCP has a documented role migration path - better than an upgrade' }
            'FS-*'      { Write-Host '   File services have a documented migration path - consider Azure Files' }
            'DNS'       { Write-Host '   DNS migrates with AD DS if integrated' }
        }
    }
}

# --- third-party software -------------------------------------------------------------------
if (-not $SkipInventory) {
    Write-Host ''
    Write-Host '3. THIRD-PARTY SOFTWARE - the usual blocker'
    $apps = @(Get-WmiObject Win32_Product -ErrorAction SilentlyContinue |
              Where-Object { $_.Vendor -and $_.Vendor -notmatch 'Microsoft' } |
              Select-Object Name, Vendor, Version -Unique)
    if ($apps.Count -eq 0) {
        Write-Host '   none detected'
    } else {
        $apps | Select-Object -First 12 | ForEach-Object {
            Write-Host ('   {0,-40} {1}' -f $_.Name.Substring(0, [Math]::Min(40, $_.Name.Length)), $_.Vendor)
        }
        Write-Host ('   {0} third-party product(s). Check each against its vendor support matrix' -f $apps.Count)
        Write-Host ('   for Windows Server {0} BEFORE scheduling. This is the most likely blocker' -f $TargetVersion)
        Write-Host '   and also the most predictable one - checking early converts a surprise into'
        Write-Host '   a known date.'
        $findings++
    }

    $drivers = @(Get-WindowsDriver -Online -ErrorAction SilentlyContinue |
                 Where-Object { $_.ProviderName -and $_.ProviderName -notmatch 'Microsoft' })
    if ($drivers.Count -gt 0) {
        Write-Host ('   {0} third-party driver(s) - kernel-mode dependencies are the hardest' -f $drivers.Count)
        Write-Host '   compatibility problem to work around, because there is no user-mode shim.'
    }
}

# --- rollback -------------------------------------------------------------------------------------
Write-Host ''
Write-Host '4. ROLLBACK'
$snapshots = $null
try { $snapshots = Get-VM -Name $env:COMPUTERNAME -ErrorAction SilentlyContinue | Get-VMSnapshot } catch { }
if ($snapshots) {
    Write-Host ('   {0} checkpoint(s) present' -f @($snapshots).Count)
} else {
    Write-Host '   NO CHECKPOINT OR IMAGE DETECTED. A failed in-place upgrade commonly leaves an'
    Write-Host '   unusable server, so confirm the rollback actually restores a BOOTABLE machine'
    Write-Host '   rather than assuming it does.'
    $findings++
}

Write-Host ''
Write-Host 'Finally: upgrade a REPRESENTATIVE server first rather than the easiest one - the'
Write-Host 'easy server teaches you nothing about the estate. And plan the residue explicitly,'
Write-Host 'because something always remains on the old release and the plan is incomplete'
Write-Host 'until that population has a decision with a named owner.'

if ($findings -gt 0) { exit 1 }
exit 0
```

## Lab

**Objective:** Determine the correct upgrade path for a server from its version jump and dependencies rather than defaulting to in-place.

### Steps

1. Establish the current release and calculate the version jump to the target.
2. Determine whether that jump is within the supported in-place range.
3. Identify whether the server holds a role with a documented migration path.
4. Enumerate third-party software and drivers installed.
5. Check one vendor support matrix against the target version and record the answer.
6. Take a snapshot and verify the rollback restores a bootable machine.
7. Run the compatibility check and read the resulting report.
8. Perform the upgrade on a representative rather than an easy server.
9. Record what broke and whether it was Windows or something above it.
10. For a domain controller, promote a new one, transfer roles and demote the old, comparing the effort against an upgrade.

### Validation

The version jump is calculated and compared against the supported range.,The rollback is tested and produces a bootable machine rather than being assumed.,At least one vendor support matrix is checked before scheduling.,The domain controller path is shown to require no data migration and to roll back by demotion.

## Operational automation

## Automating upgrade planning

**Inventory by release with the version jump calculated against the target.** It immediately separates the population that can upgrade in place from the population that must be rebuilt, which is the decision that shapes the programme.

**Report third-party software and drivers per server as standing data.** Vendor support matrices are the most likely blocker and the most predictable, so the inventory converts them into a schedule rather than a surprise.

**Verify replication health before any domain controller work, automatically.** An upgrade or promotion on a broken topology propagates the problem across the directory.

**Track the residue continuously.** Something always remains on the old release, and it is the part that quietly disappears from status reporting while remaining in the audit finding.

## Troubleshooting

### Scenario 1: An in-place upgrade is not offered or fails immediately

**Likely cause:** The version jump exceeds the supported range, which is generally two releases

**Resolution:** Rebuild rather than chaining upgrades; chaining multiplies risk instead of dividing it

### Scenario 2: A server upgraded successfully and a backup or antivirus agent stopped working

**Likely cause:** The third-party product supports only the previous Windows version

**Resolution:** Check vendor support matrices before scheduling; this is the most likely blocker and the most predictable one

### Scenario 3: A client can no longer connect after an upgrade

**Likely cause:** The newer release disabled a TLS version or cipher the client depends on

**Resolution:** Record the TLS position before upgrading; this presents as a client problem rather than as an upgrade failure

### Scenario 4: A failed upgrade left an unbootable server

**Likely cause:** No snapshot, or a rollback that was never tested

**Resolution:** Verify the rollback restores a bootable machine before starting; a failed in-place upgrade commonly leaves the server unusable

### Scenario 5: Configuration referencing a Windows feature no longer works

**Likely cause:** The feature was deprecated in an earlier release and removed in this one

**Resolution:** Read the compatibility report rather than clicking past it; removed features are listed explicitly

### Scenario 6: Domain controller upgrade caused directory problems

**Likely cause:** Replication was already unhealthy and the change propagated it

**Resolution:** Promote a new controller instead of upgrading, and confirm replication health before any change

## Interview questions

### 1. What constrains a Windows Server upgrade plan most?

The supported in-place version jump, which is generally two releases. An estate sitting on something much older simply cannot reach current in one step, and chaining upgrades to get there multiplies risk rather than dividing it — each hop carries its own failure probability and its own compatibility surface. So for an old estate the realistic answer is rebuild rather than upgrade, and the expensive mistake is discovering that after two attempted upgrades rather than deciding it at the start. I would calculate the jump per server as the first piece of inventory, because it immediately splits the estate into the population that can be upgraded and the population that must be rebuilt, and those are entirely different pieces of work with different lead times.

### 2. How do you upgrade a domain controller?

You generally do not — you promote a new one, let replication populate it, transfer the FSMO roles, and demote the old one. That is both safer and easier than an in-place upgrade, because the directory replicates so there is no data migration to perform, and the rollback is simply demoting the new controller, which is far cleaner than recovering a half-upgraded server. Two checks before starting. Functional level, because raising it is one-way and will block older domain controllers from joining, so every remaining DC has to be able to live at the new level. And replication health, because performing this on a topology that already has replication errors propagates the problem into the new controller rather than leaving it behind.

### 3. What actually breaks during these upgrades?

Rarely Windows. The operating system upgrade generally works. What fails is above it: third-party agents — backup, antivirus, monitoring — that support only the previous version, applications with hard version dependencies especially anything with a kernel-mode driver, and features that were deprecated two releases ago and are now simply gone, so configuration referencing them fails. The one people miss is TLS and cipher changes: a newer release disables an algorithm that an old client depends on, and that presents as a client which can no longer connect rather than as anything resembling an upgrade failure, so it gets investigated as a network or application problem. Vendor support matrices are the usual blocker and simultaneously the most predictable thing in the plan, which means checking them early converts the likeliest surprise into a known date.

### 4. What would you do before touching anything?

Snapshot, and then verify the rollback actually restores a bootable machine rather than assuming it does — a failed in-place upgrade commonly leaves a server that will not start, and discovering the rollback is broken at that point is the worst case. Run the compatibility check and read the report rather than clicking past it, because removed features and blocking applications are listed there explicitly. Check vendor support before scheduling. And upgrade a representative server first rather than the easiest one, because the easy server passes and teaches you nothing about the estate. The last thing, which is the one that gets dropped, is planning the residue: something always remains on the old release, and the plan is not complete until that population has a decision attached with a named owner — extended support, isolation, or accepted risk.

## Certification alignment

- Windows Server Hybrid Administrator (AZ-800) — server migration and upgrade
- Microsoft Certified: Windows Server Hybrid Core Infrastructure (AZ-801)
- CompTIA Server+ — server upgrades and lifecycle
- ISACA CISA — change and configuration management

## References

- Microsoft Learn: Windows Server upgrade and conversion options
- Microsoft Learn: upgrade domain controllers to a newer Windows Server
- Microsoft Learn: Windows Server Migration Tools and role migration guides
- Microsoft: features removed or no longer developed in Windows Server

## Suggested video search

Windows Server in-place upgrade supported paths two version jump domain controller promote demote FSMO functional level compatibility report vendor support matrix

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
