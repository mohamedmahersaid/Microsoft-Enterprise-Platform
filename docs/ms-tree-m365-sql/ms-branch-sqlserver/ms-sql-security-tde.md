---
id: 'ms-sql-security-tde'
title: 'SQL Server Security Transparent Data Encryption and Always Encrypted'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Exchange/M365 & SQL Server'
branch: 'SQL Server Platform'
---

# SQL Server Security Transparent Data Encryption and Always Encrypted

**Level:** Advanced
**Tree:** [Exchange/M365 & SQL Server](../README.md)
**Branch:** [SQL Server Platform](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# SQL Server Security, TDE and Always Encrypted

The two encryption technologies people conflate protect against **completely different threats**, and choosing on the wrong basis produces a control that does not address the risk it was bought for.

## TDE protects data at rest and nothing else

**Transparent Data Encryption** encrypts the database files, log and backups on disk. It is transparent because the engine decrypts on read — so **any user with permission sees plaintext**, and a database administrator sees everything.

What it defends against is precisely: **a stolen disk, a stolen backup file, or a decommissioned array**. That is a real and common exposure, and TDE is the right control for it.

What it does not defend against is anyone who can query the database, which includes the DBA, an application with a compromised connection string, and an attacker who has obtained credentials.

**A backup of a TDE database is useless without the certificate** — which is exactly the point, and also the recurring operational disaster: the certificate was never backed up, or was backed up to the same place as the database, and the restore is impossible.

## Always Encrypted protects against the database administrator

**Always Encrypted** encrypts specific columns in the client driver. The engine stores and returns ciphertext and **never holds the key**. A DBA querying the table sees encrypted values.

That is the threat model it addresses: **separating those who manage the data from those who may read it** — which is a genuine regulatory requirement in banking and healthcare rather than a theoretical concern.

The cost is real and worth stating plainly. **Deterministic** encryption permits equality lookups and leaks distribution, so a column with few distinct values is analysable. **Randomised** is stronger and permits no operations at all — no LIKE, no range, no ORDER BY, no indexing beyond equality on deterministic columns. Applications frequently need reworking, and the driver must support it.

**Always Encrypted with secure enclaves** relaxes some of this, permitting in-place encryption and richer operations, at the cost of enclave infrastructure.

## The decision

**TDE for compliance requirements about data at rest** — it is cheap, transparent and there is little reason not to run it.

**Always Encrypted only for the specific columns where the DBA must not read the data** — usually a handful, not a schema.

Applying Always Encrypted broadly because it sounds stronger produces an application that cannot query its own data.

## Everything else matters more than both

The controls that prevent most actual breaches are unglamorous: **least-privilege database roles rather than db_owner for the application account**, **authentication through Entra ID rather than SQL logins with shared passwords**, **auditing that records who read what**, and **dynamic data masking** for the far more common case of limiting what support staff see in a live system.

An estate with TDE and Always Encrypted and an application connecting as sysadmin has bought encryption and left the door open.

## Architecture and flow

```mermaid
flowchart TD
    C["Two technologies people conflate"] --> C1["They protect against COMPLETELY DIFFERENT threats"]
    C1 --> C2["Choosing on the wrong basis buys a control for the wrong risk"]
    T["TDE - data at rest, and nothing else"] --> T1["Encrypts files, log and backups on disk"]
    T1 --> T2["Transparent: the engine decrypts on read"]
    T2 --> T3["ANY user with permission sees plaintext"]
    T3 --> T4["A DBA sees everything"]
    T --> T5["Defends against: stolen disk · stolen backup · decommissioned array"]
    T5 --> T6["Real and common - TDE is the right control for it"]
    T --> T7["Does NOT defend against anyone who can query"]
    T7 --> T8["DBA · compromised connection string · stolen credentials"]
    T --> T9["A TDE backup is useless without the CERTIFICATE"]
    T9 --> T10["Exactly the point - and the recurring disaster"]
    T10 --> T11["Never backed up, or backed up to the same place"]
    T11 --> T12["...and the restore is impossible"]
    A["ALWAYS ENCRYPTED - protects against the DBA"] --> A1["Encrypts specific columns IN THE CLIENT DRIVER"]
    A1 --> A2["The engine stores ciphertext and NEVER HOLDS THE KEY"]
    A2 --> A3["A DBA querying the table sees encrypted values"]
    A --> A4["Threat model: separate who MANAGES from who may READ"]
    A4 --> A5["A genuine regulatory requirement in banking and healthcare"]
    A --> A6["THE COST IS REAL"]
    A6 --> A7["DETERMINISTIC: equality lookups, leaks distribution"]
    A7 --> A8["Few distinct values = analysable"]
    A6 --> A9["RANDOMISED: stronger, NO operations at all"]
    A9 --> A10["No LIKE, no range, no ORDER BY, no useful indexing"]
    A6 --> A11["Applications frequently need reworking; driver must support it"]
    A --> A12["Secure enclaves relax some of this, at infrastructure cost"]
    D{"The decision"} --> D1["TDE for compliance about data at rest"]
    D1 --> D2["Cheap, transparent, little reason not to run it"]
    D --> D3["Always Encrypted ONLY where the DBA must not read"]
    D3 --> D4["Usually a handful of columns, not a schema"]
    D --> D5["Applying it broadly because it sounds stronger..."]
    D5 --> D6["...produces an application that cannot query its own data"]
    E["Everything else matters MORE than both"] --> E1["Least-privilege roles, not db_owner for the app account"]
    E --> E2["Entra ID authentication, not shared SQL logins"]
    E --> E3["Auditing that records who read what"]
    E --> E4["Dynamic data masking for what support staff see"]
    E4 --> E5["The far more common case"]
    E --> E6["TDE plus Always Encrypted plus an app connecting as sysadmin"]
    E6 --> E7["...has bought encryption and left the door open"]
```

## Commands

### Command 1

Show which databases have TDE enabled and what encrypts the database encryption key

```text
Invoke-Sqlcmd -Query "SELECT db_name(database_id) AS db, encryption_state, encryptor_type FROM sys.dm_database_encryption_keys"
```

### Command 2

Check whether the TDE certificate private key has ever been backed up, since a backup without it is unrestorable

```text
Invoke-Sqlcmd -Query "SELECT name, pvt_key_last_backup_date, expiry_date FROM sys.certificates WHERE pvt_key_encryption_type_desc <> 'NO_PRIVATE_KEY'"
```

### Command 3

List Always Encrypted columns with their encryption type, since deterministic and randomised permit different operations

```text
Invoke-Sqlcmd -Query "SELECT c.name AS col, c.encryption_type_desc, k.name AS cek FROM sys.columns c JOIN sys.column_encryption_keys k ON c.column_encryption_key_id = k.column_encryption_key_id"
```

### Command 4

Find accounts holding broad database roles, which usually matters more than either encryption technology

```text
Invoke-Sqlcmd -Query "SELECT p.name, p.type_desc, r.name AS role FROM sys.database_principals p JOIN sys.database_role_members m ON p.principal_id = m.member_principal_id JOIN sys.database_principals r ON m.role_principal_id = r.principal_id WHERE r.name IN ('db_owner','db_datawriter')"
```

### Command 5

Confirm auditing records who read what, which is the control that survives a compromised legitimate account

```text
Invoke-Sqlcmd -Query "SELECT name, is_state_enabled, audit_file_path FROM sys.server_audits; SELECT name, audit_action_name FROM sys.server_audit_specification_details"
```

### Command 6

List dynamic data masking, which addresses the far more common case of limiting what support staff see

```text
Invoke-Sqlcmd -Query "SELECT t.name AS tbl, c.name AS col, c.is_masked, c.masking_function FROM sys.masked_columns c JOIN sys.tables t ON c.object_id = t.object_id"
```

### Command 7

Compare SQL logins against Entra-backed principals, since shared SQL passwords undermine everything above them

```text
Invoke-Sqlcmd -Query "SELECT name, type_desc FROM sys.server_principals WHERE type IN ('S','E','X') AND is_disabled = 0"
```

## Automation scripts

### audit-sql-data-protection.py

```python
#!/usr/bin/env python3
"""Assesses SQL Server data protection against the THREAT it is meant to address, rather
than against a checklist of encryption features.

The two technologies protect against completely different things and are constantly
conflated:

  TDE encrypts files, log and backups on disk, and the engine decrypts on read - so any
  user with permission sees plaintext and a DBA sees everything. It defends against a
  stolen disk, a stolen backup file or a decommissioned array. That is a real exposure and
  TDE is the right control for it. It defends against nobody who can query the database.

  ALWAYS ENCRYPTED encrypts specific columns in the client driver, and the engine never
  holds the key - so a DBA querying the table sees ciphertext. That addresses separating
  who manages the data from who may read it, which is a genuine regulatory requirement.
  The cost is real: randomised encryption permits NO operations at all, deterministic
  permits equality and leaks distribution, and applications frequently need reworking.

The finding this exists to produce: an estate with both technologies deployed and an
application connecting as sysadmin has bought encryption and left the door open.

Input CSV:
    database,tde,cert_backed_up,ae_columns,app_role,auth_mode,audit_enabled,threat
    payments,yes,yes,4,db_datareader,entra,yes,dba-separation
    reporting,yes,no,0,db_owner,sql,no,disk-theft

Usage:
    python3 audit-sql-data-protection.py databases.csv
"""
import csv
import sys

BROAD_ROLES = {"db_owner", "sysadmin", "db_securityadmin", "db_accessadmin"}


def truthy(v):
    return (v or "").strip().lower() in ("yes", "y", "true", "1")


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

    exit_code = 0
    unrestorable, mismatched, broad, weak_auth, no_audit = [], [], [], [], []

    print("PER-DATABASE ASSESSMENT")
    for r in rows:
        db = (r.get("database") or "?").strip()
        tde = truthy(r.get("tde"))
        cert = truthy(r.get("cert_backed_up"))
        try:
            ae = int(r.get("ae_columns") or 0)
        except ValueError:
            ae = 0
        role = (r.get("app_role") or "").strip().lower()
        auth = (r.get("auth_mode") or "").strip().lower()
        audit = truthy(r.get("audit_enabled"))
        threat = (r.get("threat") or "").strip().lower()

        print("  %-18s tde=%-3s ae_cols=%-3d app_role=%-16s auth=%-6s audit=%s"
              % (db[:18], "yes" if tde else "no", ae, role[:16], auth, "yes" if audit else "no"))

        if tde and not cert:
            unrestorable.append(db)
        if threat == "dba-separation" and ae == 0:
            mismatched.append((db, "needs DBA separation and has NO Always Encrypted columns - "
                                   "TDE does not address this threat at all, because the engine "
                                   "decrypts on read and a DBA sees everything"))
        if threat == "disk-theft" and not tde:
            mismatched.append((db, "needs protection against stolen media and has no TDE, which "
                                   "is exactly the control for it"))
        if role in BROAD_ROLES:
            broad.append((db, role))
        if auth == "sql":
            weak_auth.append(db)
        if not audit:
            no_audit.append(db)

    if unrestorable:
        print("\nTDE CERTIFICATE NEVER BACKED UP (%d) - UNRESTORABLE" % len(unrestorable))
        for d in unrestorable:
            print("  %s" % d)
        print("  A backup of a TDE database is useless without the certificate. That is")
        print("  precisely the point of the control and also the recurring operational")
        print("  disaster - and note that backing the certificate up to the SAME place as the")
        print("  database defeats both the security and the recovery purpose.")
        exit_code = 1

    if mismatched:
        print("\nCONTROL DOES NOT MATCH THE STATED THREAT (%d)" % len(mismatched))
        for d, why in mismatched:
            print("  %-18s %s" % (d[:18], why))
        exit_code = 1

    if broad:
        print("\nAPPLICATION ACCOUNT WITH BROAD ROLE (%d)" % len(broad))
        for d, role in broad:
            print("  %-18s %s" % (d[:18], role))
        print("  This matters more than either encryption technology. An estate with TDE and")
        print("  Always Encrypted and an application connecting with owner rights has bought")
        print("  encryption and left the door open.")
        exit_code = 1

    if weak_auth:
        print("\nSQL AUTHENTICATION RATHER THAN ENTRA (%d)" % len(weak_auth))
        for d in weak_auth[:10]:
            print("  %s" % d)
        print("  Shared SQL logins with static passwords undermine every control above them.")
        exit_code = 1

    if no_audit:
        print("\nNO AUDITING (%d)" % len(no_audit))
        for d in no_audit[:10]:
            print("  %s" % d)
        print("  Auditing recording who read what is the control that still works when the")
        print("  access itself was legitimate and the account was compromised.")
        exit_code = 1

    ae_heavy = [r for r in rows if int(r.get("ae_columns") or 0) > 20]
    if ae_heavy:
        print("\nEXTENSIVE ALWAYS ENCRYPTED USE (%d database(s))" % len(ae_heavy))
        for r in ae_heavy:
            print("  %-18s %s columns" % (r["database"][:18], r["ae_columns"]))
        print("  Confirm this was chosen per column rather than applied broadly. Randomised")
        print("  encryption permits no LIKE, no range, no ORDER BY and no useful indexing;")
        print("  deterministic permits equality and leaks distribution, so a column with few")
        print("  distinct values is analysable. Applying it because it sounds stronger")
        print("  produces an application that cannot query its own data.")

    print("\nAlso consider dynamic data masking. It addresses the far more common case -")
    print("limiting what support staff see in a live system - and it is much cheaper than")
    print("column encryption for that purpose.")
    return exit_code


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

## Lab

**Objective:** Demonstrate that TDE and Always Encrypted defend against different attackers, and that the certificate is what makes a TDE backup restorable.

### Steps

1. Enable TDE on a test database and confirm the encryption state.
2. Query the data as a database administrator and record what is visible.
3. Take a backup, copy it to another instance without the certificate, and attempt a restore.
4. Back up the certificate, restore it on the second instance, and repeat the restore.
5. Configure Always Encrypted on one column with deterministic encryption.
6. Query that column as a DBA and record what is returned.
7. Query it through an application driver configured with the key and compare.
8. Attempt a range query and a LIKE against the encrypted column.
9. Change the column to randomised encryption and repeat the equality query.
10. Check what database role the application account holds and assess whether the encryption matters given that role.

### Validation

The DBA sees plaintext under TDE and ciphertext under Always Encrypted.,The TDE backup restores only after the certificate is present on the target.,Range and pattern queries fail against encrypted columns, and equality fails under randomised.,The application account privilege level is assessed as a control alongside the encryption.

## Operational automation

## Automating data protection assurance

**Alert if a TDE certificate has never had its private key backed up.** A backup without the certificate is unrestorable, and the discovery is invariably during a restore attempt.

**Verify the certificate backup is stored separately from the database backup.** Storing both together defeats the security purpose and provides no recovery benefit either.

**Report application accounts holding broad database roles alongside the encryption state.** The two belong in the same report, because encryption plus an over-privileged application account is a common and misleading posture.

**Track Always Encrypted column counts and encryption types.** Broad randomised encryption is usually a design error rather than a strong posture, and it surfaces as application queries that cannot run.

## Troubleshooting

### Scenario 1: A TDE-protected backup cannot be restored on another instance

**Likely cause:** The certificate protecting the database encryption key is not present on the target

**Resolution:** Back up the certificate and private key separately from the database and restore it first; this is the point of the control and the recurring operational disaster

### Scenario 2: A database administrator can read data that was supposed to be protected

**Likely cause:** TDE is transparent — the engine decrypts on read, so anyone with query permission sees plaintext

**Resolution:** Use Always Encrypted for the specific columns the DBA must not read; TDE does not address this threat at all

### Scenario 3: Queries against an encrypted column fail or return nothing useful

**Likely cause:** Randomised encryption permits no operations, and deterministic permits only equality

**Resolution:** Choose the encryption type per column against how it is actually queried, or consider secure enclaves where richer operations are required

### Scenario 4: Application development stalled after enabling column encryption

**Likely cause:** Always Encrypted was applied broadly rather than to the specific columns requiring DBA separation

**Resolution:** Restrict it to the handful of columns that genuinely need it; applying it because it sounds stronger produces an application that cannot query its own data

### Scenario 5: A breach occurred despite full encryption deployment

**Likely cause:** The application connects with broad database rights, so a compromised connection string reads everything in plaintext

**Resolution:** Least-privilege roles matter more than either encryption technology; encryption with an over-privileged application account is a door left open

### Scenario 6: It is impossible to establish who read a sensitive table

**Likely cause:** Auditing is not configured, so legitimate-looking access leaves no record

**Resolution:** Enable auditing that records reads; it is the control that still works when the account was legitimate and compromised

## Interview questions

### 1. What is the difference between TDE and Always Encrypted?

They protect against completely different threats, and conflating them is the most common error here. TDE encrypts the database files, log and backups on disk, and it is transparent because the engine decrypts on read — so any user with permission sees plaintext and a database administrator sees everything. What it defends against is precisely a stolen disk, a stolen backup file, or a decommissioned array, and that is a real and common exposure for which TDE is exactly the right control. Always Encrypted encrypts specific columns in the client driver, and the engine never holds the key, so a DBA querying the table sees ciphertext. That addresses separating who manages the data from who may read it, which is a genuine regulatory requirement in banking and healthcare rather than a theoretical concern. Choosing on the wrong basis buys a control that does not address the risk it was purchased for.

### 2. What is the cost of Always Encrypted?

Real and worth stating plainly before anyone commits to it. Deterministic encryption permits equality lookups but leaks distribution, so a column with few distinct values — a status field, a country code — is analysable from the ciphertext alone. Randomised is stronger and permits no operations at all: no LIKE, no range comparison, no ORDER BY, no useful indexing. Applications frequently need reworking, and the client driver has to support it. That is why it should be applied to the handful of columns where the DBA genuinely must not read the data, not to a schema. Applying it broadly because it sounds stronger produces an application that cannot query its own data, and that discovery comes late. Secure enclaves relax some of the restrictions and permit in-place encryption and richer operations, at the cost of running enclave infrastructure.

### 3. What is the classic TDE operational failure?

The certificate. A backup of a TDE-protected database is useless without the certificate that protects the database encryption key — which is precisely the point of the control, and also the disaster that recurs. Either the certificate was never backed up at all, and the discovery happens during a restore attempt when it is far too late, or it was backed up to the same location as the database backups, which defeats the security purpose entirely and provides no recovery benefit because you lose both together. So the two checks worth automating are whether the private key has ever been backed up, and whether it is stored separately from the database backups. Both are trivial queries and both are commonly false.

### 4. What matters more than either?

The unglamorous controls. Least-privilege database roles rather than the application account holding db_owner — an estate with TDE and Always Encrypted and an application connecting as sysadmin has bought encryption and left the door wide open, because a compromised connection string reads everything in plaintext regardless. Authentication through Entra ID rather than SQL logins with shared static passwords. Auditing that records who read what, which is the control that still functions when the access itself was legitimate and the account was compromised. And dynamic data masking, which addresses the far more common practical case of limiting what support staff see in a live system, and is considerably cheaper than column encryption for that purpose. I would want all of those in place before treating encryption as the answer to anything.

## Certification alignment

- Azure Database Administrator Associate (DP-300) — securing SQL data
- Microsoft Certified: Azure Security Engineer (AZ-500) — data protection
- Microsoft Cybersecurity Architect Expert (SC-100) — data security strategy
- ISACA CISA — database controls and encryption

## References

- Microsoft Learn: Transparent Data Encryption and certificate management
- Microsoft Learn: Always Encrypted and secure enclaves
- Microsoft Learn: dynamic data masking
- Microsoft Learn: SQL Server auditing

## Suggested video search

SQL Server transparent data encryption certificate backup Always Encrypted deterministic randomised column encryption key secure enclaves dynamic data masking Entra authentication

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
