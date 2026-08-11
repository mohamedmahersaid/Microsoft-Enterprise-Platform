---
id: 'ms-site-recovery'
title: 'Azure Site Recovery Replication Failover Plans and Recovery Testing'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'SQL Recovery Models, Azure Backup and Site Recovery'
branch: 'Recovery Models, Vaults and Replication'
---

# Azure Site Recovery Replication Failover Plans and Recovery Testing

**Level:** Advanced
**Tree:** [SQL Recovery Models, Azure Backup and Site Recovery](../README.md)
**Branch:** [Recovery Models, Vaults and Replication](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Azure Site Recovery, Failover and Test Failover

Site Recovery replicates a machine and orchestrates bringing it up elsewhere. The distinction that decides whether it works is between **replication**, which is continuous and automatic, and **failover**, which is a decision someone makes.

A replication relationship is not a recovery plan. It is the prerequisite for one.

## The three points that define what you get

**Crash-consistent** recovery points are taken every few minutes and represent the disk as if power was pulled. Most systems boot from one; databases may need recovery on start.

**App-consistent** points quiesce the application through VSS, so the workload comes up clean. They are taken less frequently and are the ones that matter for a database.

**The retention window** determines how far back you can go — which matters for ransomware, where the most recent point may already be encrypted.

The design consequence: **a short retention window is fine for hardware failure and useless for a corruption event you discover days later.**

## The recovery plan is the actual deliverable

A plan groups machines and orders them, which is what turns a set of replicating VMs into a recoverable service. Domain controllers first, then databases, then application tiers, then web.

What makes it a plan rather than a list:

**Scripts and manual actions between groups.** A runbook that reconfigures a connection string, or a pause for someone to confirm before the next tier starts.

**The dependency order actually reflecting reality.** Most plans are built from the architecture diagram rather than from observed startup dependencies, and the diagram is usually wrong about ordering.

## Test failover is the whole value and it is nearly free

Test failover brings the machines up in an **isolated network** without stopping replication or affecting production. That is a genuinely unusual property — you can exercise the real recovery, on the real data, with no impact.

An organisation not running test failovers has bought replication and no assurance whatsoever. **The recovery time objective is a claim until a test measures it**, and the measured time is nearly always longer than the documented one because the plan omits the manual steps.

The test also surfaces what nothing else does: an application that fails to start because its licence is bound to a MAC address, a connection string pointing at an IP that does not exist in the recovery network, a certificate that is not present.

## What breaks at real failover

**Network is the answer most of the time.** IP addresses change unless you plan for them, DNS must be updated, and the routing to the recovery network must exist and be tested.

**Identity.** If the domain controllers are not in the plan or not first, everything else fails to authenticate.

**Failback is a separate exercise** with its own replication direction, and it is planned far less often than failover.

**Capacity in the target region is not reserved** unless you reserve it, which means a regional event affecting many customers is exactly when capacity is scarce.

## Architecture and flow

```mermaid
flowchart TD
    S["Site Recovery replicates and orchestrates"] --> S1["REPLICATION is continuous and automatic"]
    S --> S2["FAILOVER is a decision someone makes"]
    S2 --> S3["A replication relationship is NOT a recovery plan"]
    S3 --> S4["It is the prerequisite for one"]
    P{"Three points define what you get"} --> P1["CRASH-CONSISTENT - every few minutes"]
    P1 --> P1a["The disk as if power was pulled"]
    P1a --> P1b["Most boot; databases may recover on start"]
    P --> P2["APP-CONSISTENT - quiesced via VSS"]
    P2 --> P2a["Workload comes up clean · taken less often"]
    P2a --> P2b["The ones that matter for a database"]
    P --> P3["RETENTION WINDOW - how far back you can go"]
    P3 --> P3a["Matters for ransomware"]
    P3a --> P3b["The most recent point may already be encrypted"]
    P3b --> P4["Short window: fine for hardware failure"]
    P4 --> P5["Useless for corruption discovered days later"]
    R["THE RECOVERY PLAN is the deliverable"] --> R1["Groups machines and ORDERS them"]
    R1 --> R2["DCs first · then databases · then app · then web"]
    R --> R3["What makes it a plan not a list"]
    R3 --> R4["Scripts and manual actions BETWEEN groups"]
    R4 --> R4a["Reconfigure a connection string · pause for confirmation"]
    R3 --> R5["Order reflecting REALITY"]
    R5 --> R6["Most plans are built from the architecture diagram"]
    R6 --> R7["...which is usually wrong about startup ordering"]
    T["TEST FAILOVER is the whole value"] --> T1["Isolated network · replication continues · production unaffected"]
    T1 --> T2["Exercise the real recovery on real data with no impact"]
    T --> T3["No test failovers = replication with NO assurance"]
    T3 --> T4["RTO is a claim until a test measures it"]
    T4 --> T5["Measured is nearly always longer than documented"]
    T5 --> T6["Because the plan omits the manual steps"]
    T --> T7["Surfaces what nothing else does"]
    T7 --> T8["Licence bound to a MAC · connection string to a dead IP"]
    T7 --> T9["A certificate that is not present"]
    B["What breaks at real failover"] --> B1["NETWORK, most of the time"]
    B1 --> B2["IPs change · DNS must update · routing must exist"]
    B --> B3["IDENTITY - DCs not in the plan or not first"]
    B3 --> B4["Everything else fails to authenticate"]
    B --> B5["FAILBACK is a separate exercise"]
    B5 --> B6["Own replication direction, planned far less often"]
    B --> B7["Target capacity is NOT reserved unless you reserve it"]
    B7 --> B8["A regional event is exactly when capacity is scarce"]
```

## Commands

### Command 1

Locate the vault holding the replication configuration

```text
az site-recovery vault list --query "[].{name:name,rg:resourceGroup,location:location}" --output table 2>/dev/null || az backup vault list --output table
```

### Command 2

Read the retention window, which determines how far back you can recover after a corruption event

```text
az site-recovery replication-policy list --vault-name rsv-dr --resource-group rg-dr --query "[].{name:name,rpo:properties.providerSpecificDetails.recoveryPointThresholdInMinutes,retention:properties.providerSpecificDetails.recoveryPointHistory}" --output table
```

### Command 3

Check replication health per item, since a lagging item is a silent gap in the plan

```text
az site-recovery protected-item list --vault-name rsv-dr --resource-group rg-dr --fabric-name F --protection-container-name C --query "[].{item:name,health:properties.replicationHealth,rpo:properties.providerSpecificDetails.lastRpoCalculatedTime}" --output table
```

### Command 4

List recovery plans and their group count, which is what turns replicating VMs into a recoverable service

```text
az site-recovery recovery-plan list --vault-name rsv-dr --resource-group rg-dr --query "[].{name:name,groups:length(properties.groups)}" --output table
```

### Command 5

Inspect group ordering and the actions between groups, which is what distinguishes a plan from a list

```text
az site-recovery recovery-plan show --name rp-prod --vault-name rsv-dr --resource-group rg-dr --query "properties.groups[].{type:groupType,items:length(replicationProtectedItems),actions:length(startGroupActions)}"
```

### Command 6

Run a test failover into an isolated network without stopping replication or affecting production

```text
az site-recovery recovery-plan test-failover --name rp-prod --vault-name rsv-dr --resource-group rg-dr --network-id NETID --direction PrimaryToRecovery
```

### Command 7

Read test failover duration, which is the measured recovery time rather than the documented objective

```text
az site-recovery job list --vault-name rsv-dr --resource-group rg-dr --query "[?contains(properties.scenarioName,'TestFailover')].{name:properties.friendlyName,state:properties.state,start:properties.startTime,end:properties.endTime}" --output table
```

## Automation scripts

### assess-dr-readiness.py

```python
#!/usr/bin/env python3
"""Assesses disaster recovery readiness on the distinction that decides whether it works: a
replication relationship is not a recovery plan, it is the prerequisite for one.

Replication is continuous and automatic. Failover is a decision someone makes, and what
makes it succeed is the plan - grouped machines in an order that reflects reality, with the
scripts and manual actions between groups that the architecture diagram never shows.

TEST FAILOVER is the whole value and it is nearly free: machines come up in an isolated
network without stopping replication or affecting production, so you can exercise the real
recovery on the real data with no impact. An organisation not running them has bought
replication and no assurance. The recovery time objective is a CLAIM until a test measures
it, and the measured time is nearly always longer than the documented one because the plan
omits the manual steps.

Input CSV:
    plan,items,groups,has_dc_group,dc_group_first,scripts,last_test,measured_rto_min,stated_rto_min,retention_hours
    rp-payments,18,4,yes,yes,3,2026-05-12,220,120,72

Usage:
    python3 assess-dr-readiness.py plans.csv --today 2026-08-05
"""
import argparse
import csv
import sys
from datetime import datetime


def truthy(v):
    return (v or "").strip().lower() in ("yes", "y", "true", "1")


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("csvfile")
    ap.add_argument("--today", required=True, help="YYYY-MM-DD, passed in explicitly")
    ap.add_argument("--max-test-age-days", type=int, default=180)
    args = ap.parse_args()

    try:
        today = datetime.strptime(args.today, "%Y-%m-%d").date()
    except ValueError:
        print("error: --today must be YYYY-MM-DD", file=sys.stderr)
        return 1
    try:
        with open(args.csvfile, newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no recovery plans listed", file=sys.stderr)
        return 1

    findings = 0

    for r in rows:
        plan = (r.get("plan") or "?").strip()
        try:
            items = int(r.get("items") or 0)
            groups = int(r.get("groups") or 0)
            scripts = int(r.get("scripts") or 0)
            measured = int(r.get("measured_rto_min") or 0)
            stated = int(r.get("stated_rto_min") or 0)
            retention = int(r.get("retention_hours") or 0)
        except ValueError:
            print("error: non-numeric value for %r" % plan, file=sys.stderr)
            return 1

        print("%s  items=%d groups=%d" % (plan, items, groups))

        if groups <= 1:
            print("    SINGLE GROUP - this is a list, not a plan. Everything starts at once,")
            print("    so anything with a startup dependency fails and has to be restarted")
            print("    manually during the incident.")
            findings += 1

        if not truthy(r.get("has_dc_group")):
            print("    NO DOMAIN CONTROLLER IN THE PLAN. Everything else will fail to")
            print("    authenticate. This is the most consequential omission available.")
            findings += 1
        elif not truthy(r.get("dc_group_first")):
            print("    Domain controllers are not in the first group. They must come up before")
            print("    anything that authenticates against them.")
            findings += 1

        if scripts == 0:
            print("    NO SCRIPTS OR MANUAL ACTIONS between groups. Either this service genuinely")
            print("    needs none - rare - or the reconfiguration steps live in someone's head")
            print("    and will be improvised under pressure.")
            findings += 1

        last_test = (r.get("last_test") or "").strip()
        if not last_test:
            print("    NEVER TEST-FAILED-OVER. Test failover runs in an isolated network without")
            print("    stopping replication or affecting production - it is nearly free, and")
            print("    without it you have replication and no assurance whatsoever.")
            findings += 1
        else:
            try:
                d = datetime.strptime(last_test, "%Y-%m-%d").date()
                age = (today - d).days
                print("    last test failover: %s (%d days ago)" % (last_test, age))
                if age > args.max_test_age_days:
                    print("    OLDER THAN %d DAYS. The estate has changed since." % args.max_test_age_days)
                    findings += 1
            except ValueError:
                print("    last_test is not a parseable date")
                findings += 1

        if measured and stated:
            print("    RTO stated %d min, measured %d min" % (stated, measured))
            if measured > stated:
                print("    MEASURED EXCEEDS STATED by %d minutes. The stated objective is what"
                      % (measured - stated))
                print("    the business was told; the measured time is what will happen. This gap")
                print("    is normal and it is nearly always the manual steps the plan omits.")
                findings += 1
        elif stated and not measured:
            print("    RTO stated %d min and never measured. Until a test measures it, the" % stated)
            print("    objective is a claim rather than a capability.")
            findings += 1

        if retention:
            print("    retention window: %d hours" % retention)
            if retention < 72:
                print("    A short window is fine for hardware failure and useless for a")
                print("    corruption or ransomware event discovered days later, where the most")
                print("    recent recovery point may already be encrypted.")
                findings += 1
        print()

    print("ALSO CONFIRM - none of this appears in a replication health dashboard:")
    print("  NETWORK. IP addresses change unless planned for, DNS must be updated, and routing")
    print("  to the recovery network must exist and have been tested. Network is the answer")
    print("  most of the time when a real failover goes wrong.")
    print("  FAILBACK. A separate exercise with its own replication direction, and planned far")
    print("  less often than failover.")
    print("  CAPACITY. Target region capacity is not reserved unless you reserve it - and a")
    print("  regional event affecting many customers is precisely when it is scarce.")
    return 1 if findings else 0


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Run a real test failover, measure the recovery time, and demonstrate that the measured time differs from the documented objective.

### Steps

1. Enable replication for a small multi-tier application and confirm replication health.
2. Read the replication policy retention window and state what event it does and does not cover.
3. Build a recovery plan with the tiers in separate groups.
4. Place domain controllers in the first group and justify the ordering.
5. Run a test failover into an isolated network and time it from start to service available.
6. Compare the measured time against the documented recovery time objective.
7. Identify every manual step that was needed and was not in the plan.
8. Check whether any application failed to start, and attribute the cause.
9. Add the missing steps as scripts or manual actions between groups and retest.
10. Confirm production replication was unaffected throughout.

### Validation

The measured recovery time is recorded and compared against the stated objective.,At least one manual step missing from the plan is identified by the test.,Production replication is shown to continue unaffected during the test.,The retention window is correctly related to the class of event it can recover from.

## Operational automation

## Automating DR assurance

**Schedule test failovers rather than leaving them to be arranged.** They run in an isolated network without affecting production, so the only reason they do not happen is that nobody scheduled them — and an untested plan is replication with no assurance.

**Record measured recovery time from every test and report it against the stated objective.** The stated objective is what the business was told; the measured time is what will happen, and the gap is nearly always the manual steps.

**Alert on replication health per item, not per vault.** A single lagging machine is a silent hole in a plan that reports healthy.

**Reconcile protected items against the recovery plan.** A replicating machine that appears in no plan will not be brought up, which is the specific failure that looks like success on a replication dashboard.

## Troubleshooting

### Scenario 1: Failover completed and nothing could authenticate

**Likely cause:** Domain controllers were not in the plan, or were not in the first group

**Resolution:** Place them first; identity has to come up before anything that authenticates against it, and this is the most consequential ordering error available

### Scenario 2: Applications came up and could not reach each other

**Likely cause:** IP addresses changed in the recovery network and connection strings or DNS were not updated

**Resolution:** Plan addressing and DNS explicitly; network is the answer most of the time when a real failover goes wrong

### Scenario 3: Recovery took far longer than the stated objective

**Likely cause:** The objective was documented and never measured, and the plan omits manual steps performed from memory

**Resolution:** Measure recovery time in a test failover; until a test measures it the objective is a claim rather than a capability

### Scenario 4: The most recent recovery point was already corrupted

**Likely cause:** The retention window is short, which suits hardware failure and not a corruption event discovered days later

**Resolution:** Size the retention window against the event classes it must cover, including ransomware

### Scenario 5: A licensed application refused to start after failover

**Likely cause:** The licence is bound to hardware identity that changed in the recovery environment

**Resolution:** Test failover surfaces exactly this class of problem, and nothing else does short of a real disaster

### Scenario 6: Failover succeeded and returning to primary was unplanned

**Likely cause:** Failback is a separate exercise with its own replication direction and is planned far less often

**Resolution:** Plan and test failback alongside failover; a one-way capability leaves you running in the recovery region indefinitely

## Interview questions

### 1. What is the difference between replication and a recovery plan?

Replication is continuous and automatic; failover is a decision someone makes, and what makes that decision succeed is the plan. A replication relationship on its own is not a recovery capability — it is the prerequisite for one. The plan groups machines and orders them: domain controllers first, then databases, then application tiers, then web. What actually makes it a plan rather than a list is what sits between the groups — the scripts that reconfigure a connection string, the manual pause for someone to confirm before the next tier starts. And the ordering has to reflect observed startup dependencies rather than the architecture diagram, because the diagram is usually wrong about ordering; it shows what talks to what, not what must be running first.

### 2. Why does test failover matter so much?

Because it is the only thing that converts a claim into a capability, and it is nearly free. Test failover brings the machines up in an isolated network without stopping replication and without affecting production, which is a genuinely unusual property — you get to exercise the real recovery, on the real data, at no risk. So an organisation not running them has bought replication and no assurance whatsoever. The specific value is that the recovery time objective is a claim until a test measures it, and the measured time is nearly always longer than the documented one because the plan omits the manual steps someone was performing from memory. It also surfaces things nothing else does: an application whose licence is bound to hardware identity, a connection string pointing at an IP that does not exist in the recovery network, a certificate that was never copied.

### 3. What actually breaks during a real failover?

Network, most of the time. IP addresses change unless you have planned for them, DNS has to be updated, and the routing into the recovery network has to exist and have been tested — none of which appears in a replication health dashboard. After that, identity: if domain controllers are not in the plan, or not in the first group, everything else comes up and fails to authenticate, and that failure looks like a dozen separate application problems rather than one cause. Two things that are planned much less often than they should be: failback, which is a separate exercise with its own replication direction, and target capacity, which is not reserved unless you reserve it — and a regional event affecting many customers is precisely the moment capacity becomes scarce.

### 4. How do you choose the retention window?

By the class of event you need to recover from, not by cost alone. Crash-consistent points are taken every few minutes and represent the disk as if power was pulled, which most systems boot from fine; app-consistent points quiesce the application so it comes up clean, and those are the ones that matter for a database. The retention window is separate from both and determines how far back you can go. A short window is entirely adequate for hardware failure, where you want the most recent point. It is useless for a corruption or ransomware event discovered days later, because by then the most recent recovery point may already contain the corruption. So the window is really a statement about which disasters you are prepared for, and it is worth making that statement explicitly rather than accepting a default.

## Certification alignment

- Azure Administrator Associate (AZ-104) — implement and manage Site Recovery
- Azure Solutions Architect Expert (AZ-305) — business continuity and disaster recovery
- Windows Server Hybrid Administrator (AZ-801) — disaster recovery
- ISACA CISA — business continuity testing

## References

- Microsoft Learn: Azure Site Recovery overview and replication policies
- Microsoft Learn: create and customise recovery plans
- Microsoft Learn: run a test failover
- Microsoft Learn: failback and reprotect

## Suggested video search

Azure Site Recovery replication policy crash consistent app consistent recovery plan test failover isolated network RTO measurement failback capacity reservation

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
