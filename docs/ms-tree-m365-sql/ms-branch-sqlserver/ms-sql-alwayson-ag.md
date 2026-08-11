---
id: 'ms-sql-alwayson-ag'
title: 'SQL Server Always On Availability Groups'
level: 'Expert'
forest: 'Microsoft Ecosystem'
tree: 'Exchange/M365 & SQL Server'
branch: 'SQL Server Platform'
---

# SQL Server Always On Availability Groups

**Level:** Expert
**Tree:** [Exchange/M365 & SQL Server](../README.md)
**Branch:** [SQL Server Platform](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# SQL Server Always On Availability Groups

Always On Availability Groups (AGs) provide database-level HA/DR by streaming transaction log records from a primary replica to up to eight secondaries. Unlike Failover Cluster Instances (shared storage, instance-level), AGs replicate per database over the network, enabling readable secondaries, offloaded backups, and cross-site DR without shared storage.

Core mechanics: commits on the primary harden to the local log, log blocks ship to secondaries; **synchronous-commit** replicas acknowledge hardening before the primary completes the commit (zero data loss, adds latency - keep sync replicas within low-latency reach); **asynchronous-commit** replicas trail behind (used for DR sites, potential data loss measured by log send queue). Automatic failover requires synchronous replicas plus a healthy Windows Server Failover Cluster (WSFC) quorum; the cluster arbitrates, so quorum design (node majority, file share or cloud witness) is as important as SQL configuration.

Listener design gives applications a stable connection point with read/write routing; read-only routing lists direct ReadIntent connections to readable secondaries for report offload. Watch secondary redo latency - readable secondaries serve snapshot-isolation reads and can lag under redo pressure.

Architect concerns: capacity (secondaries need production-class hardware or failover is a downgrade), log growth when a secondary is down (log cannot truncate past the lowest hardened LSN), automatic seeding vs backup/restore initialization, contained AGs (SQL 2022) replicating agent jobs/logins, and distributed AGs chaining two AGs for migration or multi-region DR. Quorum misdesign is the leading cause of unwanted failovers and split-brain-avoidance outages.

## Architecture and flow

```mermaid
flowchart TD
    subgraph DC1[Primary Site]
      P[(Primary Replica - Sync)] --> S1[(Secondary Replica - Sync, Auto-failover)]
    end
    subgraph DC2[DR Site]
      S2[(Secondary Replica - Async, Readable)]
    end
    P -- Log blocks --> S1
    P -- Log blocks async --> S2
    L[AG Listener] --> P
    L -. ReadIntent routing .-> S2
    W[Cloud Witness] --- WSFC{WSFC Quorum}
    P --- WSFC
    S1 --- WSFC
    S2 --- WSFC
```

## Commands

### Command 1

Check replica roles and synchronization health for all AGs.

```text
SELECT ag.name, rs.role_desc, rs.synchronization_health_desc FROM sys.dm_hadr_availability_replica_states rs JOIN sys.availability_groups ag ON rs.group_id = ag.group_id;
```

### Command 2

Measure log send and redo queues to quantify data-loss exposure and read lag.

```text
SELECT database_name = DB_NAME(database_id), log_send_queue_size, redo_queue_size FROM sys.dm_hadr_database_replica_states;
```

### Command 3

Perform a planned manual failover on a synchronized secondary (run there).

```text
ALTER AVAILABILITY GROUP [AG1] FAILOVER;
```

### Command 4

Forced failover to an async secondary during disaster - accepts data loss.

```text
ALTER AVAILABILITY GROUP [AG1] FORCE_FAILOVER_ALLOW_DATA_LOSS;
```

### Command 5

Show current WSFC quorum configuration including witness type.

```text
Get-ClusterQuorum | Format-List
```

## Automation scripts

### Test-AgHealth.sql

```powershell
# Invoke-AgHealthCheck.ps1 - queries AG DMVs across the listener and alerts on thresholds
#Requires -Modules SqlServer
[CmdletBinding()]
param(
    [Parameter(Mandatory)] [string]$ListenerName,
    [int]$MaxSendQueueKB = 10240,
    [int]$MaxRedoQueueKB = 51200,
    [string]$AlertEmail = "dba-oncall@contoso.com",
    [string]$SmtpServer = "smtp.contoso.com"
)
$ErrorActionPreference = "Stop"
$query = "SELECT ag.name AS AgName, ar.replica_server_name, rs.role_desc, rs.synchronization_health_desc, " +
         "drs.database_id, DB_NAME(drs.database_id) AS DbName, drs.log_send_queue_size, drs.redo_queue_size " +
         "FROM sys.dm_hadr_database_replica_states drs " +
         "JOIN sys.dm_hadr_availability_replica_states rs ON drs.replica_id = rs.replica_id " +
         "JOIN sys.availability_replicas ar ON rs.replica_id = ar.replica_id " +
         "JOIN sys.availability_groups ag ON rs.group_id = ag.group_id;"

$rows = Invoke-Sqlcmd -ServerInstance $ListenerName -Query $query -TrustServerCertificate -ErrorAction Stop
$problems = @()
foreach ($r in $rows) {
    if ($r.synchronization_health_desc -ne "HEALTHY") {
        $problems += ($r.replica_server_name + "/" + $r.DbName + " health=" + $r.synchronization_health_desc)
    }
    if ($r.log_send_queue_size -gt $MaxSendQueueKB) {
        $problems += ($r.replica_server_name + "/" + $r.DbName + " send queue " + $r.log_send_queue_size + " KB")
    }
    if ($r.redo_queue_size -gt $MaxRedoQueueKB) {
        $problems += ($r.replica_server_name + "/" + $r.DbName + " redo queue " + $r.redo_queue_size + " KB")
    }
}
if ($problems.Count -gt 0) {
    $body = ($problems -join [Environment]::NewLine)
    Send-MailMessage -To $AlertEmail -From "sql-monitor@contoso.com" -Subject ("AG ALERT: " + $ListenerName) -Body $body -SmtpServer $SmtpServer
    Write-Error ("AG health check failed: " + $problems.Count + " issue(s).")
}
Write-Output ("AG healthy across " + ($rows | Select-Object -ExpandProperty replica_server_name -Unique).Count + " replicas.")
```

## Lab

**Objective:** Build a three-node AG (two sync + one async) with a cloud witness, then execute planned and forced failovers.

### Steps

1. Deploy three SQL Server 2022 instances on a WSFC with a cloud witness (or file-share witness in an isolated lab).
2. Enable Always On on each instance, create certificates/endpoints or use domain service accounts for endpoint auth.
3. Create an AG with automatic seeding for two test databases; add sync secondary with automatic failover and async DR replica.
4. Create a listener and configure read-only routing to the async replica.
5. Run a write workload; perform a planned failover; then simulate site loss and force failover to the async replica.
6. Re-establish the original primary and resolve the reversed replication.

### Validation

DMVs show HEALTHY synchronization and expected roles after each failover.,ReadIntent connection lands on the readable secondary (verify with @@SERVERNAME).,After forced failover, data loss window matches the observed log send queue.,Old primary rejoins with database resumed and resynchronized, no manual restore needed.

## Operational automation

## Automating AG operations

- Deploy AGs with **dbatools** (Install-DbaAvailabilityGroup and friends) for repeatable builds in DSC/Ansible pipelines.
- Schedule the health-check script every 5 minutes from a monitoring host; feed metrics (send/redo queue) into your observability stack for trending and RPO reporting.
- Automate patching with rolling AG-aware runbooks: patch async DR first, then sync secondary, failover, patch former primary, optional failback.
- Backup offload: schedule log backups on a preferred secondary using AG backup preferences with jobs present on all replicas.

## Troubleshooting

### Scenario 1: Transaction log grows without bound on the primary.

**Likely cause:** A secondary is down or suspended, pinning log truncation at its last hardened LSN.

**Resolution:** Resume data movement or remove the dead replica from the AG; log clears at next log backup after redo catches up.

### Scenario 2: Automatic failover did not occur despite primary crash.

**Likely cause:** Quorum lost (witness misplaced at the failed site) or failover conditions/health-check thresholds not met, or secondary was not synchronized.

**Resolution:** Redesign quorum with a cloud witness independent of both sites; confirm sync state and FAILOVER_MODE = AUTOMATIC; review cluster log and sp_server_diagnostics history.

### Scenario 3: Readable secondary queries return stale data.

**Likely cause:** Redo queue backlog - redo thread cannot keep pace with incoming log.

**Resolution:** Check for blocking on the secondary (schema locks from long reports vs redo), scale IO, use SQL 2019+ parallel redo, or move heavy reports off-peak.

### Scenario 4: AG database stuck in Resolving after failover attempt.

**Likely cause:** WSFC arbitration incomplete or the cluster resource failed; no replica owns primary role.

**Resolution:** Stabilize cluster quorum first, then bring the AG resource online on the intended node; forced failover only if the previous primary is unrecoverable.

### Scenario 5: Logins work on primary but fail after failover.

**Likely cause:** SQL logins/agent jobs are instance-level and were not synced to secondaries.

**Resolution:** Sync logins with dbatools Copy-DbaLogin (matching SIDs) and jobs to all replicas, or use SQL 2022 contained AGs.

## Interview questions

### 1. Explain synchronous vs asynchronous commit and their RPO/RTO implications.

Sync commit: primary waits for the secondary to harden log before acknowledging commits - RPO zero between those replicas and enables automatic failover (RTO seconds to a minute), at the cost of commit latency bounded by round-trip and secondary log IO; practical only within low-latency distance. Async: primary never waits - no latency impact, but RPO equals the log send queue at failure time and failover is manual/forced. Typical pattern: sync pair in-region for HA, async to DR region, with monitoring translating send-queue KB into an actual RPO-seconds metric.

### 2. How does WSFC quorum affect AG availability, and how do you design it for two sites?

The AG lives inside a cluster resource; without quorum the cluster service stops and all AG databases go offline even if SQL is healthy. Two-site designs must place the tiebreaker outside both sites: a cloud witness in Azure is ideal. Node weights matter - the DR site should not be able to seize quorum alone; use dynamic quorum plus, if needed, LowerQuorumPriorityNodeID semantics. The classic failure: file-share witness in the primary site means primary-site loss also kills quorum, preventing DR failover without Force-ClusterQuorum.

### 3. What breaks after AG failover that replication of the database itself does not solve?

Instance-level objects: SQL logins (SID mismatches orphan users), SQL Agent jobs and operators, linked servers, credentials, server-level triggers, TDE certificates (must be restored to every replica before joining an encrypted database), and instance configuration (Resource Governor, trace flags). Mature builds sync these via dbatools jobs or use SQL 2022 contained AGs which replicate contained logins and agent jobs inside the AG boundary.

### 4. When would you choose an FCI, an AG, or both?

FCI protects the whole instance with shared storage - transparent for instance-level dependencies, but storage is a shared fault domain and there is no readable secondary. AG gives per-database replication, readable secondaries, and storage independence, but needs application awareness of listeners and instance-object sync. Combined pattern: FCI as the primary replica for local HA of the full instance, plus an async AG to DR - noting FCI+AG disables automatic AG failover. Cloud analog: AGs across availability zones replace most FCI use cases.

## Certification alignment

- DP-300 - Implement HA/DR for SQL Server (Always On AGs)
- AZ-801 - Implement Windows Server failover clustering supporting SQL workloads
- AZ-305 - Design data platform high availability architectures

## References

- Microsoft Learn - Always On availability groups overview
- Microsoft Learn - WSFC quorum configuration for SQL Server
- dbatools.io documentation - availability group commands

## Suggested video search

SQL Server Always On availability group architecture quorum deep dive

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
