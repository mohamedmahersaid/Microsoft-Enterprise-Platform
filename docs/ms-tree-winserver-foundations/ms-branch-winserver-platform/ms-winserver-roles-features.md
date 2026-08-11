---
id: 'ms-winserver-roles-features'
title: 'Windows Server Roles Features and Server Manager Deployment Fundamentals'
level: 'Beginner'
forest: 'Microsoft Ecosystem'
tree: 'Windows Server Platform Foundations'
branch: 'Roles, Features and Web Workload Hosting'
---

# Windows Server Roles Features and Server Manager Deployment Fundamentals

**Level:** Beginner
**Tree:** [Windows Server Platform Foundations](../README.md)
**Branch:** [Roles, Features and Web Workload Hosting](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Windows Server Roles, Features and Deployment Fundamentals

Windows Server ships as a minimal base and you compose it. **Roles** are what the server *is for* — Active Directory Domain Services, DNS, DHCP, File Services, Web Server. **Features** are supporting capability — .NET, failover clustering, BitLocker, Windows Backup. The distinction matters because roles carry **role services** underneath them and features generally do not.

## Why composition rather than a full install

Every installed role is attack surface, patch surface and something to monitor. A domain controller that also runs IIS because someone needed a test page has doubled its exposure for no reason.

The security guidance that follows is simply **install only what the server is for**, and it is more consequential than it sounds: role removal on a running production server is disruptive, so the composition decision is effectively made once at build.

## Installation options change what is possible

**Desktop Experience** includes the full GUI. **Server Core** has no desktop shell — smaller footprint, fewer patches, materially smaller attack surface, and it is the recommended default for infrastructure roles. Some applications will not run on it, and that is discovered late if nobody checked.

The practical consequence is that **Core versus Desktop Experience is not convertible after installation** in modern releases. Choosing wrong means a rebuild.

**Azure Edition** and the various licensing SKUs (Standard, Datacenter) change virtualisation rights rather than features, which is a licensing decision rather than a technical one.

## Server Manager and the shift to remote management

Server Manager manages **server groups**, not one server. That is the design intent people miss: you add servers to a pool and manage the estate, rather than logging in to each one.

The operational rule that follows is **do not administer from the console**. Administering a server by RDP-ing to it puts privileged credentials on that machine, where they can be harvested if it is compromised. Remote management with **PowerShell remoting**, **RSAT** or **Windows Admin Center** keeps the credential on the admin workstation.

This is why a modern Windows estate is administered from a small number of hardened admin workstations rather than from wherever the administrator happens to be.

## Dependencies are automatic and worth reading

Adding a role pulls its prerequisites automatically. That is convenient and it is also how servers acquire components nobody chose — installing Web Server pulls a set of role services whose defaults are not always what you want.

**Read what is being added before confirming.** The default IIS role service set, for example, includes modules many estates then have to disable for hardening.

## Configuration belongs in code

Installing roles by clicking through Server Manager is fine to learn on and wrong at scale. **PowerShell** (**Install-WindowsFeature**) and **Desired State Configuration** or Ansible give you a server composition that is reproducible, reviewable and rebuildable — which is what makes a server cattle rather than a pet.

## Architecture and flow

```mermaid
flowchart TD
    W["Windows Server ships MINIMAL - you compose it"] --> R["ROLES - what the server is FOR"]
    R --> R1["AD DS · DNS · DHCP · File Services · Web Server"]
    R --> R2["Roles carry ROLE SERVICES underneath"]
    W --> F["FEATURES - supporting capability"]
    F --> F1[".NET · failover clustering · BitLocker · Windows Backup"]
    F --> F2["Generally no sub-services"]
    C["Why compose rather than install everything"] --> C1["Every role is attack surface, patch surface, monitoring surface"]
    C1 --> C2["A DC also running IIS doubled exposure for no reason"]
    C --> C3["Install ONLY what the server is for"]
    C3 --> C4["Role removal on a running server is disruptive"]
    C4 --> C5["So composition is effectively decided ONCE at build"]
    I["Installation options"] --> I1["DESKTOP EXPERIENCE - full GUI"]
    I --> I2["SERVER CORE - no shell"]
    I2 --> I2a["Smaller footprint · fewer patches · smaller attack surface"]
    I2 --> I2b["Recommended default for infrastructure roles"]
    I2 --> I2c["Some applications will not run - discovered late if unchecked"]
    I --> I3["NOT CONVERTIBLE after install in modern releases"]
    I3 --> I4["Choosing wrong means a REBUILD"]
    I --> I5["Standard vs Datacenter changes VIRTUALISATION RIGHTS, not features"]
    S["Server Manager manages SERVER GROUPS, not one server"] --> S1["Add servers to a pool, manage the estate"]
    S --> S2["RULE: do not administer from the console"]
    S2 --> S3["RDP puts privileged credentials ON that machine"]
    S3 --> S4["Harvested if it is compromised"]
    S2 --> S5["PowerShell remoting · RSAT · Windows Admin Center"]
    S5 --> S6["Credential stays on the ADMIN WORKSTATION"]
    S6 --> S7["Why estates are run from a few hardened admin workstations"]
    D["Dependencies are automatic"] --> D1["Adding a role pulls prerequisites"]
    D1 --> D2["How servers acquire components nobody chose"]
    D2 --> D3["Read what is being added BEFORE confirming"]
    D3 --> D4["Default IIS role services include modules many estates then disable"]
    P["Configuration belongs in CODE"] --> P1["Clicking through Server Manager: fine to learn, wrong at scale"]
    P --> P2["Install-WindowsFeature · DSC · Ansible"]
    P2 --> P3["Reproducible · reviewable · rebuildable"]
    P3 --> P4["What makes a server cattle rather than a pet"]
```

## Commands

### Command 1

List what is actually installed and whether each item is a role, role service or feature

```text
Get-WindowsFeature | Where-Object InstallState -eq Installed | Select-Object Name, DisplayName, FeatureType
```

### Command 2

Preview what a role installation would pull in, since dependencies are added automatically

```text
Install-WindowsFeature -Name Web-Server -IncludeManagementTools -WhatIf
```

### Command 3

Show the role-service tree under a role so the default set can be read before confirming

```text
Get-WindowsFeature -Name Web-* | Select-Object Name, InstallState, Depth | Format-Table -AutoSize
```

### Command 4

Determine whether the server is Server Core or Desktop Experience, which is not convertible after install

```text
Get-ComputerInfo -Property WindowsInstallationType, OsName, OsVersion
```

### Command 5

Install management tools on the admin workstation rather than administering from the server console

```text
Install-WindowsFeature -Name RSAT-AD-Tools, RSAT-DNS-Server -ComputerName ADMINWS01
```

### Command 6

Administer remotely so privileged credentials stay on the admin workstation rather than the target

```text
Enter-PSSession -ComputerName SRV01 -Credential (Get-Credential)
```

### Command 7

Capture the composition as a baseline that a configuration-as-code definition can be built from

```text
Get-WindowsFeature | Where-Object InstallState -eq Installed | Export-Csv baseline.csv -NoTypeInformation
```

## Automation scripts

### audit-server-composition.ps1

```powershell
# Compares installed roles and features across an estate against a declared baseline,
# and flags servers carrying roles their stated purpose does not require.
#
# Every installed role is attack surface, patch surface and something to monitor. The
# classic finding is a domain controller that also runs IIS because someone needed a test
# page - exposure doubled for no reason. It matters because role removal on a running
# production server is disruptive, so composition is effectively decided once at build and
# then never revisited.
#
# Baseline CSV:  purpose,allowed_features
#                domain-controller,"AD-Domain-Services;DNS;RSAT-AD-Tools"
#                web,"Web-Server;Web-Mgmt-Console;NET-Framework-45-ASPNET"
#
# Inventory CSV: server,purpose
#                DC01,domain-controller
#                WEB01,web

[CmdletBinding()]
param(
    [Parameter(Mandatory)][string]$BaselineCsv,
    [Parameter(Mandatory)][string]$InventoryCsv,
    [switch]$IncludeCoreCheck
)
$ErrorActionPreference = 'Stop'

if (-not (Test-Path $BaselineCsv))  { throw "Baseline not found: $BaselineCsv" }
if (-not (Test-Path $InventoryCsv)) { throw "Inventory not found: $InventoryCsv" }

$baseline = @{}
foreach ($row in Import-Csv $BaselineCsv) {
    $baseline[$row.purpose] = @($row.allowed_features -split ';' | ForEach-Object { $_.Trim() } |
                                Where-Object { $_ })
}

$findings = New-Object System.Collections.Generic.List[object]

foreach ($row in Import-Csv $InventoryCsv) {
    $server  = $row.server
    $purpose = $row.purpose

    if (-not $baseline.ContainsKey($purpose)) {
        Write-Warning "$server declares purpose '$purpose' which is not in the baseline"
        continue
    }

    try {
        $installed = Get-WindowsFeature -ComputerName $server -ErrorAction Stop |
                     Where-Object { $_.InstallState -eq 'Installed' -and $_.FeatureType -eq 'Role' }
    }
    catch {
        Write-Warning ("{0}: unreachable - {1}" -f $server, $_.Exception.Message)
        continue
    }

    $allowed = $baseline[$purpose]
    $extra   = @($installed | Where-Object { $allowed -notcontains $_.Name })

    foreach ($e in $extra) {
        $findings.Add([pscustomobject]@{
            Server  = $server
            Purpose = $purpose
            Role    = $e.Name
            Display = $e.DisplayName
        })
    }

    if ($IncludeCoreCheck) {
        $info = Get-ComputerInfo -ComputerName $server -Property WindowsInstallationType -ErrorAction SilentlyContinue
        if ($info -and $info.WindowsInstallationType -ne 'Server Core') {
            Write-Host ("  {0}: Desktop Experience. Server Core is the recommended default for" -f $server)
            Write-Host      '         infrastructure roles - smaller footprint, fewer patches, smaller'
            Write-Host      '         attack surface. Note it is NOT convertible after installation, so'
            Write-Host      '         moving to Core means a rebuild rather than a change.'
        }
    }
}

if ($findings.Count -eq 0) {
    Write-Host 'Every server carries only the roles its purpose requires.'
    exit 0
}

Write-Host ''
Write-Host ("ROLES BEYOND DECLARED PURPOSE: {0}" -f $findings.Count)
$findings | Sort-Object Server | Format-Table Server, Purpose, Role, Display -AutoSize

Write-Host ''
Write-Host 'Each of these is attack surface, patch surface and monitoring surface that the'
Write-Host 'server was not built for. Remember that adding a role pulls its prerequisites'
Write-Host 'automatically, which is how servers acquire components nobody chose - so some of'
Write-Host 'the above will be dependencies rather than deliberate installs.'
Write-Host ''
Write-Host 'Removal on a running production server is disruptive. Where a role cannot safely be'
Write-Host 'removed, the durable fix is to define composition as code (Install-WindowsFeature'
Write-Host 'in DSC or Ansible) and rebuild, which is what makes a server cattle rather than a pet.'
exit 1
```

## Lab

**Objective:** Compose a Windows Server for a single purpose, observe what dependencies are pulled in automatically, and demonstrate why administration belongs on a separate workstation.

### Steps

1. List the roles and features installed on a base Windows Server installation.
2. Preview a Web Server role installation without committing it and record every item it would add.
3. Identify which of those additions are dependencies rather than things you chose.
4. Install the role and compare the result against your prediction.
5. Determine whether the server is Server Core or Desktop Experience.
6. Establish whether it can be converted, and record what changing it would actually require.
7. Install the remote administration tools on a separate workstation rather than on the server.
8. Administer the server remotely over PowerShell remoting and confirm the operation succeeds.
9. Explain what would be exposed if that administration had been done by RDP to the console.
10. Export the installed feature set and write it as an Install-WindowsFeature definition that would rebuild the server.

### Validation

The dependency set pulled in by the role is identified before installation, not after.,The installation type is determined and the cost of changing it is correctly stated as a rebuild.,Remote administration succeeds without a console session, and the credential exposure difference is articulated.,A reproducible composition definition exists that would rebuild the server.

## Operational automation

## Automating server composition

**Define composition as code and rebuild rather than remediate.** **Install-WindowsFeature** inside DSC or Ansible gives a server that is reproducible and reviewable, which matters because role removal on a running server is disruptive enough that most estates simply live with the drift.

**Audit installed roles against declared purpose on a schedule.** The finding is almost always a role that arrived as a dependency rather than a decision, and it is invisible unless something compares against an intended baseline.

**Default new infrastructure servers to Server Core and make Desktop Experience the exception that needs a reason.** It is not convertible afterwards, so the default is the decision.

**Enforce remote administration rather than console access.** Administering by RDP places privileged credentials on the managed machine, and the control that actually prevents it is restricting who may open a session at all.

## Troubleshooting

### Scenario 1: A server ended up running roles nobody remembers installing

**Likely cause:** Adding a role pulls its prerequisites automatically, so components arrive as dependencies rather than decisions

**Resolution:** Preview installations before confirming and audit installed roles against declared purpose; removal later is disruptive enough that most estates never do it

### Scenario 2: An application would not install on a newly built server

**Likely cause:** The server was built as Server Core and the application requires the full desktop shell

**Resolution:** Confirm application support for Core before building; Core and Desktop Experience are not convertible in modern releases, so this is a rebuild rather than a change

### Scenario 3: Credentials were harvested from a compromised member server

**Likely cause:** Administration was performed by RDP to the console, which places privileged credentials on the managed machine

**Resolution:** Administer remotely with PowerShell remoting, RSAT or Windows Admin Center from a hardened admin workstation so the credential never lands on the target

### Scenario 4: A hardening baseline required disabling several IIS modules immediately after install

**Likely cause:** The default Web Server role service set is broader than most estates want

**Resolution:** Read the role services being added before confirming and install a reduced set explicitly rather than accepting defaults and remediating

### Scenario 5: Rebuilding a failed server took days because nobody knew its configuration

**Likely cause:** Composition was performed by clicking through Server Manager and never recorded

**Resolution:** Export the feature set and maintain it as an Install-WindowsFeature definition in source control, so the build is reproducible

### Scenario 6: A domain controller was found to be running a web server

**Likely cause:** A role was added for a short-term need and never removed, doubling the attack and patch surface of a Tier-0 asset

**Resolution:** Treat role composition on domain controllers as a controlled change; the exposure is disproportionate because of what the machine holds

## Interview questions

### 1. What is the difference between a role and a feature?

A role is what the server is for — Active Directory Domain Services, DNS, DHCP, File Services, Web Server — and roles carry role services underneath them, which is where the composition detail lives. A feature is supporting capability that is not the server purpose: .NET, failover clustering, BitLocker, Windows Backup. The practical importance is not the taxonomy but what follows from it. Windows Server ships minimal and you compose it, and every role you add is attack surface, patch surface and something to monitor. So the guidance is to install only what the server is for. That sounds obvious until you notice how servers actually acquire roles: adding one pulls its prerequisites automatically, so components arrive as dependencies rather than as decisions, and nobody reads the list before confirming.

### 2. Server Core or Desktop Experience?

Core by default for infrastructure roles — smaller footprint, fewer patches, materially smaller attack surface. Desktop Experience should be the exception that needs a stated reason, usually an application that will not run without the shell. The reason this matters more than a typical default is that the two are not convertible after installation in modern releases. Choosing Desktop Experience because it was familiar, and then wanting Core, means a rebuild rather than a change. So it is worth confirming application support for Core before the build rather than discovering it afterwards, and it is worth making Core the platform default so that the decision to deviate is a conscious one. I would separate this from the Standard-versus-Datacenter question, which sounds similar and is not — that one changes virtualisation rights rather than features, and it is a licensing decision.

### 3. Why should you not administer a server from its console?

Because an interactive session places privileged credentials on the machine you are administering, and if that machine is compromised the credentials can be harvested from it. That turns a member-server compromise into a domain-wide one, which is exactly the escalation path most Windows estate attacks rely on. The alternative is remote administration — PowerShell remoting, RSAT, Windows Admin Center — where the credential stays on the admin workstation and only the operation crosses to the target. It is also the design intent of Server Manager, which manages server groups rather than a single machine: you add servers to a pool and manage the estate from one place. That is why a well-run Windows estate is administered from a small number of hardened admin workstations rather than from wherever the administrator happens to be sitting.

### 4. How should server composition be managed at scale?

As code. Clicking through Server Manager is fine for learning and wrong for an estate, because it produces a configuration nobody can review, reproduce or rebuild. **Install-WindowsFeature** in a DSC configuration or an Ansible role gives you a definition that is in source control, reviewable in a pull request, and sufficient to rebuild the machine — which is what makes a server cattle rather than a pet. That matters specifically here because role removal on a running production server is disruptive, so estates tend to accumulate roles and never shed them. If the composition is code, the answer to drift is to rebuild from the definition rather than to attempt a risky removal, and the drift itself is detectable by comparing installed roles against the declared purpose on a schedule.

## Certification alignment

- Windows Server Hybrid Administrator Associate (AZ-800) — server deployment and management
- Microsoft Certified: Windows Server Hybrid Core Infrastructure (AZ-801)
- CompTIA Server+ — server roles and installation
- Microsoft 365 Certified: Endpoint Administrator — remote management tooling

## References

- Microsoft Learn: Install or uninstall roles, role services, or features
- Microsoft Learn: Install Server Core
- Microsoft: Securing privileged access and admin workstations
- Microsoft Learn: Server Manager overview

## Suggested video search

Windows Server roles features Server Manager Install-WindowsFeature Server Core Desktop Experience remote management RSAT

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
