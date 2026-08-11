---
id: 'ms-sql-performance-tuning'
title: 'SQL Server Performance Tuning Methodology'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Exchange/M365 & SQL Server'
branch: 'SQL Server Platform'
---

# SQL Server Performance Tuning Methodology

**Level:** Advanced
**Tree:** [Exchange/M365 & SQL Server](../README.md)
**Branch:** [SQL Server Platform](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# SQL Server Performance Tuning Methodology

Effective tuning is a methodology, not a bag of tricks: measure, identify the dominant bottleneck, fix, re-measure. SQL Server exposes its state through wait statistics - every stalled worker records why. Start with sys.dm_os_wait_stats (or Query Store wait categories) filtered of benign waits: high CXPACKET/CXCONSUMER with low latency may be normal parallelism, PAGEIOLATCH_* points at storage or missing memory, LCK_M_* at blocking, WRITELOG at log latency, SOS_SCHEDULER_YIELD at CPU pressure, RESOURCE_SEMAPHORE at memory grants.

**Query Store** (enable it everywhere; on by default in SQL 2022) records query text, plans, runtime and wait stats over time, enabling plan-regression detection and plan forcing. Automatic plan correction (FORCE_LAST_GOOD_PLAN) reverts regressions autonomously.

The classic offenders an architect hunts:

- **Missing/wrong indexes** - use missing-index DMVs as hints (never blindly), consolidate overlapping indexes, watch for scans caused by non-SARGable predicates (functions on columns, implicit conversions from mismatched datatypes - the silent killer with parameterized ORMs).
- **Parameter sensitivity** - a plan compiled for an outlier parameter devastates typical calls; SQL 2022 Parameter Sensitive Plan optimization stores plan variants; otherwise use OPTIMIZE FOR, RECOMPILE, or Query Store forcing.
- **Memory grants and spills** - inaccurate estimates spill sorts/hashes to tempdb; fix stats, rewrite, or use batch-mode.
- **Maintenance neglect** - stale statistics and unmanaged fragmentation on spinning-era assumptions; modernize with targeted stats updates and sensible index maintenance (Ola Hallengren scripts).

Set measurable goals (p95 latency per critical query), fix the top wait, and iterate. Hardware is the last resort after the workload is honest.

## Architecture and flow

```mermaid
flowchart TD
    A[Baseline: waits + Query Store] --> B{Dominant wait?}
    B -->|PAGEIOLATCH| C[Memory vs Storage: PLE, IO latency]
    B -->|LCK_M| D[Blocking chains: isolation, indexing, RCSI]
    B -->|SOS_SCHEDULER_YIELD| E[CPU: top CPU queries, MAXDOP, plans]
    B -->|WRITELOG| F[Log latency: storage, VLFs, commit patterns]
    B -->|RESOURCE_SEMAPHORE| G[Memory grants: spills, estimates]
    C --> H[Fix + re-measure]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> A
```

## Commands

### Command 1

Top cumulative waits excluding common benign types.

```text
SELECT TOP 10 wait_type, wait_time_ms, waiting_tasks_count FROM sys.dm_os_wait_stats WHERE wait_type NOT IN ('SLEEP_TASK','BROKER_TO_FLUSH','XE_TIMER_EVENT','CHECKPOINT_QUEUE','LAZYWRITER_SLEEP') ORDER BY wait_time_ms DESC;
```

### Command 2

Highest average-CPU queries currently in cache.

```text
SELECT TOP 10 qs.total_worker_time/qs.execution_count AS avg_cpu, qs.execution_count, SUBSTRING(st.text,1,200) AS query_text FROM sys.dm_exec_query_stats qs CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st ORDER BY avg_cpu DESC;
```

### Command 3

Enable Query Store with a bounded store size.

```text
ALTER DATABASE [AppDb] SET QUERY_STORE = ON (OPERATION_MODE = READ_WRITE, MAX_STORAGE_SIZE_MB = 1024);
```

### Command 4

First Responder Kit live diagnosis of what is hurting right now.

```text
EXEC sp_BlitzFirst @Seconds = 30;
```

### Command 5

Missing index suggestions - treat as hints for human review.

```text
SELECT * FROM sys.dm_db_missing_index_details;
```

## Automation scripts

### Get-SqlWaitBaseline.ps1

```powershell
#Requires -Modules SqlServer
[CmdletBinding()]
param(
    [Parameter(Mandatory)] [string]$ServerInstance,
    [int]$SampleSeconds = 60,
    [string]$OutFolder = "C:\Perf\WaitBaselines"
)
$ErrorActionPreference = "Stop"
$benign = "'SLEEP_TASK','BROKER_TO_FLUSH','XE_TIMER_EVENT','CHECKPOINT_QUEUE','LAZYWRITER_SLEEP'," +
          "'DIRTY_PAGE_POLL','HADR_FILESTREAM_IOMGR_IOCOMPLETION','SP_SERVER_DIAGNOSTICS_SLEEP'"
$q = "SELECT wait_type, wait_time_ms, signal_wait_time_ms, waiting_tasks_count " +
     "FROM sys.dm_os_wait_stats WHERE wait_type NOT IN (" + $benign + ");"

$before = Invoke-Sqlcmd -ServerInstance $ServerInstance -Query $q -TrustServerCertificate
Start-Sleep -Seconds $SampleSeconds
$after = Invoke-Sqlcmd -ServerInstance $ServerInstance -Query $q -TrustServerCertificate

$beforeMap = @{}
foreach ($b in $before) { $beforeMap[$b.wait_type] = $b }
$delta = foreach ($a in $after) {
    $b = $beforeMap[$a.wait_type]
    $ms = if ($b) { $a.wait_time_ms - $b.wait_time_ms } else { $a.wait_time_ms }
    if ($ms -gt 0) {
        [pscustomobject]@{
            WaitType = $a.wait_type
            DeltaMs = $ms
            Tasks = if ($b) { $a.waiting_tasks_count - $b.waiting_tasks_count } else { $a.waiting_tasks_count }
            AvgMsPerWait = if ($a.waiting_tasks_count -gt 0) { [math]::Round($ms / [double][math]::Max(1,($a.waiting_tasks_count - ($b.waiting_tasks_count ?? 0))), 2) } else { 0 }
        }
    }
}
New-Item -ItemType Directory -Path $OutFolder -Force | Out-Null
$stamp = Get-Date -Format "yyyyMMdd-HHmm"
$file = Join-Path $OutFolder ($ServerInstance.Replace("\","-") + "-" + $stamp + ".csv")
$delta | Sort-Object DeltaMs -Descending | Export-Csv -Path $file -NoTypeInformation
Write-Output ("Wait delta over " + $SampleSeconds + "s written to " + $file)
$delta | Sort-Object DeltaMs -Descending | Select-Object -First 5 | Format-Table -AutoSize | Out-String | Write-Output
```

## Lab

**Objective:** Diagnose and fix three seeded performance problems (implicit conversion, missing index, blocking) using waits and Query Store.

### Steps

1. Restore a sample database (StackOverflow or WideWorldImporters) and enable Query Store.
2. Seed problems: run a workload with an NVARCHAR parameter against a VARCHAR indexed column; drop a key index; run a long transaction holding update locks.
3. Capture a wait baseline with the script; identify LCK, CPU, and IO signatures.
4. Use Query Store top-resource queries to find the conversion scan; fix parameter typing and confirm the seek.
5. Create the consolidated missing index; verify with before/after logical reads.
6. Resolve blocking by fixing the open transaction and evaluate enabling RCSI.

### Validation

Implicit-conversion query switches from scan (CONVERT_IMPLICIT warning gone) to index seek with logical reads reduced by an order of magnitude.,Wait baseline no longer shows LCK_M_S in top five during workload.,Query Store shows the regressed query's new plan forced or naturally chosen.,p95 duration for the workload driver improves against the recorded baseline.

## Operational automation

## Automating performance management

- Schedule the wait-baseline script hourly; ship CSVs to a central table for trend dashboards (Grafana/Power BI).
- Deploy **Ola Hallengren** maintenance (IndexOptimize with sensible thresholds, statistics updates) via dbatools across the estate.
- Enable Query Store everywhere via policy and turn on automatic plan correction where SQL edition allows; alert on forced-plan count changes.
- Regression gates in CI: run representative queries against a masked restore, compare Query Store metrics to the last release baseline, fail the pipeline on significant regressions.

## Troubleshooting

### Scenario 1: Query fast in SSMS, slow from the application.

**Likely cause:** Different SET options (ARITHABORT) yield different cached plans, or parameter sniffing with the app's parameter values.

**Resolution:** Compare plans from both contexts in Query Store; address parameter sensitivity (PSP in 2022, OPTIMIZE FOR, or plan forcing) rather than chasing SET differences.

### Scenario 2: Sudden regression after index rebuild/stats update.

**Likely cause:** New statistics changed cardinality estimates flipping to a worse plan (regression via plan change).

**Resolution:** Query Store: identify the prior good plan and force it; investigate the estimate issue (ascending key, skew) for a durable fix.

### Scenario 3: High CXPACKET waits reported as the problem.

**Likely cause:** Parallelism is a symptom; either cost threshold too low sending trivial queries parallel, or genuinely large scans.

**Resolution:** Raise cost threshold for parallelism (start 50), tune MAXDOP per NUMA guidance, then fix the underlying scans - do not blanket MAXDOP 1.

### Scenario 4: Intermittent severe slowdowns with RESOURCE_SEMAPHORE waits.

**Likely cause:** Concurrent memory-hungry queries exhausting workspace memory grants.

**Resolution:** Find grant-heavy queries in Query Store, fix estimates/rewrites, consider Resource Governor to cap grant percentage per workload group.

### Scenario 5: tempdb contention (PAGELATCH on 2:1:1/2:1:3).

**Likely cause:** Allocation page contention from many concurrent temp objects.

**Resolution:** SQL 2022 defaults help; ensure multiple equally sized tempdb files, enable memory-optimized tempdb metadata if appropriate.

## Interview questions

### 1. Walk me through your first hour on an unfamiliar slow SQL Server.

Establish scope: is it server-wide or one workload - check sys.dm_exec_requests for current blocking/waits and sp_BlitzFirst-style triage. Pull cumulative waits for the leading signature, correlate with perfmon basics (CPU, PLE, disk latency, log write latency). Check Query Store or plan cache for top resource consumers and recent plan changes. Review error log for stalls, dumps, or IO warnings. By the end of the hour I want the dominant bottleneck class named, two or three candidate queries or configuration causes, and a measurable target to validate any fix.

### 2. Explain parameter sniffing and the modern options for it.

SQL compiles a plan using the first parameter values it sees and caches it; if the data distribution is skewed, that plan can be terrible for other values. Options: SQL 2022 Parameter Sensitive Plan optimization caches multiple plan variants by predicate cardinality bucket automatically; OPTION (RECOMPILE) trades CPU for per-execution plans; OPTIMIZE FOR a representative value or UNKNOWN averages the estimates; Query Store plan forcing pins a good general plan; and rewriting with dynamic SQL branches for genuinely different shapes. The right answer depends on frequency, skew, and edition.

### 3. Why can implicit conversion destroy performance and how do you find it?

When a parameter type differs from the column (classic: NVARCHAR parameter, VARCHAR column), SQL may apply CONVERT_IMPLICIT on the column side, making the predicate non-SARGable - the index cannot seek, forcing a full scan and inflated CPU/IO, plus poor estimates downstream. Find it via plan warnings (yellow triangle), Query Store searching for CONVERT_IMPLICIT in plan XML, or scans on indexed equality predicates. Fix at the source: correct parameter typing in the app/ORM mapping, or align column types.

### 4. How do you use Query Store in a production incident?

Regressed-queries view immediately surfaces queries whose duration/CPU degraded, with plan history side by side; forcing the last good plan is a minutes-long mitigation while root cause proceeds. Wait-stats capture per query narrows resource vs blocking causes retroactively - crucial because DMV waits reset and lose history. After the incident, the captured timeline supports the post-mortem, and automatic plan correction can be enabled to self-heal similar regressions.

## Certification alignment

- DP-300 - Monitor and optimize operational resources and query performance
- AZ-305 - Design for performance in data solutions
- 70-764 legacy knowledge domain - performance monitoring foundations

## References

- Microsoft Learn - Query Store usage scenarios and best practices
- Microsoft Learn - sys.dm_os_wait_stats wait types reference
- Ola Hallengren SQL Server Maintenance Solution documentation

## Suggested video search

SQL Server wait statistics tuning Query Store methodology

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
