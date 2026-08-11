---
id: 'ms-ad-forest-design'
title: 'AD DS Forest and Domain Design'
level: 'Intermediate'
forest: 'Microsoft Ecosystem'
tree: 'Windows Server & Hybrid Identity'
branch: 'Active Directory Domain Services'
---

# AD DS Forest and Domain Design

**Level:** Intermediate
**Tree:** [Windows Server & Hybrid Identity](../README.md)
**Branch:** [Active Directory Domain Services](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# AD DS Forest and Domain Design

Active Directory Domain Services (AD DS) is the authoritative identity store for most enterprises. The **forest** is the security boundary: everything inside a forest implicitly trusts the schema, the Configuration partition, and the Enterprise Admins group. A **domain** is only a replication and administration boundary, not a security boundary, which is why modern designs prefer a single forest with a single domain unless there is a hard requirement (regulatory isolation, hostile business units, or an acquisitions strategy that demands a red-forest / ESAE-style admin forest).

Key design decisions an architect must document:

- **Forest count** - single production forest plus, optionally, a hardened privileged-access forest for Tier 0 admin accounts.
- **Domain and DNS namespace** - use a delegated subdomain of a registered public name such as corp.contoso.com; never use .local for new deployments because it complicates certificates and Entra ID matching.
- **Sites and subnets** - map every routable subnet to an AD site so clients authenticate against local domain controllers and replication uses site links with sensible costs and schedules.
- **FSMO placement** - keep the PDC emulator and RID master on a well-connected DC in the hub site; document seizure procedures.
- **OU model** - build OUs for delegation and Group Policy targeting, not to mirror the org chart. A common pattern is Tier 0 / Tier 1 / Tier 2 OU trees aligned with the enterprise access model.

Replication uses multi-master USN-based change propagation with the Knowledge Consistency Checker building the topology. Architects must plan tombstone lifetime, backup cadence, and at least two DCs per domain per site for availability.

## Architecture and flow

```mermaid
flowchart TD
    F[Forest corp.contoso.com] --> D1[Root Domain corp.contoso.com]
    D1 --> S1[Site HQ-Riyadh]
    D1 --> S2[Site Branch-Jeddah]
    S1 --> DC1[DC01 - PDC Emulator, RID]
    S1 --> DC2[DC02 - Infra, DNS]
    S2 --> DC3[DC03 - GC, DNS]
    S1 -- IP Site Link cost 100 --> S2
    D1 --> OU0[OU Tier0 Admin]
    D1 --> OU1[OU Tier1 Servers]
    D1 --> OU2[OU Tier2 Workstations Users]
```

## Commands

### Command 1

Install the AD DS role and RSAT tools on Windows Server.

```text
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

### Command 2

Promote the first domain controller and create a new forest.

```text
Install-ADDSForest -DomainName corp.contoso.com -DomainNetbiosName CORP -InstallDns
```

### Command 3

List which domain controllers hold the five FSMO roles.

```text
netdom query fsmo
```

### Command 4

Summarize replication health and largest deltas across all DCs.

```text
repadmin /replsummary
```

### Command 5

Run comprehensive diagnostics on every DC in the enterprise.

```text
dcdiag /v /c /e
```

## Automation scripts

### New-AdSiteTopology.ps1

```powershell
#Requires -Modules ActiveDirectory
[CmdletBinding(SupportsShouldProcess)]
param(
    [Parameter(Mandatory)] [string]$SiteName,
    [Parameter(Mandatory)] [string[]]$Subnets,
    [string]$SiteLinkName = "HQ-TO-BRANCH",
    [int]$LinkCost = 100,
    [int]$ReplIntervalMinutes = 15
)
$ErrorActionPreference = "Stop"
$log = Join-Path $env:TEMP ("adsite-" + (Get-Random) + ".log")
function Write-Log([string]$m) { $m | Tee-Object -FilePath $log -Append }

try {
    if (-not (Get-ADReplicationSite -Filter "Name -eq '$SiteName'" -ErrorAction SilentlyContinue)) {
        if ($PSCmdlet.ShouldProcess($SiteName, "Create AD site")) {
            New-ADReplicationSite -Name $SiteName
            Write-Log "Created site $SiteName"
        }
    } else { Write-Log "Site $SiteName already exists - skipping" }

    foreach ($net in $Subnets) {
        if (-not (Get-ADReplicationSubnet -Filter "Name -eq '$net'" -ErrorAction SilentlyContinue)) {
            New-ADReplicationSubnet -Name $net -Site $SiteName
            Write-Log "Mapped subnet $net to $SiteName"
        }
    }

    $link = Get-ADReplicationSiteLink -Filter "Name -eq '$SiteLinkName'" -ErrorAction SilentlyContinue
    if ($link) {
        Set-ADReplicationSiteLink -Identity $SiteLinkName -Cost $LinkCost -ReplicationFrequencyInMinutes $ReplIntervalMinutes
        Set-ADReplicationSiteLink -Identity $SiteLinkName -SitesIncluded @{Add=$SiteName}
        Write-Log "Updated site link $SiteLinkName cost=$LinkCost interval=$ReplIntervalMinutes"
    }
    Write-Log "Completed. Log: $log"
}
catch {
    Write-Log ("FAILED: " + $_.Exception.Message)
    throw
}
```

## Lab

**Objective:** Build a two-site AD DS forest with correct site, subnet, and FSMO configuration in a lab hypervisor.

### Steps

1. Deploy two Windows Server 2022 VMs (DC01, DC02) on separate virtual networks 10.10.0.0/24 and 10.20.0.0/24.
2. Promote DC01 with Install-ADDSForest for corp.lab.local equivalent namespace corp.contoso.com.
3. Promote DC02 as an additional DC with Install-ADDSDomainController -InstallDns.
4. Create sites HQ and Branch, map each subnet, and move DC02 to Branch.
5. Create a site link HQ-Branch with cost 100 and 15-minute replication.
6. Create Tier0/Tier1/Tier2 OUs and block inheritance where appropriate.

### Validation

repadmin /replsummary shows 0 fails and deltas under 15 minutes.,dcdiag /e passes all tests on both DCs.,nltest /dsgetsite on a client in 10.20.0.0/24 returns Branch.

## Operational automation

## Automating AD topology

- Use the **ActiveDirectory** PowerShell module in a pipeline (Azure DevOps or GitHub Actions self-hosted runner inside the domain) to declare sites, subnets, and OUs idempotently.
- Store the desired topology as JSON/YAML in Git; a scheduled script compares Get-ADReplicationSite output to the file and remediates drift.
- Promote DCs unattended with Install-ADDSDomainController plus a DSC or Packer-built golden image.
- Alert on replication failure by scheduling repadmin /replsummary and shipping results to your monitoring platform.

## Troubleshooting

### Scenario 1: Clients in a branch authenticate against hub DCs over the WAN.

**Likely cause:** Branch subnet is not mapped to any AD site, so DC locator falls back to any DC.

**Resolution:** Create the subnet object and associate it with the branch site; verify with nltest /dsgetsite.

### Scenario 2: repadmin shows lingering objects or replication failures older than tombstone lifetime.

**Likely cause:** A DC was offline longer than the tombstone lifetime (default 180 days).

**Resolution:** Forcefully demote the stale DC, clean metadata with ntdsutil, and repromote from a healthy state; never restore it directly.

### Scenario 3: Time skew errors and Kerberos failures across the domain.

**Likely cause:** PDC emulator is not syncing with a reliable external NTP source.

**Resolution:** Configure w32tm /config /manualpeerlist on the PDC emulator, restart w32time, and let domain members sync from the hierarchy.

### Scenario 4: Group Policy applies inconsistently in one site.

**Likely cause:** SYSVOL DFSR replication backlog or a journal wrap on one DC.

**Resolution:** Check DFSR event log 4012/2213, resume replication per Microsoft guidance, and verify with dfsrdiag backlog.

## Interview questions

### 1. Why is the forest, not the domain, the AD security boundary?

All domains in a forest share the schema and Configuration partition, and Enterprise Admins plus the schema master can affect every domain. A rogue domain admin in any domain can escalate via SID history, linked attributes, or by attacking the shared partitions, so isolation guarantees only hold at the forest level. Compliance or hostile-tenant isolation therefore requires separate forests with selective trusts.

### 2. How do AD sites influence authentication and replication?

Sites map IP subnets to physical locations. DC locator uses the client subnet to prefer DCs in the same site, reducing WAN authentication latency. Between sites, the KCC builds a spanning tree over site links using cost and schedule, so replication is compressed and scheduled instead of the continuous intra-site notification-based replication.

### 3. What is your FSMO seizure strategy after losing the PDC emulator permanently?

First confirm the holder is unrecoverable, because seizing while the original could return causes USN and role conflicts. Then use Move-ADDirectoryServerOperationMasterRole with -Force (or ntdsutil seize) targeting a healthy DC in the hub site, clean the old DC metadata, verify time hierarchy since the PDC emulator is the time root, and validate with netdom query fsmo and dcdiag.

### 4. When would you deploy a separate admin (red) forest?

For Tier 0 isolation in high-assurance environments: privileged accounts live in a hardened forest with a one-way trust so production can never write to it. Microsoft evolved this ESAE pattern toward cloud-based privileged access with Entra PIM and intermediary PAWs, so today I would justify a red forest only for air-gapped or sovereign environments.

## Certification alignment

- AZ-800 - Deploy and manage AD DS in on-premises and cloud environments
- AZ-801 - Secure Windows Server on-premises and hybrid infrastructures
- SC-300 - Implement identities in Entra ID with hybrid considerations

## References

- Microsoft Learn - AD DS design and planning (learn.microsoft.com/windows-server/identity/ad-ds/plan)
- Microsoft Learn - Capacity planning for Active Directory Domain Services
- Microsoft Security - Enterprise access model (Tier 0/1/2)

## Suggested video search

Active Directory forest design best practices deep dive

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
