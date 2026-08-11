---
id: 'ms-hci-architecture'
title: 'Azure Stack HCI and Hyper-V Failover Cluster Architecture'
level: 'Enterprise'
forest: 'Microsoft Ecosystem'
tree: 'Intune/SCCM & Azure Stack HCI'
branch: 'Azure Stack HCI / Azure Local'
---

# Azure Stack HCI and Hyper-V Failover Cluster Architecture

**Level:** Enterprise
**Tree:** [Intune/SCCM & Azure Stack HCI](../README.md)
**Branch:** [Azure Stack HCI / Azure Local](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Azure Stack HCI Cluster Architecture

Azure Stack HCI (rebranded Azure Local) is Microsoft's hyperconverged platform: validated hardware runs a purpose-built OS combining Hyper-V compute and Storage Spaces Direct (S2D) software-defined storage, cloud-connected to Azure for billing, monitoring, and Arc-based management. It targets datacenter modernization, branch/edge, VDI, and sovereign scenarios needing Azure operational models on-premises.

**Storage Spaces Direct** pools local NVMe/SSD/HDD across 2-16 nodes into fault-tolerant virtual disks: two-way/three-way mirror (performance, three-way tolerates two failures), dual parity (capacity efficiency for cold data), and mirror-accelerated parity. The Cluster Shared Volumes present storage to all nodes; the software storage bus replaces SAN fabric with RDMA-capable Ethernet (RoCE/iWARP) - network design is storage design: dedicated or converged 25GbE+ with correctly configured DCB/PFC for RoCE is the number one field-failure area.

Cluster design: witness (cloud witness recommended) for quorum, fault domains (node/chassis/rack) drive data placement, stretched clusters replicate synchronously across sites via Storage Replica for metro DR. **Network ATC** declaratively deploys intent-based networking (management/compute/storage intents), removing hand-built vSwitch/QoS drift.

The Azure integration is mandatory: nodes register with Azure Arc, billing is per-core subscription, and management flows through Azure portal/Windows Admin Center. Arc VM management enables Azure-style VM CRUD on-premises; AKS on HCI runs containers; Azure Virtual Desktop on HCI hosts session workloads locally. Lifecycle: Solution Builder Extension updates flow hardware+OS+agents as one validated train - treat updates as cluster-aware rolling operations with Storage repair-completion gating.

## Architecture and flow

```mermaid
flowchart TD
    subgraph Cluster[Azure Local Cluster 4 nodes]
      N1[Node1 Hyper-V + S2D] --- N2[Node2]
      N2 --- N3[Node3]
      N3 --- N4[Node4]
    end
    N1 -. RDMA 25GbE storage intent .- N2
    CSV[Cluster Shared Volumes - 3-way mirror] --- Cluster
    CW[Cloud Witness] --- Cluster
    Cluster -->|Arc agents| AZ[Azure Control Plane]
    AZ --> MON[Azure Monitor Insights]
    AZ --> UPD[Azure Update Manager]
    AZ --> ARCVM[Arc VM Management]
    Cluster --> AKS[AKS on HCI]
    Cluster --> AVD[Azure Virtual Desktop workloads]
```

## Commands

### Command 1

Show Storage Spaces Direct enablement state and cache configuration.

```text
Get-ClusterS2D
```

### Command 2

Inventory pool disks with health and usage roles.

```text
Get-StoragePool -FriendlyName S2D* | Get-PhysicalDisk | Sort-Object Usage | Format-Table FriendlyName, MediaType, HealthStatus, Usage
```

### Command 3

Check resiliency type and health of each S2D virtual disk.

```text
Get-VirtualDisk | Format-Table FriendlyName, ResiliencySettingName, HealthStatus, OperationalStatus
```

### Command 4

Watch repair/rebalance jobs - must complete before taking another node down.

```text
Get-StorageJob
```

### Command 5

Verify RDMA is enabled on storage NICs.

```text
Get-NetAdapterRdma | Format-Table Name, Enabled
```

### Command 6

Review Network ATC intents deployed on the cluster.

```text
Get-NetIntent | Format-Table IntentName, IsComputeIntentSet, IsStorageIntentSet, IsManagementIntentSet
```

## Automation scripts

### Invoke-HciPreflightCheck.ps1

```powershell
[CmdletBinding()]
param(
    [Parameter(Mandatory)] [string]$ClusterName,
    [string]$OutJson = "C:\Reports\hci-preflight.json"
)
$ErrorActionPreference = "Stop"
$checks = New-Object System.Collections.Generic.List[object]
function Add-Check([string]$n, [bool]$ok, [string]$d) {
    $checks.Add([ordered]@{ Check = $n; Pass = $ok; Detail = $d })
}

$nodes = Get-ClusterNode -Cluster $ClusterName
Add-Check "AllNodesUp" (-not ($nodes | Where-Object State -ne "Up")) (($nodes | ForEach-Object { $_.Name + "=" + $_.State }) -join "; ")

$q = Get-ClusterQuorum -Cluster $ClusterName
Add-Check "WitnessConfigured" ($null -ne $q.QuorumResource -or $q.QuorumType -match "Cloud") ("QuorumType=" + $q.QuorumType)

$vd = Invoke-Command -ComputerName $nodes[0].Name -ScriptBlock { Get-VirtualDisk }
$unhealthy = @($vd | Where-Object HealthStatus -ne "Healthy")
Add-Check "VirtualDisksHealthy" ($unhealthy.Count -eq 0) (($vd | ForEach-Object { $_.FriendlyName + "=" + $_.HealthStatus }) -join "; ")

$jobs = Invoke-Command -ComputerName $nodes[0].Name -ScriptBlock { Get-StorageJob | Where-Object JobState -ne "Completed" }
Add-Check "NoActiveStorageJobs" (@($jobs).Count -eq 0) ("ActiveJobs=" + @($jobs).Count)

$rdma = Invoke-Command -ComputerName $nodes[0].Name -ScriptBlock { Get-NetAdapterRdma | Where-Object Enabled }
Add-Check "RdmaEnabled" (@($rdma).Count -ge 2) ("RdmaAdapters=" + (@($rdma) | ForEach-Object Name) -join ",")

$pool = Invoke-Command -ComputerName $nodes[0].Name -ScriptBlock { Get-StoragePool -IsPrimordial 0 }
$cap = [math]::Round((1 - ($pool.AllocatedSize / $pool.Size)) * 100, 1)
Add-Check "PoolFreeAbove20Pct" ($cap -ge 20) ("FreePercent=" + $cap)

New-Item -ItemType Directory -Path (Split-Path $OutJson) -Force | Out-Null
[pscustomobject]@{ Cluster = $ClusterName; Timestamp = (Get-Date).ToString("o"); Checks = $checks } |
    ConvertTo-Json -Depth 4 | Set-Content -Path $OutJson -Encoding UTF8
$failed = @($checks | Where-Object { -not $_.Pass })
if ($failed.Count -gt 0) {
    Write-Error ("HCI preflight FAILED: " + (($failed | ForEach-Object Check) -join ", ") + ". See " + $OutJson)
}
Write-Output ("HCI preflight passed. Report: " + $OutJson)
```

## Lab

**Objective:** Deploy a two-node nested Azure Local cluster with S2D, cloud witness, and Arc registration, then survive a node failure.

### Steps

1. Create two nested-virtualization-capable VMs with four data disks each and two virtual NICs.
2. Install the Azure Stack HCI OS, join nodes to the lab domain or use the newer deployment tool workflow.
3. Validate cluster (Test-Cluster), create the cluster, configure a cloud witness with a storage account.
4. Enable S2D, create a two-way mirror volume, deploy a test VM onto the CSV.
5. Register the cluster with Azure Arc and view it in the portal.
6. Hard-stop one node; observe VM failover and storage resync; run the preflight script after recovery.

### Validation

Test-Cluster report passes storage and network validation.,Volume shows Healthy with two-way mirror resiliency; VM runs on the CSV.,Cluster and nodes visible in Azure portal as Arc resources.,After node failure, VM restarts on the surviving node and Get-StorageJob shows repair completing to Healthy.

## Operational automation

## Automating HCI operations

- Deploy clusters declaratively: Network ATC intents plus documented deployment JSON make node rebuilds reproducible; keep intent definitions in Git.
- Monitor via **Azure Monitor Insights for Azure Local** (event and health data to Log Analytics) with alert rules for pool capacity, volume health, and node down.
- Patch with **Azure Update Manager** cluster-aware updating trains; gate each node move on Get-StorageJob completion (automate the check between CAU stages).
- Use the preflight script before and after every maintenance window; wire it into the change ticket as evidence.
- Arc VM management + Bicep/ARM lets app teams request on-prem VMs through the same IaC pipelines as Azure VMs.

## Troubleshooting

### Scenario 1: Abysmal storage performance; storage intent NICs show drops.

**Likely cause:** RoCE without proper DCB/PFC lossless configuration on NICs and switches - RDMA falling back or pausing.

**Resolution:** Verify Network ATC storage intent applied, switch PFC priority (typically 3) matches host QoS, test with Test-RDMA; iWARP avoids switch dependency if hardware permits.

### Scenario 2: Volume detached after two disks failed in different nodes.

**Likely cause:** Two-way mirror only tolerates one failure domain; second failure took the volume down.

**Resolution:** Restore from backup after replacing disks; redesign to three-way mirror (needs 3+ nodes) for two-failure tolerance.

### Scenario 3: Cluster went down when a node rebooted during maintenance.

**Likely cause:** Witness unreachable and only two nodes - quorum lost with one node down plus witness offline.

**Resolution:** Repair the cloud witness (storage account key/network), always verify witness health before maintenance; consider node weight review.

### Scenario 4: Second node drained while storage jobs from first were still running.

**Likely cause:** CAU or admin proceeded without repair-completion gating; volumes lost redundancy and detached.

**Resolution:** Always wait for Get-StorageJob to complete and virtual disks Healthy before the next node; automate this gate in patching runbooks.

### Scenario 5: Cluster shows disconnected in Azure and billing warnings appear.

**Likely cause:** Arc agent connectivity broken (proxy/firewall/expired) - HCI requires periodic Azure sync for compliance.

**Resolution:** Test connectivity to required endpoints, fix proxy config with Azcmagent, re-register if needed; sustained disconnect degrades functionality.

## Interview questions

### 1. Explain S2D resiliency choices and when each is right.

Two-way mirror: 50 percent efficiency, tolerates one failure, minimum footprint - only for two-node or non-critical. Three-way mirror: 33 percent efficiency, tolerates two simultaneous failures, best write performance - default for production VMs on 3+ nodes. Dual parity: about 50-80 percent efficiency at scale, tolerates two failures, heavy write amplification - archives and backup targets. Mirror-accelerated parity blends a mirror tier for hot writes with parity capacity - general file/VDI compromise. Decision axes: node count, write-latency needs, capacity economics, and rebuild exposure windows.

### 2. Why is networking the top failure area in HCI deployments?

S2D replaces SAN fabric with Ethernet: every write replicates over the storage network, so latency and loss directly become storage stalls. RoCE demands lossless Ethernet - PFC/ETS configured identically on every NIC and switch port; one mismatched port causes pause storms or silent RDMA fallback with catastrophic performance. Converged designs must protect storage QoS from VM traffic bursts. Network ATC exists precisely because hand-built configurations drifted. Architect rule: validate with Test-RDMA and synthetic load before any workload lands.

### 3. Design DR for Azure Local - what are the options?

In order of RPO: stretched cluster (synchronous Storage Replica across metro sites, automatic failover, RPO zero but strict latency ~5ms and doubled hardware), asynchronous Storage Replica to a second cluster (minutes RPO, manual orchestration), Azure Site Recovery replicating VMs into Azure (cost-efficient DR target without a second site, longer RTO, egress/failback planning), and workload-level replication (SQL AGs, application replication) which is often the cleanest for tier-1 apps. Most enterprises blend: ASR for the broad estate, app-level for crown jewels, stretched only where regulator-driven RPO-zero exists.

### 4. How do updates work on Azure Local and what gates a safe rolling update?

Updates arrive as validated trains combining OS, agents, and (with integrated systems) firmware/drivers via Solution Builder Extension, orchestrated cluster-aware: drain node, suspend, patch, resume, next. The critical gate between nodes is storage health: all Get-StorageJob repairs complete and virtual disks Healthy, otherwise you remove redundancy from degraded volumes and risk detachment. Azure Update Manager drives this from the cloud with maintenance windows; my runbooks add explicit pre/post health checks and stop the train on any gate failure.

## Certification alignment

- AZ-800 - Implement and manage Azure Stack HCI / Azure Local
- AZ-801 - Troubleshoot failover clustering and storage
- AZ-305 - Design hybrid infrastructure solutions

## References

- Microsoft Learn - Azure Local documentation (azure stack hci)
- Microsoft Learn - Storage Spaces Direct overview and resiliency
- Microsoft Learn - Network ATC deployment

## Suggested video search

Azure Stack HCI Azure Local architecture storage spaces direct networking

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
