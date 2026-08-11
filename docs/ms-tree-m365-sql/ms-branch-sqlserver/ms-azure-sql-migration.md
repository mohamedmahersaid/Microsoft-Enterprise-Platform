---
id: 'ms-azure-sql-migration'
title: 'Migration to Azure SQL Database and SQL Managed Instance Assessment'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Exchange/M365 & SQL Server'
branch: 'SQL Server Platform'
---

# Migration to Azure SQL Database and SQL Managed Instance Assessment

**Level:** Advanced
**Tree:** [Exchange/M365 & SQL Server](../README.md)
**Branch:** [SQL Server Platform](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Migrating to Azure SQL Database and Managed Instance

The migration decision is not primarily about size or performance. It is about **what the application depends on that the target does not have**, and assessment is what turns that from a discovery into a plan.

## Three targets with genuinely different compatibility

**SQL Server on a virtual machine** — full compatibility, and you still patch the OS and the engine. The lift-and-shift answer, and the one that delivers the least.

**Azure SQL Managed Instance** — near-full engine compatibility: SQL Agent, cross-database queries, CLR, Service Broker, linked servers. Designed precisely so an existing estate can move without rewriting.

**Azure SQL Database** — a single database as a PaaS service. **No SQL Agent, no cross-database queries, no server-level objects.** Most modern and least compatible, and the gap is where migrations fail.

The decision rule that works: **Managed Instance unless the application is already written for a single self-contained database.**

## Assessment is the whole project

The Data Migration Assistant reports **breaking changes** and **behaviour changes** against a chosen target. Running it early converts a set of unknowns into a work list, and the specific things it finds are consistent:

**Cross-database queries and three-part names**, which do not exist in Azure SQL Database.

**SQL Agent jobs**, which have no equivalent there — the work has to move to Elastic Jobs, Azure Automation or a scheduler.

**Linked servers**, which Managed Instance supports and Azure SQL Database does not.

**Deprecated syntax and features** removed in newer engine versions, which is the class of finding that appears on any version upgrade rather than being cloud-specific.

**Server-level logins and permissions**, which need converting to contained users.

## The migration itself is comparatively easy

**Azure Database Migration Service** does online migration with log replay, so cutover is a short switch rather than a long outage — provided the source is configured for it.

What actually determines the outage window is **the application connection string change and the DNS or configuration update**, not the data movement. Teams size the window on the data and are surprised by the coordination.

## What changes after you arrive

**Backups are managed and retention is a setting**, which is better — and restore is to a new database, not in place, which changes runbooks.

**High availability is built in**, and the failover behaviour is the platform's rather than yours, so an application must handle transient faults and reconnect. **Retry logic that did not matter on-premises becomes mandatory**, and its absence presents as intermittent errors nobody can reproduce.

**Resource governance is real.** Hitting a DTU or vCore limit throttles rather than degrading gracefully, so sizing needs headroom and monitoring needs to watch the limit rather than the utilisation.

**Maintenance happens on the platform's schedule** unless a maintenance window is configured, which is worth doing before it surprises you.

## Architecture and flow

```mermaid
flowchart TD
    D["The decision is not size or performance"] --> D1["It is what the application DEPENDS ON that the target lacks"]
    D1 --> D2["Assessment turns discovery into a plan"]
    T{"Three targets, genuinely different compatibility"} --> T1["SQL SERVER ON A VM - full compatibility"]
    T1 --> T1a["You still patch the OS and the engine"]
    T1a --> T1b["Lift and shift, and delivers the least"]
    T --> T2["MANAGED INSTANCE - near-full engine compatibility"]
    T2 --> T2a["SQL Agent · cross-database queries · CLR · Service Broker · linked servers"]
    T2a --> T2b["Designed so an existing estate moves without rewriting"]
    T --> T3["AZURE SQL DATABASE - a single database as PaaS"]
    T3 --> T3a["NO SQL Agent · NO cross-database queries · NO server-level objects"]
    T3a --> T3b["Most modern, least compatible"]
    T3b --> T3c["The gap is where migrations fail"]
    T --> T4["RULE: Managed Instance unless already written as one self-contained DB"]
    A["ASSESSMENT IS THE PROJECT"] --> A1["Data Migration Assistant reports breaking and behaviour changes"]
    A1 --> A2["Run early - converts unknowns into a work list"]
    A --> A3["What it finds is consistent"]
    A3 --> A4["Cross-database queries and three-part names"]
    A3 --> A5["SQL Agent jobs - no equivalent in Azure SQL Database"]
    A5 --> A5a["Move to Elastic Jobs, Automation or a scheduler"]
    A3 --> A6["Linked servers - MI supports, SQL DB does not"]
    A3 --> A7["Deprecated syntax removed in newer engines"]
    A7 --> A7a["Appears on any version upgrade, not cloud-specific"]
    A3 --> A8["Server-level logins needing conversion to contained users"]
    M["The migration itself is comparatively easy"] --> M1["DMS does online migration with log replay"]
    M1 --> M2["Cutover is a short switch, not a long outage"]
    M --> M3["What determines the window is the CONNECTION STRING change"]
    M3 --> M4["And the DNS or configuration update"]
    M4 --> M5["Teams size on the data and are surprised by the coordination"]
    W["What changes after you arrive"] --> W1["Backups managed, retention is a setting"]
    W1 --> W2["Restore is to a NEW database, not in place"]
    W2 --> W3["Which changes runbooks"]
    W --> W4["HA is built in; failover is the PLATFORM's"]
    W4 --> W5["Applications must handle transient faults and reconnect"]
    W5 --> W6["RETRY LOGIC BECOMES MANDATORY"]
    W6 --> W7["Its absence presents as intermittent errors nobody can reproduce"]
    W --> W8["Resource governance is REAL"]
    W8 --> W9["Hitting a DTU or vCore limit THROTTLES"]
    W9 --> W10["Rather than degrading gracefully"]
    W10 --> W11["Size with headroom; monitor the LIMIT, not utilisation"]
    W --> W12["Maintenance on the platform schedule unless a window is set"]
```

## Commands

### Command 1

Establish the source compatibility level and collation, both of which constrain the target

```text
Invoke-Sqlcmd -Query "SELECT DB_NAME() AS db, compatibility_level, collation_name FROM sys.databases WHERE database_id = DB_ID()"
```

### Command 2

Enumerate SQL Agent jobs, which have no equivalent in Azure SQL Database and must move elsewhere

```text
Invoke-Sqlcmd -Query "SELECT name, enabled, date_created FROM msdb.dbo.sysjobs" -ServerInstance SRC
```

### Command 3

List linked servers, supported by Managed Instance and unsupported by Azure SQL Database

```text
Invoke-Sqlcmd -Query "SELECT name, product, provider, data_source FROM sys.servers WHERE server_id <> 0"
```

### Command 4

Find three-part names and cross-database references, which do not resolve in a single-database target

```text
Invoke-Sqlcmd -Query "SELECT DISTINCT OBJECT_NAME(object_id) AS obj FROM sys.sql_modules WHERE definition LIKE '%..%.%' OR definition LIKE '%OPENQUERY%'"
```

### Command 5

List server-level logins that need converting to contained database users

```text
Invoke-Sqlcmd -Query "SELECT p.name, p.type_desc FROM sys.server_principals p WHERE p.type IN ('S','U','G') AND p.name NOT LIKE '##%'"
```

### Command 6

Read the service tier and capacity, which is what throttles rather than degrading when reached

```text
az sql db show --name mydb --server mysrv --resource-group rg --query "{sku:sku.name,capacity:sku.capacity,maxSize:maxSizeBytes}"
```

### Command 7

Watch consumption against the limit, since resource governance throttles at the ceiling rather than slowing gradually

```text
az monitor metrics list --resource DBID --metric dtu_consumption_percent,cpu_percent --interval PT5M --output table
```

## Automation scripts

### assess-sql-migration-target.py

```python
#!/usr/bin/env python3
"""Recommends an Azure SQL migration target from what the application actually DEPENDS ON,
rather than from database size or transaction rate.

The three targets differ in compatibility rather than in capability:

  SQL Server on a VM      full compatibility, and you still patch the OS and engine. The
                          lift-and-shift answer, and the one that delivers the least.
  Managed Instance        near-full engine compatibility - SQL Agent, cross-database
                          queries, CLR, Service Broker, linked servers. Designed so an
                          existing estate can move without rewriting.
  Azure SQL Database      a single database as PaaS. NO SQL Agent, NO cross-database
                          queries, NO server-level objects. Most modern, least compatible,
                          and that gap is where migrations fail.

The rule that works: Managed Instance unless the application is already written for a
single self-contained database.

Input CSV:
    database,agent_jobs,linked_servers,cross_db_refs,clr,service_broker,server_logins,size_gb
    payments,14,2,31,no,yes,22,840
    catalogue,0,0,0,no,no,3,12

Usage:
    python3 assess-sql-migration-target.py databases.csv
"""
import csv
import sys


def truthy(v):
    return (v or "").strip().lower() in ("yes", "y", "true", "1")


def num(v):
    try:
        return int(v or 0)
    except ValueError:
        return 0


def main(argv):
    if len(argv) != 2:
        print(__doc__)
        return 2
    try:
        with open(argv[1], newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no databases listed", file=sys.stderr)
        return 1

    needs_work = 0

    for r in rows:
        db = (r.get("database") or "?").strip()
        jobs = num(r.get("agent_jobs"))
        linked = num(r.get("linked_servers"))
        crossdb = num(r.get("cross_db_refs"))
        clr = truthy(r.get("clr"))
        broker = truthy(r.get("service_broker"))
        logins = num(r.get("server_logins"))

        blockers_sqldb = []
        if jobs:
            blockers_sqldb.append("%d SQL Agent job(s) - no equivalent; move to Elastic Jobs, "
                                  "Azure Automation or an external scheduler" % jobs)
        if linked:
            blockers_sqldb.append("%d linked server(s) - supported by Managed Instance, not by "
                                  "Azure SQL Database" % linked)
        if crossdb:
            blockers_sqldb.append("%d cross-database reference(s) or three-part name(s) - these "
                                  "do not resolve in a single-database target" % crossdb)
        if broker:
            blockers_sqldb.append("Service Broker in use")
        if clr:
            blockers_sqldb.append("CLR assemblies in use")

        if not blockers_sqldb:
            target = "Azure SQL Database"
            why = ("already written as a single self-contained database - nothing depends on "
                   "server-level objects")
        else:
            target = "Azure SQL Managed Instance"
            why = ("depends on server-level features; MI exists precisely so this moves "
                   "without rewriting")

        print("%-18s -> %s" % (db[:18], target))
        print("    %s" % why)
        for b in blockers_sqldb:
            print("      blocks Azure SQL Database: %s" % b)
        if logins:
            print("      %d server-level login(s) to convert to contained users" % logins)
            needs_work += 1
        print()

    print("AFTER ARRIVAL - what changes regardless of target")
    print("  RETRY LOGIC BECOMES MANDATORY. High availability is built in and failover is the")
    print("  platform's rather than yours, so the application must handle transient faults and")
    print("  reconnect. Its absence presents as intermittent errors nobody can reproduce,")
    print("  which is among the hardest post-migration problems to attribute.")
    print("  RESOURCE GOVERNANCE IS REAL. Hitting a DTU or vCore limit throttles rather than")
    print("  degrading gracefully, so size with headroom and monitor against the LIMIT rather")
    print("  than watching utilisation trend upward.")
    print("  RESTORE IS TO A NEW DATABASE, not in place - which changes runbooks that assume")
    print("  restoring over the top.")
    print("  MAINTENANCE happens on the platform schedule unless a window is configured, and")
    print("  configuring it before it surprises you costs nothing.")
    print()
    print("On the migration itself: Database Migration Service does online migration with log")
    print("replay, so cutover is a short switch rather than a long outage. What actually")
    print("determines the window is the application connection string change and the DNS or")
    print("configuration update - teams size the window on the data volume and are then")
    print("surprised by the coordination.")
    return 1 if needs_work else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

## Lab

**Objective:** Assess a real database against both PaaS targets and demonstrate that compatibility rather than size drives the decision.

### Steps

1. Enumerate SQL Agent jobs, linked servers and cross-database references on a source database.
2. Run an assessment against Azure SQL Database and record the breaking changes.
3. Run the same assessment against Managed Instance and compare the findings.
4. Decide the target from the dependency list rather than from database size.
5. Identify where each SQL Agent job would run after migration to a single-database target.
6. Convert one server-level login to a contained database user.
7. Perform an online migration and measure the actual data movement time.
8. Measure the time taken by the connection string and configuration change separately.
9. Remove retry logic from a test client and force a platform failover.
10. Observe how the failure presents and restore the retry logic.

### Validation

The two assessments produce materially different breaking-change lists.,The target is chosen from dependencies rather than from size or performance.,The coordination time is shown to dominate the data movement time.,A failover without retry logic produces errors that look intermittent and unattributable.

## Operational automation

## Automating migration assessment

**Run the assessment early and repeatedly rather than once.** It converts unknowns into a work list, and the source changes during the project so a single assessment goes stale.

**Inventory Agent jobs, linked servers and cross-database references as a standing report.** These are the specific dependencies that decide the target, and they accumulate quietly on the source while the migration is planned.

**Alert against the service tier limit, not against utilisation trend.** Resource governance throttles at the ceiling rather than degrading gradually, so a rising-trend alert fires too late to be useful.

**Assert retry logic in application review before cutover.** Its absence produces intermittent unreproducible errors after every platform failover, and that is among the hardest post-migration problems to attribute correctly.

## Troubleshooting

### Scenario 1: A migration to Azure SQL Database failed on scheduled work

**Likely cause:** SQL Agent does not exist there, and the jobs had no migration destination

**Resolution:** Move the work to Elastic Jobs, Azure Automation or an external scheduler, or choose Managed Instance which retains Agent

### Scenario 2: Stored procedures fail with unresolved object names after migration

**Likely cause:** Cross-database references and three-part names do not resolve in a single-database target

**Resolution:** Assess for them before choosing the target; this is the most common reason Azure SQL Database is the wrong answer

### Scenario 3: Intermittent connection errors nobody can reproduce

**Likely cause:** The platform performs failovers and the application has no retry logic, which did not matter on-premises

**Resolution:** Implement transient fault handling; this is mandatory in PaaS and its absence is hard to attribute because the errors look random

### Scenario 4: Performance collapsed abruptly rather than degrading

**Likely cause:** The service tier limit was reached and the platform throttles rather than degrading gracefully

**Resolution:** Size with headroom and alert against the limit rather than watching a utilisation trend

### Scenario 5: A restore runbook did not work after migration

**Likely cause:** Managed restore creates a new database rather than restoring in place

**Resolution:** Rewrite runbooks for restore-to-new; the backup improvement comes with a different recovery shape

### Scenario 6: The cutover window overran despite fast data movement

**Likely cause:** The window was sized on data volume, while connection string changes and configuration updates dominate

**Resolution:** Plan the coordination separately from the migration; online migration makes data movement the small part

## Interview questions

### 1. How do you choose between Azure SQL Database and Managed Instance?

On compatibility, not on size or performance. Managed Instance gives near-full engine compatibility — SQL Agent, cross-database queries, CLR, Service Broker, linked servers — and it exists precisely so an existing estate can move without being rewritten. Azure SQL Database is a single database as a PaaS service with no SQL Agent, no cross-database queries and no server-level objects, which makes it the most modern and least compatible option, and that gap is where migrations fail. The rule I would apply is Managed Instance unless the application is already written for a single self-contained database — which some genuinely are, and those should go to SQL Database. Choosing SQL Database because it sounds more modern and then discovering fourteen Agent jobs is the failure mode.

### 2. What does the assessment actually find?

The same things repeatedly, which is why running it early is worth so much — it converts a set of unknowns into a work list. Cross-database queries and three-part names, which simply do not resolve in a single-database target. SQL Agent jobs, which have no equivalent and need moving to Elastic Jobs, Azure Automation or an external scheduler. Linked servers, which Managed Instance supports and SQL Database does not. Server-level logins that need converting to contained users. And deprecated syntax removed in newer engine versions, which is worth separating out because that class of finding appears on any version upgrade and is not cloud-specific at all. I would run it repeatedly rather than once, because the source keeps changing while the migration is being planned.

### 3. What surprises teams after they arrive?

Retry logic, mostly. High availability is built in and failover is the platform decision rather than yours, so the application has to handle transient faults and reconnect — and retry logic that genuinely did not matter on a stable on-premises instance becomes mandatory. Its absence presents as intermittent errors nobody can reproduce, which is among the hardest post-migration problems to attribute because nothing in the platform reports a fault. After that, resource governance: hitting a DTU or vCore limit throttles rather than degrading gracefully, so performance collapses abruptly instead of sloping off, and the monitoring needs to watch the limit rather than a rising utilisation trend. And restore is to a new database rather than in place, which quietly breaks runbooks written on the assumption you restore over the top.

### 4. What determines the cutover window?

Not the data movement, which is what teams size it on. Database Migration Service does online migration with log replay, so the bulk copy happens while the source is live and the cutover is a short switch. What actually determines the outage is the application side — changing connection strings, updating configuration, DNS propagation, and coordinating whichever teams own those. I have seen windows planned around a large database and then overrun because three applications each needed a config change and a restart, and nobody had sequenced that. So I would plan the coordination as its own workstream with its own timings, and treat the data movement as the part that is already solved.

## Certification alignment

- Azure Database Administrator Associate (DP-300) — migration and deployment
- Azure Solutions Architect Expert (AZ-305) — data platform selection
- Microsoft Certified: Azure Data Fundamentals (DP-900)
- AWS Certified Database Specialty — comparative migration assessment

## References

- Microsoft Learn: Azure SQL deployment option comparison
- Data Migration Assistant assessment documentation
- Azure Database Migration Service online migration guidance
- Microsoft Learn: transient fault handling and retry guidance

## Suggested video search

Azure SQL Database Managed Instance migration Data Migration Assistant breaking changes DMS online migration retry logic transient fault DTU vCore throttling maintenance window

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
