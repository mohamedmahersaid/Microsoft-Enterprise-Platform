---
id: 'ms-sql-recovery-models'
title: 'SQL Server Backup Restore Recovery Models and Point-in-Time Restore'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'SQL Recovery Models, Azure Backup and Site Recovery'
branch: 'Recovery Models, Vaults and Replication'
---

# SQL Server Backup Restore Recovery Models and Point-in-Time Restore

**Level:** Advanced
**Tree:** [SQL Recovery Models, Azure Backup and Site Recovery](../README.md)
**Branch:** [Recovery Models, Vaults and Replication](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# SQL Server Recovery Models and Point-in-Time Restore

The recovery model is not a backup setting. It decides **what the transaction log does with committed transactions**, and everything else follows from that.

## The three models and what each forfeits

**SIMPLE** truncates the log at each checkpoint. No log backups are possible, so **the best you can restore to is your last full or differential backup**. Data loss on failure is everything since that backup. It is correct for a database where the source can be reloaded and wrong for anything transactional.

**FULL** retains log records until a log backup is taken. That is what makes point-in-time restore possible — and it means **the log grows until you back it up**. A database switched to FULL with no log backup schedule fills its disk, which is the single most common self-inflicted SQL outage.

**BULK_LOGGED** minimally logs bulk operations for performance. The catch is precise: you can still restore to a point in time **unless the log interval contains a bulk operation**, in which case you can only restore to the end of that log backup. It is a temporary setting for a bulk load, not a steady state.

## The log chain is the thing that actually matters

Point-in-time restore requires an unbroken sequence: a full backup, then every log backup since, applied in order.

**A full backup does not start a new log chain.** That surprises people constantly. What breaks the chain is switching to SIMPLE, or a log backup taken by something else — a third-party agent, another job — that you do not hold.

So the failure mode is: a backup tool running its own log backups, an operator taking an ad-hoc log backup to clear space, and a chain with a hole nobody notices until a restore is attempted.

**COPY_ONLY exists precisely for this.** A copy-only backup does not affect the chain, and it is what you take when you want a copy for a developer without breaking recovery.

## Restoring is a sequence, not a command

Restore the full backup **WITH NORECOVERY**, then each log **WITH NORECOVERY**, then the last one **WITH RECOVERY** or **WITH STOPAT** for a specific moment. Recovering too early ends the sequence and you start again.

**STOPAT is to a time, not to a transaction.** Recovering to the instant before a bad statement requires knowing when it ran, which is why the log is read first with **fn_dblog** or a third-party reader when the goal is undoing a specific change.

## What people get wrong

**Assuming FULL means protected.** FULL without log backups gives the same recovery point as SIMPLE plus an unbounded log file.

**Not testing restores.** A backup that has never been restored is a file. Restore verification with **RESTORE VERIFYONLY** checks readability and not restorability; only a restore does that.

**Forgetting the system databases.** Restoring user databases to a new instance without master and msdb loses logins, jobs and backup history — and the logins become orphaned users.

**Ignoring the TDE certificate.** A backup of an encrypted database is unrestorable without it.

## Architecture and flow

```mermaid
flowchart TD
    R["The recovery model is NOT a backup setting"] --> R1["It decides what the LOG does with committed transactions"]
    S["SIMPLE"] --> S1["Log truncated at each checkpoint"]
    S1 --> S2["NO log backups possible"]
    S2 --> S3["Best restore point = last full or differential"]
    S3 --> S4["Correct where the source can be reloaded"]
    S3 --> S5["Wrong for anything transactional"]
    F["FULL"] --> F1["Log retained until a log backup is taken"]
    F1 --> F2["Point-in-time restore becomes possible"]
    F1 --> F3["AND the log grows until you back it up"]
    F3 --> F4["FULL with no log backup schedule fills the disk"]
    F4 --> F5["The most common self-inflicted SQL outage"]
    B["BULK_LOGGED"] --> B1["Minimally logs bulk operations for speed"]
    B1 --> B2["Point-in-time still works"]
    B2 --> B3["UNLESS the interval contains a bulk operation"]
    B3 --> B4["Then only to the end of that log backup"]
    B --> B5["A temporary setting for a load, not a steady state"]
    C{"THE LOG CHAIN is what matters"} --> C1["Full backup, then EVERY log since, in order"]
    C --> C2["A FULL BACKUP DOES NOT START A NEW CHAIN"]
    C2 --> C3["Surprises people constantly"]
    C --> C4["What breaks it: switching to SIMPLE"]
    C --> C5["Or a log backup taken by something else"]
    C5 --> C6["Third-party agent · another job · an operator clearing space"]
    C6 --> C7["A hole nobody notices until a restore is attempted"]
    C --> C8["COPY_ONLY exists for exactly this"]
    C8 --> C9["A copy for a developer that does not break recovery"]
    T["Restoring is a SEQUENCE"] --> T1["Full WITH NORECOVERY"]
    T1 --> T2["Each log WITH NORECOVERY"]
    T2 --> T3["Last one WITH RECOVERY, or WITH STOPAT"]
    T3 --> T4["Recovering too early ends it - start again"]
    T --> T5["STOPAT is to a TIME, not a transaction"]
    T5 --> T6["Undoing a bad statement needs to know when it ran"]
    W["What people get wrong"] --> W1["Assuming FULL means protected"]
    W1 --> W2["FULL without log backups = SIMPLE plus an unbounded log"]
    W --> W3["Not testing restores"]
    W3 --> W4["VERIFYONLY checks readability, not restorability"]
    W --> W5["Forgetting master and msdb"]
    W5 --> W6["Lose logins, jobs, history - and users become orphaned"]
    W --> W7["Ignoring the TDE certificate"]
```

## Commands

### Command 1

Read the recovery model and what is currently preventing log reuse, which is where an unbounded log is explained

```text
Invoke-Sqlcmd -Query "SELECT name, recovery_model_desc, log_reuse_wait_desc FROM sys.databases WHERE database_id > 4"
```

### Command 2

Compare last full against last log backup, which exposes FULL databases with no log schedule

```text
Invoke-Sqlcmd -Query "SELECT d.name, MAX(CASE WHEN b.type='D' THEN b.backup_finish_date END) AS full_bk, MAX(CASE WHEN b.type='L' THEN b.backup_finish_date END) AS log_bk FROM sys.databases d LEFT JOIN msdb.dbo.backupset b ON b.database_name=d.name GROUP BY d.name"
```

### Command 3

Inspect the LSN sequence to confirm the log chain is unbroken, which is what point-in-time restore depends on

```text
Invoke-Sqlcmd -Query "SELECT database_name, type, backup_start_date, first_lsn, last_lsn, is_copy_only FROM msdb.dbo.backupset WHERE database_name='app' ORDER BY backup_start_date DESC" | Select-Object -First 10
```

### Command 4

Take a copy for a non-production purpose without affecting the log chain

```text
Invoke-Sqlcmd -Query "BACKUP DATABASE app TO DISK='D:\bk\app_copy.bak' WITH COPY_ONLY, INIT"
```

### Command 5

Begin the restore sequence, leaving the database able to accept further log restores

```text
Invoke-Sqlcmd -Query "RESTORE DATABASE app FROM DISK='D:\bk\app_full.bak' WITH NORECOVERY, REPLACE"
```

### Command 6

Recover to a specific moment, which requires knowing when the event happened

```text
Invoke-Sqlcmd -Query "RESTORE LOG app FROM DISK='D:\bk\app_log3.trn' WITH STOPAT='2026-08-05T14:22:00', RECOVERY"
```

### Command 7

Find orphaned users after restoring to a new instance without master

```text
Invoke-Sqlcmd -Query "SELECT dp.name FROM sys.database_principals dp LEFT JOIN sys.server_principals sp ON dp.sid = sp.sid WHERE sp.sid IS NULL AND dp.type IN ('S','U') AND dp.principal_id > 4"
```

## Automation scripts

### audit-sql-recoverability.py

```python
#!/usr/bin/env python3
"""Reports whether each database can actually be restored to the point its recovery model
implies, which is a different question from whether backups are running.

The recovery model decides what the transaction log does with committed transactions, and
everything else follows:

  SIMPLE      truncates at each checkpoint, so no log backups are possible and the best
              restore point is the last full or differential. Correct where the source can
              be reloaded; wrong for anything transactional.
  FULL        retains log records until a log backup is taken. That is what makes
              point-in-time possible - and it means the log grows until you back it up. A
              database in FULL with no log backup schedule fills its disk, which is the most
              common self-inflicted SQL outage, and it has the SAME recovery point as SIMPLE
              while costing an unbounded log file.
  BULK_LOGGED is a temporary setting for a bulk load. Point-in-time still works UNLESS the
              log interval contains a bulk operation, in which case you can only restore to
              the end of that log backup.

And the log chain is what actually matters. A FULL BACKUP DOES NOT START A NEW CHAIN - what
breaks it is switching to SIMPLE, or a log backup taken by something you do not hold.

Input CSV (from the msdb backupset query in the commands above):
    database,recovery_model,last_full,last_log,log_backups_24h,log_size_mb,data_size_mb,copy_only_logs
    payments,FULL,2026-08-05T02:00,2026-08-05T14:00,48,820,40000,0
    staging,FULL,2026-08-04T02:00,,0,96000,12000,0

Usage:
    python3 audit-sql-recoverability.py backups.csv --rpo-minutes 15
"""
import argparse
import csv
import sys
from datetime import datetime


def parse(ts):
    ts = (ts or "").strip()
    if not ts:
        return None
    for fmt in ("%Y-%m-%dT%H:%M", "%Y-%m-%d %H:%M", "%Y-%m-%dT%H:%M:%S"):
        try:
            return datetime.strptime(ts, fmt)
        except ValueError:
            continue
    return None


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("csvfile")
    ap.add_argument("--rpo-minutes", type=int, required=True,
                    help="the recovery point objective these databases are meant to meet")
    args = ap.parse_args()

    try:
        with open(args.csvfile, newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no databases listed", file=sys.stderr)
        return 1

    findings = 0
    print("RECOVERABILITY BY DATABASE  (stated RPO %d minutes)" % args.rpo_minutes)

    for r in rows:
        db = (r.get("database") or "?").strip()
        model = (r.get("recovery_model") or "").strip().upper()
        last_full = parse(r.get("last_full"))
        last_log = parse(r.get("last_log"))
        try:
            logs24 = int(r.get("log_backups_24h") or 0)
            log_mb = float(r.get("log_size_mb") or 0)
            data_mb = float(r.get("data_size_mb") or 0)
            copy_only_logs = int(r.get("copy_only_logs") or 0)
        except ValueError:
            logs24, log_mb, data_mb, copy_only_logs = 0, 0.0, 0.0, 0

        print("\n  %-20s model=%s" % (db[:20], model or "UNKNOWN"))

        if model == "SIMPLE":
            print("      Best possible restore point is the last full or differential.")
            if last_full:
                print("      last full: %s" % last_full)
            print("      No log backups are possible in this model. If the stated RPO is %d"
                  % args.rpo_minutes)
            print("      minutes, SIMPLE cannot meet it and no backup schedule will change that.")
            findings += 1

        elif model == "FULL":
            if logs24 == 0 or not last_log:
                print("      FULL WITH NO LOG BACKUPS.")
                print("      This is the worst of both: the recovery point is the same as SIMPLE,")
                print("      and the log grows without bound because nothing truncates it.")
                if data_mb and log_mb > data_mb:
                    print("      Log is %.0f MB against %.0f MB of data - already larger than the"
                          % (log_mb, data_mb))
                    print("      database it protects. This fills the disk, which is the most")
                    print("      common self-inflicted SQL outage.")
                findings += 1
            else:
                interval = 1440.0 / logs24 if logs24 else 9999
                print("      %d log backup(s) in 24h - roughly every %.0f minutes" % (logs24, interval))
                if interval > args.rpo_minutes:
                    print("      EXCEEDS THE STATED RPO. Worst-case loss is the interval, not the")
                    print("      objective.")
                    findings += 1

        elif model == "BULK_LOGGED":
            print("      BULK_LOGGED is a temporary setting for a bulk load, not a steady state.")
            print("      Point-in-time restore works only if no bulk operation fell inside the")
            print("      log interval you need to stop within - and you cannot tell from here")
            print("      whether one did.")
            findings += 1

        if copy_only_logs:
            print("      %d COPY_ONLY log backup(s) recorded. Copy-only is for FULL backups you"
                  % copy_only_logs)
            print("      want outside the chain; a copy-only log backup is unusual and worth")
            print("      confirming - it suggests something is taking logs it should not.")
            findings += 1

    print("\nCHAIN INTEGRITY")
    print("  This report cannot prove the chain is unbroken - only an LSN walk across every")
    print("  backupset can. What breaks a chain is switching to SIMPLE, or a log backup taken")
    print("  by a third-party agent or an operator clearing space, which you then do not hold.")
    print("  A FULL BACKUP DOES NOT START A NEW CHAIN, which is the assumption that produces")
    print("  the hole nobody notices until a restore is attempted.")

    print("\nAND: a backup that has never been restored is a file. RESTORE VERIFYONLY checks")
    print("readability, not restorability. Restoring user databases to a new instance without")
    print("master and msdb loses logins, jobs and backup history, and the logins become")
    print("orphaned users. If the database is encrypted, the TDE certificate must travel too.")
    return 1 if findings else 0


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Demonstrate what each recovery model forfeits and break a log chain deliberately to see how the failure presents.

### Steps

1. Set a test database to SIMPLE and attempt a log backup.
2. Record the error and state what the best possible restore point now is.
3. Switch to FULL, take a full backup, and confirm log backups now succeed.
4. Insert data, take a log backup, insert more, and restore to a point between them.
5. Take a second full backup and confirm it did not start a new log chain.
6. Switch to SIMPLE and back to FULL without taking a full backup, then attempt a log backup.
7. Take an out-of-band log backup with a different tool and delete it.
8. Attempt a point-in-time restore across the gap and record how the failure presents.
9. Take a COPY_ONLY full backup and confirm the chain is unaffected.
10. Restore the database to a different instance without master and list orphaned users.

### Validation

A log backup fails under SIMPLE and succeeds under FULL.,The second full backup is shown not to have started a new chain.,A missing log backup breaks point-in-time restore at that gap.,COPY_ONLY leaves the chain intact, and orphaned users appear after restoring without master.

## Operational automation

## Automating recoverability assurance

**Alert on FULL recovery model with no log backup in the last interval.** It has the same recovery point as SIMPLE and an unbounded log, and it is the most common self-inflicted SQL outage.

**Walk the LSN sequence rather than checking that backups ran.** A job succeeding says nothing about whether the chain has a hole left by something else taking a log backup.

**Compare log backup interval against the stated RPO per database.** Worst-case loss is the interval, and the objective is frequently written down without anyone checking the schedule meets it.

**Restore-test on a schedule, not just verify.** RESTORE VERIFYONLY checks readability; only an actual restore proves restorability, and that includes the TDE certificate and the system databases.

## Troubleshooting

### Scenario 1: The transaction log grew until the disk filled

**Likely cause:** The database is in FULL recovery with no log backups, so nothing truncates the log

**Resolution:** Either schedule log backups or switch to SIMPLE deliberately; FULL without log backups gives the SIMPLE recovery point at the cost of an unbounded log

### Scenario 2: Point-in-time restore failed at a specific log backup

**Likely cause:** The chain has a gap — a log backup was taken by another tool or an operator and is not held

**Resolution:** Walk the LSN sequence to locate the break; note that taking another full backup does not repair or restart the chain

### Scenario 3: A log backup cannot be taken at all

**Likely cause:** The database is in SIMPLE recovery, where the log is truncated at each checkpoint

**Resolution:** Switch to FULL and take a full backup to start the chain; the model is the constraint, not the backup job

### Scenario 4: Restore to a point in time is not possible despite FULL recovery

**Likely cause:** The database was in BULK_LOGGED and a bulk operation fell inside the target log interval

**Resolution:** Restore to the end of that log backup instead; BULK_LOGGED is a temporary setting for a load rather than a steady state

### Scenario 5: Logins do not work after restoring to a new instance

**Likely cause:** User databases were restored without master, so the database users have no matching server principal

**Resolution:** Restore or recreate the logins and remap; this also affects jobs and backup history held in msdb

### Scenario 6: A verified backup could not be restored

**Likely cause:** RESTORE VERIFYONLY checks that the backup is readable, not that it is restorable

**Resolution:** Restore-test on a schedule; verification is a file check rather than a recovery test

## Interview questions

### 1. What does the recovery model actually control?

What the transaction log does with committed transactions, and everything else follows from that. SIMPLE truncates the log at each checkpoint, so no log backups are possible and the best restore point you can ever have is the last full or differential — which is correct for a database whose source can be reloaded and wrong for anything transactional. FULL retains log records until a log backup is taken, which is what makes point-in-time restore possible and also means the log grows until you back it up. BULK_LOGGED minimally logs bulk operations for speed, and the catch is precise: point-in-time still works unless the interval you want to stop within contains a bulk operation. It is a temporary setting for a load rather than something to leave a database in.

### 2. What is the most common self-inflicted SQL outage?

A database in FULL recovery with no log backup schedule. The log grows until it fills the disk, and the reason it is so common is that FULL sounds like the safe choice — somebody sets it believing it means better protected. What they actually have is the worst of both: the recovery point is identical to SIMPLE because there are no log backups to restore, and they are paying for it with an unbounded log file that eventually takes the instance down. The check is one query comparing last full against last log backup per database, and it finds this immediately.

### 3. What breaks a log chain?

Switching to SIMPLE, or a log backup taken by something you do not hold — a third-party agent running its own schedule, or an operator taking an ad-hoc log backup to clear space during an incident. The assumption that causes real damage is that a full backup starts a new chain. It does not, and people believe it does, so after a gap they take a fresh full backup, assume they are protected, and discover during a restore that the chain is still broken at the original point. COPY_ONLY exists precisely for the legitimate version of this: when you want a full backup for a developer or a test refresh, copy-only takes it without affecting the chain at all.

### 4. What does a restore actually require beyond the database backup?

More than people plan for. The restore itself is a sequence rather than a command — full with NORECOVERY, then every log with NORECOVERY, then the last one with RECOVERY or STOPAT — and recovering too early ends the sequence and you start again. Beyond that: the system databases, because restoring user databases to a new instance without master and msdb loses the logins, the SQL Agent jobs and the backup history, and every database user becomes orphaned. And if the database is encrypted with TDE, the certificate has to travel with it or the backup is simply unrestorable. The general point is that a backup which has never been restored is a file — RESTORE VERIFYONLY checks readability rather than restorability, and only an actual restore proves anything.

## Certification alignment

- Azure Database Administrator Associate (DP-300) — backup and restore strategy
- Microsoft Certified: Azure Data Fundamentals (DP-900)
- Windows Server Hybrid Administrator (AZ-800) — data protection
- ISACA CISA — backup and recovery controls

## References

- Microsoft Learn: SQL Server recovery models
- Microsoft Learn: transaction log backups and the log chain
- Microsoft Learn: restore to a point in time
- Microsoft Learn: troubleshoot a full transaction log

## Suggested video search

SQL Server recovery model simple full bulk logged log chain point in time restore STOPAT COPY_ONLY orphaned users msdb restore verifyonly

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
