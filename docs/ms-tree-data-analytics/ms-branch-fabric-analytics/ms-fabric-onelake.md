---
id: 'ms-fabric-onelake'
title: 'Microsoft Fabric Unified Analytics OneLake and Data Governance'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Unified Analytics, OneLake and Semantic Models'
branch: 'Fabric and the Semantic Layer'
---

# Microsoft Fabric Unified Analytics OneLake and Data Governance

**Level:** Advanced
**Tree:** [Unified Analytics, OneLake and Semantic Models](../README.md)
**Branch:** [Fabric and the Semantic Layer](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Fabric and OneLake

Fabric bundles what used to be separate products — data engineering, data warehouse, real-time analytics, data science and Power BI — onto **one storage layer called OneLake**. Understanding what that unification does and does not remove is the whole architectural question.

## OneLake is the actual change

Every Fabric workload reads and writes **the same storage, in Delta Parquet, in one logical lake per tenant**. There is exactly one OneLake per tenant and it cannot be created twice, which is deliberate: the thing being eliminated is the copy.

In a classic estate the same table exists in a lake, again in a warehouse, and again in an import-mode semantic model. Each copy has its own refresh schedule, its own permissions and its own opportunity to disagree. **Most reconciliation work in analytics is caused by copies, not by transformation logic.**

**Shortcuts are the mechanism that avoids the copy.** A shortcut is a pointer to data in another OneLake location, in ADLS Gen2, or in S3 — the data is read in place. That is genuinely different from a pipeline that moves bytes, and it changes the failure mode: there is no stale copy, but there is now a live dependency on a store you may not control.

## Workspaces and capacity are separate concerns, and get conflated

A **workspace** is the unit of permission and organisation. A **capacity** is the unit of compute you pay for. Several workspaces run on one capacity, and this is where estates get into trouble.

**All workloads on a capacity compete for the same compute.** A data engineering job and an executive report on one capacity means the report is slow while the job runs. Capacity is not a licence tier — it is a shared resource that needs the same thinking as any other.

**Throttling is smoothed rather than immediate.** Fabric spreads bursts over time, so exceeding capacity degrades gradually rather than failing cleanly. That is friendlier and much harder to diagnose: the symptom is *everything is slightly slow* with no error anywhere.

## Where governance actually sits

**Sensitivity labels flow through** — a label on the source propagates to a downstream report and to exported files. This is the strongest governance feature in the platform and it only works if labels exist on the source in the first place.

**Lineage is computed rather than declared**, which means it is accurate for anything done inside Fabric and blind to anything done outside it. A transformation performed in an external tool is a gap in the lineage graph, and nothing marks it as a gap.

**Domains group workspaces by business area** so ownership is expressible above workspace level. Without them, a tenant of two hundred workspaces has no navigable structure.

## The failure modes worth knowing before you commit

**Treating it as a migration target rather than an architecture.** Lifting an existing warehouse into Fabric without changing the copy topology reproduces every reconciliation problem inside a new bill.

**One capacity for everything**, because it is simpler to buy, followed by an unexplainable performance complaint.

**Assuming OneLake removes the need for modelling.** It removes copies; it does not decide grain, conformed dimensions, or what a customer is.

## Architecture and flow

```mermaid
flowchart TD
    F["Fabric bundles previously separate products"] --> F1["Data engineering · warehouse · real-time · science · Power BI"]
    F1 --> F2["Onto ONE storage layer: OneLake"]
    O["OneLake is the actual change"] --> O1["Every workload reads and writes the SAME storage"]
    O1 --> O2["Delta Parquet · one logical lake per tenant"]
    O2 --> O3["Exactly one per tenant - cannot be created twice"]
    O3 --> O4["Deliberate: the thing eliminated is THE COPY"]
    C["Classic estate: the same table three times"] --> C1["In the lake"]
    C --> C2["Again in the warehouse"]
    C --> C3["Again in an import-mode model"]
    C1 --> C4["Each copy: own refresh, own permissions"]
    C2 --> C4
    C3 --> C4
    C4 --> C5["Own opportunity to DISAGREE"]
    C5 --> C6["Most reconciliation work is caused by copies"]
    C6 --> C7["...not by transformation logic"]
    S["SHORTCUTS avoid the copy"] --> S1["A pointer to another OneLake path, ADLS Gen2 or S3"]
    S1 --> S2["Data is read IN PLACE"]
    S2 --> S3["Different from a pipeline that moves bytes"]
    S3 --> S4["No stale copy"]
    S3 --> S5["But a LIVE DEPENDENCY on a store you may not control"]
    W{"Workspace vs capacity - routinely conflated"} --> W1["WORKSPACE = unit of permission and organisation"]
    W --> W2["CAPACITY = unit of compute you pay for"]
    W2 --> W3["Several workspaces share one capacity"]
    W3 --> W4["ALL workloads compete for the same compute"]
    W4 --> W5["Engineering job + exec report on one capacity"]
    W5 --> W6["= the report is slow while the job runs"]
    W4 --> W7["Capacity is not a licence tier - it is a shared resource"]
    T["Throttling is SMOOTHED, not immediate"] --> T1["Fabric spreads bursts over time"]
    T1 --> T2["Exceeding capacity degrades gradually"]
    T2 --> T3["Friendlier - and much harder to diagnose"]
    T3 --> T4["Symptom: everything slightly slow, no error anywhere"]
    G["Where governance sits"] --> G1["SENSITIVITY LABELS FLOW THROUGH"]
    G1 --> G2["Source label propagates to report and to exports"]
    G2 --> G3["Strongest governance feature here"]
    G3 --> G4["Only works if labels exist on the source"]
    G --> G5["LINEAGE IS COMPUTED, not declared"]
    G5 --> G6["Accurate inside Fabric, blind outside it"]
    G6 --> G7["An external transformation is a gap"]
    G7 --> G8["...and nothing marks it as a gap"]
    G --> G9["DOMAINS group workspaces by business area"]
    G9 --> G10["Without them, 200 workspaces have no structure"]
    X["Failure modes"] --> X1["Treating it as a MIGRATION TARGET, not an architecture"]
    X1 --> X2["Lifting a warehouse without changing copy topology"]
    X2 --> X3["Reproduces every reconciliation problem inside a new bill"]
    X --> X4["One capacity for everything - simpler to buy"]
    X4 --> X5["Then an unexplainable performance complaint"]
    X --> X6["Assuming OneLake removes the need for MODELLING"]
    X6 --> X7["It removes copies"]
    X7 --> X8["It does not decide grain, conformed dimensions, or what a customer is"]
```

## Commands

### Command 1

Obtain a token for the Fabric REST API, which is how capacity and workspace state is read outside the portal

```text
az account get-access-token --resource https://api.fabric.microsoft.com --query accessToken -o tsv
```

### Command 2

List workspaces with the capacity each runs on, which is the mapping that explains contention

```text
curl -sS -H "Authorization: Bearer $TOKEN" https://api.fabric.microsoft.com/v1/workspaces | jq -r ".value[] | [.id,.displayName,.capacityId] | @tsv"
```

### Command 3

Inventory item types in a workspace to see whether one workspace is mixing engineering and reporting workloads

```text
curl -sS -H "Authorization: Bearer $TOKEN" https://api.fabric.microsoft.com/v1/workspaces/$WS/items | jq -r ".value[] | [.type,.displayName] | @tsv" | sort | uniq -c
```

### Command 4

List Fabric capacities in the subscription, since capacity is the paid resource that workspaces compete for

```text
az capacity reservation list --resource-group <rg> -o table 2>/dev/null; az resource list --resource-type Microsoft.Fabric/capacities -o table
```

### Command 5

List lakehouses, the OneLake-backed stores that shortcuts point into

```text
curl -sS -H "Authorization: Bearer $TOKEN" "https://api.fabric.microsoft.com/v1/workspaces/$WS/items?type=Lakehouse" | jq -r ".value[].displayName"
```

### Command 6

Browse OneLake through the ADLS Gen2 endpoint, which is how a shortcut target is verified to exist

```text
az storage fs file list --file-system $WS --account-name onelake --auth-mode login --path Files 2>/dev/null | head
```

### Command 7

Poll a tenant scan, the mechanism that produces lineage and label state across the estate

```text
curl -sS -H "Authorization: Bearer $TOKEN" https://api.powerbi.com/v1.0/myorg/admin/workspaces/scanStatus/$SCAN | jq ".status"
```

## Automation scripts

### audit-fabric-capacity-contention.py

```python
#!/usr/bin/env python3
"""Finds Fabric capacities where incompatible workloads share compute, which is the cause of
the complaint 'reports are slow and nobody changed anything'.

A WORKSPACE is the unit of permission. A CAPACITY is the unit of compute you pay for. Several
workspaces run on one capacity and every workload on it competes for the same compute, so a
data engineering job and an executive report on the same capacity means the report is slow
while the job runs.

What makes this hard to diagnose is that Fabric SMOOTHS throttling - it spreads bursts over
time rather than rejecting work. Exceeding capacity therefore degrades gradually instead of
failing cleanly, so the symptom is 'everything is slightly slow' with no error anywhere and no
obvious event to correlate against.

Input CSV, one row per workspace:
    workspace,capacity,workload_class,peak_cu,business_critical
    finance-reports,cap-prod,report,12,yes
    ingest-nightly,cap-prod,engineering,180,no

workload_class: report | engineering | science | realtime | mixed

Usage:
    python3 audit-fabric-capacity-contention.py workspaces.csv --capacity-cu 256
"""
import argparse
import csv
import sys
from collections import defaultdict

BURSTY = {"engineering", "science", "realtime"}
INTERACTIVE = {"report"}


def truthy(v):
    return (v or "").strip().lower() in ("yes", "y", "true", "1")


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("csvfile")
    ap.add_argument("--capacity-cu", type=float, required=True,
                    help="capacity units available per capacity")
    args = ap.parse_args()

    try:
        with open(args.csvfile, newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no workspaces listed", file=sys.stderr)
        return 1

    caps = defaultdict(list)
    for r in rows:
        caps[(r.get("capacity") or "?").strip()].append(r)

    findings = 0
    for cap, members in sorted(caps.items()):
        total = 0.0
        classes = set()
        critical_interactive = []
        for m in members:
            try:
                cu = float(m.get("peak_cu") or 0)
            except ValueError:
                cu = 0.0
            total += cu
            cls = (m.get("workload_class") or "mixed").strip().lower()
            classes.add(cls)
            if cls in INTERACTIVE and truthy(m.get("business_critical")):
                critical_interactive.append(m.get("workspace"))

        pct = total / args.capacity_cu * 100 if args.capacity_cu else 0
        print("\n%s  %d workspace(s)  peak %.0f CU of %.0f (%.0f%%)"
              % (cap, len(members), total, args.capacity_cu, pct))
        for m in members:
            print("    %-24s %-12s %6s CU%s"
                  % ((m.get("workspace") or "?")[:24],
                     (m.get("workload_class") or "?"),
                     m.get("peak_cu") or "?",
                     "  [business critical]" if truthy(m.get("business_critical")) else ""))

        if classes & BURSTY and critical_interactive:
            print("    CONTENTION: bursty workloads (%s) share this capacity with business-"
                  % ", ".join(sorted(classes & BURSTY)))
            print("    critical interactive reporting: %s" % ", ".join(critical_interactive))
            print("    Every workload here competes for the same compute. Separate capacities,")
            print("    or schedule the bursty work outside reporting hours - those are the only")
            print("    two levers, and buying a bigger single capacity only raises the ceiling.")
            findings += 1

        if pct > 100:
            print("    OVER CAPACITY at peak (%.0f%%). Fabric SMOOTHS rather than rejecting, so" % pct)
            print("    this will not error - it will spread the overage and everything on the")
            print("    capacity gets slightly slower. That is why nobody can point at an event.")
            findings += 1
        elif pct > 80:
            print("    %.0f%% of capacity at peak - little headroom before smoothing starts." % pct)

    print("\nONE CAPACITY FOR EVERYTHING is the default mistake, because it is simpler to buy.")
    print("The bill is smaller and the failure is unattributable, which is a bad trade.")
    return 1 if findings else 0


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Demonstrate that OneLake shortcuts remove copies rather than moving data, and that capacity is a shared resource whose contention is smoothed rather than reported.

### Steps

1. Create a lakehouse and load a Delta table into OneLake.
2. Create a shortcut from a second workspace to that table and query it.
3. Modify the source table and re-query through the shortcut without any refresh.
4. Compare against a copy made by a pipeline, and change the source again.
5. Record which view is stale and which is not.
6. Place a data engineering workload and a reporting workload on one capacity.
7. Run the engineering job while measuring report render time.
8. Move the reporting workload to a separate capacity and repeat the measurement.
9. Apply a sensitivity label at the source and follow it into a report and an export.
10. Perform a transformation in an external tool and inspect the lineage view for the gap.

### Validation

The shortcut reflects the source change immediately; the pipeline copy does not.,Report render time is measurably worse while sharing a capacity with the engineering job.,The sensitivity label appears on the downstream report and on the exported file.,The externally-performed transformation is absent from lineage, and nothing flags it as missing.

## Operational automation

## Automating a Fabric estate

**Map workspaces to capacities on a schedule and alert on mixed workload classes.** Contention is invisible in any single workspace view — it is only visible in the mapping.

**Track capacity utilisation against the smoothing window, not instantaneously.** Because throttling is spread over time, an instantaneous reading looks healthy while the estate is degrading.

**Scan the tenant for unlabelled sources.** Label propagation is the strongest governance feature available and it delivers nothing where the source carries no label.

**Diff lineage against known external processing.** Lineage is computed from what happens inside Fabric, so anything done outside is silently absent rather than reported as unknown.

## Troubleshooting

### Scenario 1: Reports are slow and no change was deployed

**Likely cause:** A bursty engineering or science workload shares a capacity with interactive reporting

**Resolution:** Map workspaces to capacities and separate the classes, or schedule bursty work outside reporting hours

### Scenario 2: Capacity metrics look fine yet users report slowness

**Likely cause:** Fabric smooths bursts over time, so an overage degrades gradually rather than failing and instantaneous readings miss it

**Resolution:** Measure against the smoothing window and look at sustained utilisation rather than peaks

### Scenario 3: A downstream report shows data the source no longer contains

**Likely cause:** The data was copied by a pipeline rather than referenced by a shortcut, so it has its own refresh lifecycle

**Resolution:** Replace the copy with a shortcut where the source is authoritative; the reconciliation problem is caused by the copy

### Scenario 4: A shortcut broke without any change in Fabric

**Likely cause:** It points at an external store — ADLS Gen2 or S3 — whose permissions or path changed

**Resolution:** Treat a shortcut as a live dependency on a system you may not control and monitor it as one

### Scenario 5: Sensitivity labels are absent on exported files

**Likely cause:** The source item carries no label, so there is nothing to propagate

**Resolution:** Label at the source; propagation cannot create a classification that was never applied

### Scenario 6: Lineage shows an unexplained break between two datasets

**Likely cause:** A transformation was performed outside Fabric, and computed lineage cannot see it

**Resolution:** Bring the step inside Fabric or document the external hop, since nothing marks the gap as a gap

## Interview questions

### 1. What does OneLake actually change?

It removes the copies. In a classic analytics estate the same table exists in a lake, again in a warehouse, and again in an import-mode semantic model — and each copy has its own refresh schedule, its own permissions and its own opportunity to disagree with the others. In my experience most reconciliation work in analytics is caused by copies rather than by transformation logic, so eliminating them addresses the actual cost. OneLake gives every Fabric workload one storage layer in Delta Parquet, one logical lake per tenant, and it deliberately cannot be created twice. Shortcuts are the mechanism: a pointer to data in another OneLake path, in ADLS Gen2 or in S3, read in place. The trade is that you swap a stale copy for a live dependency on a store you may not control, which is a better problem but not a free one.

### 2. How do workspaces and capacities differ, and why does it matter?

A workspace is the unit of permission and organisation; a capacity is the unit of compute you pay for. Several workspaces run on one capacity, and every workload on that capacity competes for the same compute — so a data engineering job and an executive report sharing a capacity means the report is slow while the job runs. The mistake I see repeatedly is treating capacity as a licence tier rather than as a shared resource that needs the same thinking as any other shared resource. It is compounded by buying one capacity for everything because that is simpler to procure, and the result is a performance complaint nobody can attribute to a cause. Separating classes, or scheduling bursty work outside reporting hours, are really the only two levers — a bigger single capacity just raises the ceiling.

### 3. Why is Fabric throttling hard to diagnose?

Because it is smoothed rather than immediate. Fabric spreads bursts over time instead of rejecting work, so exceeding capacity degrades gradually rather than failing cleanly. That is friendlier behaviour and considerably harder to troubleshoot: the symptom is that everything is slightly slow, there is no error anywhere, and there is no discrete event to correlate against. It also means an instantaneous capacity reading can look healthy while the estate is degrading, so you have to measure sustained utilisation against the smoothing window rather than peaks. It is a good example of a system being designed for graceful degradation and the graceful part making the diagnosis harder.

### 4. Where does governance actually sit in Fabric?

Three mechanisms, with different reliability. Sensitivity labels flow through — a label on a source propagates to the downstream report and to exported files — and that is the strongest governance feature in the platform, with the caveat that it delivers nothing where the source carries no label, so the labelling discipline is the control rather than the propagation. Lineage is computed rather than declared, which makes it accurate for anything done inside Fabric and completely blind to anything done outside; an external transformation is a gap in the lineage graph and nothing marks it as a gap, which is worse than an obvious hole. And domains group workspaces by business area so ownership is expressible above workspace level — without them a tenant with two hundred workspaces has no navigable structure at all.

## Certification alignment

- Microsoft DP-600 — Fabric Analytics Engineer Associate
- Microsoft DP-700 — Fabric Data Engineer Associate
- Microsoft PL-300 — Power BI Data Analyst Associate
- Microsoft SC-401 — Information Security Administrator (sensitivity labels)

## References

- Microsoft Learn: OneLake and shortcuts
- Microsoft Learn: Fabric capacity and smoothing behaviour
- Microsoft Purview: sensitivity label propagation in Fabric
- Delta Lake protocol specification

## Suggested video search

Microsoft Fabric OneLake shortcuts Delta Parquet capacity units smoothing throttling workspace domains sensitivity labels lineage medallion architecture

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
