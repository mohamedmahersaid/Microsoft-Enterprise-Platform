---
id: 'ms-azure-backup-workloads'
title: 'Azure Backup for Microsoft Workloads Recovery Services Vault and Retention'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'SQL Recovery Models, Azure Backup and Site Recovery'
branch: 'Recovery Models, Vaults and Replication'
---

# Azure Backup for Microsoft Workloads Recovery Services Vault and Retention

**Level:** Advanced
**Tree:** [SQL Recovery Models, Azure Backup and Site Recovery](../README.md)
**Branch:** [Recovery Models, Vaults and Replication](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Azure Backup and the Recovery Services Vault

The vault is an Azure resource with its own properties, and the two that matter most are the ones nobody sets deliberately: **soft delete** and **immutability**.

## What the vault is for

A Recovery Services vault holds backups for VMs, SQL in a VM, SAP HANA, Azure Files and on-premises workloads through the MARS agent. A Backup vault covers the newer workloads — blobs, disks, PostgreSQL.

The distinction matters because **they are separate resources with separate policies**, and an estate frequently has both while believing it has one backup story.

## Soft delete is on by default and is the control that matters

Deleted backup data is retained for a period during which it cannot be permanently removed. That is the defence against **an attacker with subscription rights deleting the backups before encrypting the estate** — which is the standard ransomware sequence and the reason it exists.

**Immutable vaults** go further: once enabled and locked, retention cannot be reduced and backups cannot be deleted early by anyone, including a subscription owner. **Locking is irreversible**, which is the point and also why it needs a deliberate decision rather than a default.

An estate that has soft delete enabled and immutability unlocked has a control someone with sufficient rights can still switch off.

## Where the vault does not reach

This is the part most often missed. **Azure Backup does not back up Microsoft 365.** Exchange Online, SharePoint, OneDrive and Teams data is not covered by a Recovery Services vault at all.

Microsoft 365 has retention, litigation hold and recycle bins — which are **retention controls, not backup**. They protect against user deletion within a window; they do not protect against a malicious admin, a compromised tenant, or a requirement to restore a mailbox to a point in time months ago.

Whether that gap needs filling with a third-party product is a real decision, and the failure is not making it — assuming the vault covers the tenant.

## Design decisions that bite later

**Vault region equals workload region**, and a vault cannot be moved. Cross-region restore must be enabled at the vault before it is needed, and it cannot be enabled retrospectively for existing recovery points.

**Retention is a policy property and changing it is not retroactive** in the way people expect — extending retention applies to new recovery points.

**Backup does not follow the workload.** A VM moved to another subscription loses its protection, and the recovery points stay in the original vault.

**Cost is dominated by retention and change rate**, not by protected instance count, which is why a long-retention policy on a high-churn database is the line item that surprises people.

## What to monitor

**Job failure by workload, not aggregate success rate.** A 98% success rate that always fails the same database is a total failure for that database.

**Unprotected resources** — a VM created without a backup policy is invisible until it is needed.

**Restore tests.** Azure Backup reports jobs, not recoverability, and the two are not the same claim.

## Architecture and flow

```mermaid
flowchart TD
    V["The vault is an Azure RESOURCE with properties"] --> V1["Two matter most and nobody sets them deliberately"]
    V1 --> V2["SOFT DELETE and IMMUTABILITY"]
    W["What it covers"] --> W1["Recovery Services vault: VMs, SQL in VM, SAP HANA, Files, MARS"]
    W --> W2["Backup vault: blobs, disks, PostgreSQL"]
    W2 --> W3["SEPARATE resources with separate policies"]
    W3 --> W4["Estates have both while believing they have one story"]
    S["SOFT DELETE - on by default"] --> S1["Deleted data retained, cannot be permanently removed"]
    S1 --> S2["Defends against an attacker deleting backups first"]
    S2 --> S3["The standard ransomware sequence"]
    I["IMMUTABLE VAULT goes further"] --> I1["Retention cannot be reduced"]
    I --> I2["Backups cannot be deleted early by anyone"]
    I2 --> I3["Including a subscription owner"]
    I --> I4["LOCKING IS IRREVERSIBLE"]
    I4 --> I5["The point, and why it needs a decision not a default"]
    I --> I6["Soft delete on, immutability unlocked"]
    I6 --> I7["= a control someone with rights can still switch off"]
    G{"Where the vault does NOT reach"} --> G1["AZURE BACKUP DOES NOT BACK UP MICROSOFT 365"]
    G1 --> G2["Exchange Online · SharePoint · OneDrive · Teams"]
    G2 --> G3["Not covered by a Recovery Services vault at all"]
    G --> G4["M365 has retention, litigation hold, recycle bins"]
    G4 --> G5["RETENTION CONTROLS, NOT BACKUP"]
    G5 --> G6["Protect against user deletion within a window"]
    G5 --> G7["Not a malicious admin, compromised tenant, or point-in-time months back"]
    G --> G8["Whether to fill the gap is a real decision"]
    G8 --> G9["The failure is not making it - assuming the vault covers the tenant"]
    D["Decisions that bite later"] --> D1["Vault region = workload region; a vault CANNOT MOVE"]
    D --> D2["Cross-region restore must be enabled BEFORE it is needed"]
    D2 --> D2a["Cannot be enabled retrospectively for existing recovery points"]
    D --> D3["Extending retention applies to NEW recovery points"]
    D --> D4["Backup does not follow the workload"]
    D4 --> D4a["A VM moved to another subscription loses protection"]
    D --> D5["Cost is retention x change rate, not instance count"]
    M["Monitor"] --> M1["Failure BY WORKLOAD, not aggregate success"]
    M1 --> M2["98% that always fails the same database is total failure for it"]
    M --> M3["UNPROTECTED resources - invisible until needed"]
    M --> M4["Restore tests - jobs are not recoverability"]
```

## Commands

### Command 1

List vaults and their regions, since a vault cannot be moved and must sit with the workload

```text
az backup vault list --query "[].{name:name,rg:resourceGroup,location:location}" --output table
```

### Command 2

Read the two properties that matter most, both of which are frequently left at whatever the default was

```text
az backup vault backup-properties show --name rsv-prod --resource-group rg-bk --query "{softDelete:softDeleteFeatureState,crossRegion:crossRegionRestoreFlag,storage:storageType}"
```

### Command 3

Check immutability state, since unlocked immutability can still be disabled by someone with rights

```text
az backup vault show --name rsv-prod --resource-group rg-bk --query "properties.securitySettings.immutabilitySettings"
```

### Command 4

Show protection health per item rather than an aggregate success rate

```text
az backup item list --vault-name rsv-prod --resource-group rg-bk --query "[].{item:properties.friendlyName,health:properties.healthStatus,lastBackup:properties.lastBackupStatus}" --output table
```

### Command 5

List failures by workload, since a repeated failure on one item is a total failure for that item

```text
az backup job list --vault-name rsv-prod --resource-group rg-bk --status Failed --query "[].{item:properties.entityFriendlyName,op:properties.operation,time:properties.startTime}" --output table
```

### Command 6

Find virtual machines with no backup item, which are invisible until a restore is needed

```text
az vm list --query "[].{name:name,rg:resourceGroup}" -o tsv | while read -r n g; do az backup item list --vault-name rsv-prod --resource-group rg-bk --query "[?contains(properties.friendlyName,'$n')] | length(@)" -o tsv | grep -q "^0$" && echo "UNPROTECTED $g/$n"; done
```

### Command 7

Perform an actual restore, which is the only thing that demonstrates recoverability rather than job success

```text
az backup restore restore-disks --vault-name rsv-prod --resource-group rg-bk --container-name CONT --item-name ITEM --rp-name RP --storage-account stbkstage
```

## Automation scripts

### audit-vault-protection.py

```python
#!/usr/bin/env python3
"""Audits Azure Backup coverage and reports the gap that is most often missed entirely.

AZURE BACKUP DOES NOT BACK UP MICROSOFT 365. Exchange Online, SharePoint, OneDrive and
Teams data is not covered by a Recovery Services vault at all. Microsoft 365 has retention,
litigation hold and recycle bins - and those are RETENTION CONTROLS rather than backup. They
protect against user deletion inside a window; they do not protect against a malicious
admin, a compromised tenant, or a requirement to restore a mailbox to a point in time months
ago. Whether that gap needs a third-party product is a real decision, and the failure is not
making it - assuming the vault covers the tenant.

Also checks the two vault properties nobody sets deliberately:
  SOFT DELETE   retains deleted backup data so it cannot be permanently removed immediately.
                This is the defence against an attacker with subscription rights deleting
                the backups before encrypting the estate - the standard ransomware sequence.
  IMMUTABILITY  once locked, retention cannot be reduced and backups cannot be deleted early
                by anyone including a subscription owner. Locking is IRREVERSIBLE, which is
                the point. Soft delete on with immutability unlocked leaves a control that
                someone with sufficient rights can still switch off.

Input CSV:
    vault,region,soft_delete,immutability,cross_region_restore,protected_items,failed_items
    rsv-prod,uaenorth,Enabled,Unlocked,false,220,3

plus a second CSV of workloads expected to be protected:
    workload,type,protected
    vm-app01,vm,yes
    exchange-online,m365,no

Usage:
    python3 audit-vault-protection.py vaults.csv workloads.csv
"""
import csv
import sys
from collections import Counter


def truthy(v):
    return (v or "").strip().lower() in ("yes", "y", "true", "enabled", "1")


def load(path):
    try:
        with open(path, newline="", encoding="utf-8") as fh:
            return list(csv.DictReader(fh))
    except OSError as exc:
        print("error reading %s: %s" % (path, exc), file=sys.stderr)
        sys.exit(1)


def main(argv):
    if len(argv) != 3:
        print(__doc__)
        return 2
    vaults = load(argv[1])
    workloads = load(argv[2])
    if not vaults:
        print("error: no vaults listed", file=sys.stderr)
        return 1

    findings = 0

    print("VAULTS")
    for v in vaults:
        name = (v.get("vault") or "?").strip()
        region = (v.get("region") or "?").strip()
        sd = (v.get("soft_delete") or "").strip()
        imm = (v.get("immutability") or "").strip().lower()
        crr = truthy(v.get("cross_region_restore"))
        try:
            protected = int(v.get("protected_items") or 0)
            failed = int(v.get("failed_items") or 0)
        except ValueError:
            protected, failed = 0, 0

        print("  %-18s %-12s items=%d failed=%d" % (name[:18], region, protected, failed))

        if not truthy(sd):
            print("      SOFT DELETE DISABLED. An attacker with subscription rights can delete")
            print("      the backups and then encrypt the estate, which is the standard")
            print("      ransomware sequence this control exists to break.")
            findings += 1

        if imm in ("", "disabled"):
            print("      IMMUTABILITY NOT ENABLED.")
            findings += 1
        elif imm == "unlocked":
            print("      Immutability enabled but UNLOCKED - a subscription owner can still")
            print("      disable it. Locking is irreversible, which is exactly why it is a")
            print("      deliberate decision rather than a default, but unlocked immutability")
            print("      is a control the adversary you are worried about can remove.")
            findings += 1

        if not crr:
            print("      Cross-region restore off. It must be enabled BEFORE it is needed and")
            print("      cannot be applied retrospectively to existing recovery points - and")
            print("      the vault itself cannot be moved.")
            findings += 1

        if failed:
            print("      %d item(s) failing. Report failure BY WORKLOAD rather than as a success"
                  % failed)
            print("      rate - 98%% success that always fails the same database is a total")
            print("      failure for that database.")
            findings += 1

    print("\nWORKLOAD COVERAGE")
    by_type = Counter()
    unprotected = []
    m365 = []
    for w in workloads:
        t = (w.get("type") or "?").strip().lower()
        by_type[t] += 1
        if t == "m365":
            m365.append(w.get("workload"))
        elif not truthy(w.get("protected")):
            unprotected.append((w.get("workload"), t))

    for t, n in by_type.most_common():
        print("  %-12s %d" % (t, n))

    if unprotected:
        print("\nUNPROTECTED (%d)" % len(unprotected))
        for w, t in unprotected[:12]:
            print("  %-24s %s" % (str(w)[:24], t))
        print("  A resource created without a backup policy is invisible until it is needed.")
        findings += 1

    if m365:
        print("\nMICROSOFT 365 WORKLOADS PRESENT (%d)" % len(m365))
        for w in m365[:8]:
            print("  %s" % w)
        print("  Azure Backup does not cover these. Retention policies, litigation hold and")
        print("  recycle bins are retention controls: they protect against user deletion")
        print("  inside a window and not against a malicious administrator, a compromised")
        print("  tenant, or a point-in-time restore months back. Decide explicitly whether")
        print("  that gap needs a third-party product - the failure here is not making the")
        print("  decision, because assuming the vault covers the tenant is very common.")
        findings += 1

    print("\nFinally: Azure Backup reports JOBS, not recoverability. A green dashboard says the")
    print("job ran. Only a restore says the data comes back.")
    return 1 if findings else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

## Lab

**Objective:** Configure a vault properly and demonstrate the boundary of what Azure Backup covers.

### Steps

1. Create a Recovery Services vault and read its default soft delete and immutability state.
2. Protect a virtual machine and confirm a recovery point is created.
3. Delete the backup item and observe soft delete retaining the data.
4. Enable immutability without locking, then attempt to reduce retention.
5. Lock immutability and repeat the attempt, recording the difference.
6. Attempt to enable cross-region restore and check whether existing recovery points are covered.
7. Move the protected VM to another subscription and check whether protection follows.
8. Attempt to configure backup for an Exchange Online mailbox through the vault.
9. Record what the vault does and does not offer for Microsoft 365.
10. Perform an actual restore and compare the outcome with the job success report.

### Validation

Soft delete retains a deleted backup item and immutability locking prevents retention reduction.,Cross-region restore is shown not to apply retrospectively to existing recovery points.,Protection does not follow the VM across subscriptions.,Microsoft 365 workloads are demonstrably outside the vault scope.

## Operational automation

## Automating backup assurance

**Report failures by workload rather than an aggregate success rate.** A 98% success rate that always fails the same database is a total failure for that database, and the aggregate hides it permanently.

**Reconcile the resource inventory against protected items.** A virtual machine created without a backup policy is invisible until a restore is needed, and nothing in the vault reports its absence.

**Alert on soft delete disabled or immutability unlocked.** Both are the controls that survive an attacker with subscription rights, and both are frequently left at whatever the default happened to be.

**Restore-test on a schedule.** Azure Backup reports jobs; a job is not a recovery, and the two are different claims about the same data.

## Troubleshooting

### Scenario 1: Backups were deleted before a ransomware event

**Likely cause:** Soft delete was disabled, so an attacker with subscription rights could permanently remove recovery points

**Resolution:** Enable soft delete and lock immutability; unlocked immutability can still be disabled by the adversary you are defending against

### Scenario 2: Cross-region restore was unavailable during a regional outage

**Likely cause:** It must be enabled on the vault before it is needed and does not apply retrospectively to existing recovery points

**Resolution:** Enable it at vault creation; the vault itself cannot be moved, so this is a design-time decision

### Scenario 3: A virtual machine had no recovery points after being moved

**Likely cause:** Backup protection does not follow a workload across subscriptions, and the recovery points stay in the original vault

**Resolution:** Re-protect after any move and treat subscription migration as a backup event

### Scenario 4: A Microsoft 365 mailbox could not be restored to a point in time

**Likely cause:** Azure Backup does not cover Microsoft 365; retention and litigation hold are retention controls rather than backup

**Resolution:** Decide explicitly whether the gap needs a third-party product — the common failure is assuming the vault covers the tenant

### Scenario 5: Extending a retention policy did not protect older recovery points

**Likely cause:** Retention changes apply to new recovery points rather than retrospectively

**Resolution:** Set retention deliberately at policy creation, since it cannot be applied backwards

### Scenario 6: Backup cost was far higher than the instance count suggested

**Likely cause:** Cost is dominated by retention period and data change rate rather than by protected instance count

**Resolution:** Model retention against churn; a long-retention policy on a high-churn database is the line item that surprises people

## Interview questions

### 1. What are the two vault settings that matter most?

Soft delete and immutability, and neither is usually set deliberately. Soft delete retains deleted backup data for a period during which it cannot be permanently removed, and it exists specifically to break the standard ransomware sequence — an attacker with subscription rights deletes the backups and then encrypts the estate. Immutable vaults go further: once enabled and locked, retention cannot be reduced and backups cannot be deleted early by anyone at all, including a subscription owner. Locking is irreversible, which is the entire point and also why it warrants a decision rather than a default. The state I would look for is immutability enabled but unlocked, because that is a control the adversary you are worried about can still switch off, while looking green on a report.

### 2. What does Azure Backup not cover?

Microsoft 365, and this is the gap most often missed entirely. Exchange Online, SharePoint, OneDrive and Teams data is not protected by a Recovery Services vault at all. What Microsoft 365 has instead is retention policies, litigation hold and recycle bins — and those are retention controls rather than backup. They protect against a user deleting something inside a window. They do not protect against a malicious administrator, a compromised tenant, or a requirement to restore a mailbox to a point in time several months ago. Whether that gap needs filling with a third-party product is a legitimate decision that organisations reach differently, and the actual failure is not making the decision — assuming the vault covers the tenant because both are Microsoft.

### 3. What decisions at vault creation cannot be undone later?

Region and cross-region restore, mostly. A vault cannot be moved, so the region is fixed at creation and must sit with the workload. Cross-region restore has to be enabled before it is needed and cannot be applied retrospectively to recovery points that already exist — so enabling it during a regional outage does nothing for the data you already have. Retention is a subtler one: extending it applies to new recovery points rather than reaching backwards, which is not what people assume when they lengthen a policy after an audit finding. And protection does not follow a workload — a VM moved to another subscription simply loses it, with the recovery points left behind in the original vault.

### 4. How would you monitor it?

By workload rather than in aggregate, because an aggregate success rate is actively misleading here. Ninety-eight percent success sounds healthy and can mean the same database has failed every night for a month, which is a total failure for that database while looking like a rounding error on the dashboard. Beyond that, I would reconcile the resource inventory against protected items, because a virtual machine created without a backup policy is invisible — nothing in the vault reports the absence of something it was never told about. And restore-test on a schedule, because Azure Backup reports jobs and a job is not a recovery. Those are different claims about the same data, and only one of them is the one you need on the day.

## Certification alignment

- Azure Administrator Associate (AZ-104) — backup and recovery
- Azure Solutions Architect Expert (AZ-305) — business continuity design
- Microsoft 365 Administrator Expert (MS-102) — tenant data protection
- Azure Security Engineer (AZ-500) — protecting recovery data

## References

- Microsoft Learn: Recovery Services vault overview
- Microsoft Learn: soft delete and immutable vaults for Azure Backup
- Microsoft Learn: cross-region restore
- Microsoft 365: data retention, recycle bin and the backup distinction

## Suggested video search

Azure Backup Recovery Services vault soft delete immutable vault cross region restore Microsoft 365 backup gap retention policy MARS agent

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
