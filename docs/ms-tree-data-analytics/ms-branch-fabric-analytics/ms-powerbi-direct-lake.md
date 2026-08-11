---
id: 'ms-powerbi-direct-lake'
title: 'Power BI Semantic Models Direct Lake Mode and Capacity Planning'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Unified Analytics, OneLake and Semantic Models'
branch: 'Fabric and the Semantic Layer'
---

# Power BI Semantic Models Direct Lake Mode and Capacity Planning

**Level:** Advanced
**Tree:** [Unified Analytics, OneLake and Semantic Models](../README.md)
**Branch:** [Fabric and the Semantic Layer](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Semantic Models and Direct Lake

The semantic model is where analytics performance and cost are actually decided. Teams tune the warehouse and then serve reports from a model whose grain is wrong, and the warehouse was never the constraint.

## Three storage modes, and the trade each makes

**Import** loads a compressed copy into memory. Fastest to query, and it is a copy — so it has a refresh window, a memory footprint, and staleness between refreshes.

**DirectQuery** issues a query to the source per interaction. Always current, and every visual becomes a query against a source that may not be tuned for interactive concurrency. The usual failure is not that it is slow; it is that ten users make it slow for everyone.

**Direct Lake** reads Delta Parquet from OneLake directly into the engine, with **no import and no per-query round trip to a SQL endpoint**. It is the mode that only exists because of OneLake, and it is the reason Fabric changes the modelling conversation.

## What actually breaks Direct Lake

**Fallback to DirectQuery is silent.** When a model cannot be served in Direct Lake, it falls back rather than failing — and the report still works, just slower. Users report inconsistent performance and nothing errors.

Common fallback triggers: exceeding the capacity's row or memory guardrails, views the engine cannot read directly, and certain relationship or security constructs.

**Row-level security is the one to check first**, because a security predicate can force fallback and it is applied per user, so the model performs differently for different people. That is a genuinely confusing symptom — the same report, fast for the person who tested it and slow for the audience.

**The Delta table layout matters more than in any other mode.** Many small files force more work; a well-compacted table with sensible V-Order does not. The model is reading Parquet, so Parquet physics apply.

## Grain is still the decision that dominates

Direct Lake removes the import copy; it does not decide **what one row means**. A model at transaction grain serving a report that always aggregates to month is doing enormous work to produce a small answer, in every storage mode.

**A star schema still outperforms a flat wide table**, because the engine compresses and scans dimensions and facts differently. Teams arriving from a lake background frequently ship one wide table and conclude the platform is slow.

**Calculated columns materialise; measures do not.** A calculated column costs memory in every row forever, and the same logic in a measure costs compute only when asked for.

## Capacity planning is memory planning

The binding constraint is usually **memory per capacity, not CPU**. A model must fit, and eviction under pressure is what produces the intermittent slowness nobody can reproduce.

**Refresh is a separate spike from serving**, so a capacity sized for steady-state query load will throttle during refresh — and because throttling is smoothed, the effect appears as general slowness rather than as a refresh failure.

## Architecture and flow

```mermaid
flowchart TD
    S["The semantic model decides performance and cost"] --> S1["Teams tune the warehouse"]
    S1 --> S2["Then serve from a model whose grain is wrong"]
    S2 --> S3["The warehouse was never the constraint"]
    M{"Three storage modes"} --> I["IMPORT - compressed copy in memory"]
    I --> I1["Fastest to query"]
    I --> I2["It is a COPY: refresh window, memory, staleness"]
    M --> DQ["DIRECTQUERY - a query per interaction"]
    DQ --> DQ1["Always current"]
    DQ --> DQ2["Every visual is a query on the source"]
    DQ2 --> DQ3["Failure is not that it is slow"]
    DQ3 --> DQ4["It is that TEN USERS make it slow for everyone"]
    M --> DL["DIRECT LAKE - Delta Parquet straight into the engine"]
    DL --> DL1["No import, no per-query SQL round trip"]
    DL1 --> DL2["Exists only because of OneLake"]
    B["What breaks Direct Lake"] --> B1["FALLBACK TO DIRECTQUERY IS SILENT"]
    B1 --> B2["It falls back rather than failing"]
    B2 --> B3["Report still works - just slower"]
    B3 --> B4["Users report inconsistent performance, nothing errors"]
    B --> B5["Triggers: capacity guardrails · unreadable views · some relationships"]
    B --> B6["CHECK ROW-LEVEL SECURITY FIRST"]
    B6 --> B7["A security predicate can force fallback"]
    B7 --> B8["Applied PER USER"]
    B8 --> B9["Fast for the tester, slow for the audience"]
    B --> B10["Delta layout matters more than in any other mode"]
    B10 --> B11["Many small files force more work"]
    B11 --> B12["It is reading Parquet - Parquet physics apply"]
    G["GRAIN still dominates"] --> G1["Direct Lake removes the import copy"]
    G1 --> G2["It does not decide WHAT ONE ROW MEANS"]
    G2 --> G3["Transaction grain serving a monthly report"]
    G3 --> G4["= enormous work for a small answer, in every mode"]
    G --> G5["A STAR SCHEMA still beats a flat wide table"]
    G5 --> G6["Engine compresses and scans dims and facts differently"]
    G6 --> G7["Lake-background teams ship one wide table"]
    G7 --> G8["...and conclude the platform is slow"]
    G --> G9["Calculated columns MATERIALISE; measures do not"]
    G9 --> G10["A column costs memory in every row forever"]
    G9 --> G11["The same logic as a measure costs compute only when asked"]
    C["Capacity planning IS memory planning"] --> C1["Binding constraint is memory, not CPU"]
    C1 --> C2["The model must fit"]
    C2 --> C3["Eviction under pressure = intermittent slowness nobody reproduces"]
    C --> C4["REFRESH is a separate spike from serving"]
    C4 --> C5["Sized for steady state = throttles during refresh"]
    C5 --> C6["And smoothing shows it as general slowness, not a refresh failure"]
```

## Commands

### Command 1

List semantic models with their storage mode, which is the first thing to establish before tuning anything

```text
curl -sS -H "Authorization: Bearer $TOKEN" https://api.powerbi.com/v1.0/myorg/groups/$WS/datasets | jq -r ".value[] | [.name,.targetStorageMode] | @tsv"
```

### Command 2

Read the last refresh outcome and duration, since refresh is a separate capacity spike from serving

```text
curl -sS -H "Authorization: Bearer $TOKEN" https://api.powerbi.com/v1.0/myorg/groups/$WS/datasets/$DS/refreshes | jq -r ".value[0] | [.status,.startTime,.endTime] | @tsv"
```

### Command 3

Enumerate model access, the starting point for checking whether row-level security is forcing per-user fallback

```text
curl -sS -H "Authorization: Bearer $TOKEN" https://api.powerbi.com/v1.0/myorg/groups/$WS/datasets/$DS/users | jq -r ".value[] | [.identifier,.datasetUserAccessRight] | @tsv"
```

### Command 4

Inspect models through the management module where the REST surface is inconvenient

```text
pwsh -c "Import-Module MicrosoftPowerBIMgmt; Connect-PowerBIServiceAccount; Get-PowerBIDataset -WorkspaceId $WS | Select-Object Name,IsRefreshable,AddRowsAPIEnabled"
```

### Command 5

Count files in a Delta table, since many small files force additional work in Direct Lake

```text
az storage fs file list --file-system $WS --account-name onelake --auth-mode login --path "Tables/fact_sales" --query "length(@)"
```

### Command 6

Read refreshable workload on a capacity to see whether refresh spikes overlap reporting hours

```text
curl -sS -H "Authorization: Bearer $TOKEN" "https://api.powerbi.com/v1.0/myorg/admin/capacities/$CAP/refreshables?\$top=50" | jq -r ".value[] | [.name,.refreshCount,.averageDuration] | @tsv"
```

### Command 7

Read model parameters, which frequently carry the source path that decides whether Direct Lake can bind at all

```text
curl -sS -H "Authorization: Bearer $TOKEN" https://api.powerbi.com/v1.0/myorg/groups/$WS/datasets/$DS/parameters | jq -r ".value[] | [.name,.currentValue] | @tsv"
```

## Automation scripts

### diagnose-direct-lake-fallback.py

```python
#!/usr/bin/env python3
"""Diagnoses why a Direct Lake semantic model is performing inconsistently, starting from the
fact that makes this hard: FALLBACK IS SILENT.

When a model cannot be served in Direct Lake it falls back to DirectQuery rather than failing.
The report still works - it is just slower - so users report inconsistent performance and
nothing errors anywhere. There is no exception to search for.

The check order below is deliberate:

  1. ROW-LEVEL SECURITY first. A security predicate can force fallback and it is applied PER
     USER, so the model performs differently for different people. The classic symptom is a
     report that is fast for whoever tested it and slow for the audience - which sends people
     looking at the network, the browser and the source, in that order, for a long time.
  2. CAPACITY GUARDRAILS. Row and memory limits are per SKU; exceeding one falls back.
  3. DELTA FILE LAYOUT. The engine is reading Parquet, so Parquet physics apply - many small
     files force more work than one compacted table.
  4. GRAIN. Direct Lake removes the import copy; it does not decide what one row means. A
     model at transaction grain serving a report that always aggregates to month does enormous
     work for a small answer in EVERY storage mode.

Input CSV:
    model,mode,rls_roles,rows_millions,memory_gb,delta_files,grain,report_agg
    sales-exec,DirectLake,2,180,9.5,1400,transaction,month

Usage:
    python3 diagnose-direct-lake-fallback.py models.csv --sku-rows-m 300 --sku-memory-gb 25
"""
import argparse
import csv
import sys


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("csvfile")
    ap.add_argument("--sku-rows-m", type=float, required=True,
                    help="row guardrail for the capacity SKU, in millions")
    ap.add_argument("--sku-memory-gb", type=float, required=True)
    args = ap.parse_args()

    try:
        with open(args.csvfile, newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no models listed", file=sys.stderr)
        return 1

    findings = 0
    for r in rows:
        name = (r.get("model") or "?").strip()
        mode = (r.get("mode") or "?").strip()
        grain = (r.get("grain") or "?").strip().lower()
        agg = (r.get("report_agg") or "?").strip().lower()
        try:
            roles = int(r.get("rls_roles") or 0)
            rows_m = float(r.get("rows_millions") or 0)
            mem = float(r.get("memory_gb") or 0)
            files = int(r.get("delta_files") or 0)
        except ValueError:
            print("error: non-numeric value for %r" % name, file=sys.stderr)
            return 1

        print("\n%s  (%s)" % (name, mode))
        if mode.lower().replace(" ", "") != "directlake":
            print("    Not Direct Lake - fallback analysis does not apply.")
            if mode.lower() == "directquery":
                print("    Note: DirectQuery's usual failure is not that it is slow, it is that")
                print("    ten concurrent users make it slow for everyone.")
            continue

        # 1 - RLS
        if roles:
            print("    RLS: %d role(s) defined. CHECK THIS FIRST." % roles)
            print("    A security predicate can force fallback, and it is applied per user - so")
            print("    the model is fast for whoever tested it and slow for the audience. That")
            print("    asymmetry is the single most misdiagnosed symptom here.")
            findings += 1

        # 2 - guardrails
        if rows_m > args.sku_rows_m:
            print("    ROW GUARDRAIL EXCEEDED: %.0fM rows against a %.0fM limit -> fallback."
                  % (rows_m, args.sku_rows_m))
            findings += 1
        if mem > args.sku_memory_gb:
            print("    MEMORY GUARDRAIL EXCEEDED: %.1f GB against %.1f GB -> eviction and"
                  % (mem, args.sku_memory_gb))
            print("    intermittent slowness nobody can reproduce. Capacity planning here is")
            print("    memory planning, not CPU planning.")
            findings += 1
        elif mem > args.sku_memory_gb * 0.8:
            print("    %.1f GB of %.1f GB - little headroom before eviction." % (mem, args.sku_memory_gb))

        # 3 - delta layout
        if files and rows_m:
            per_file = rows_m * 1_000_000 / files
            if per_file < 500_000:
                print("    DELTA LAYOUT: %d files for %.0fM rows (~%.0fk rows/file). Many small"
                      % (files, rows_m, per_file / 1000))
                print("    files force more work - the engine is reading Parquet, so Parquet")
                print("    physics apply. Compact and apply V-Order.")
                findings += 1

        # 4 - grain
        if grain and agg and grain != agg and grain in ("transaction", "line", "event"):
            print("    GRAIN MISMATCH: stored at %s, reports aggregate to %s." % (grain, agg))
            print("    Direct Lake removed the import copy; it did not decide what one row")
            print("    means. This does enormous work to produce a small answer in every")
            print("    storage mode, so no mode change will fix it.")
            findings += 1

    print("\nTWO THINGS THAT ARE TRUE IN EVERY MODE")
    print("  A star schema outperforms one flat wide table, because the engine compresses and")
    print("  scans dimensions and facts differently. Teams arriving from a lake background ship")
    print("  the wide table and conclude the platform is slow.")
    print("  Calculated columns materialise and cost memory in every row forever; the same")
    print("  logic in a measure costs compute only when asked for.")
    print("\nAnd size for REFRESH as well as serving - refresh is a separate spike, and because")
    print("throttling is smoothed it surfaces as general slowness rather than a refresh failure.")
    return 1 if findings else 0


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Force a Direct Lake model to fall back silently, then prove that grain and layout dominate the storage-mode choice.

### Steps

1. Build a Direct Lake semantic model over a Delta table and measure query time.
2. Confirm the model is being served in Direct Lake rather than falling back.
3. Add a row-level security role and measure query time as a user in that role.
4. Compare against the same query as an unrestricted user and record the difference.
5. Grow the table past the capacity row guardrail and re-measure.
6. Observe that the report still works and nothing reports an error.
7. Compact the Delta table from many small files into fewer large ones and re-measure.
8. Build a second model at monthly grain over the same source.
9. Compare both models against a report that always aggregates to month.
10. Replace a calculated column with an equivalent measure and compare memory footprint.

### Validation

Fallback occurs with no error surfaced anywhere in the report experience.,The RLS user and the unrestricted user get measurably different performance from one model.,Compaction improves query time without any model change.,The monthly-grain model outperforms the transaction-grain model on the same report.

## Operational automation

## Automating semantic model health

**Detect fallback rather than waiting for a complaint.** Fallback is silent by design, so a model that has quietly stopped being Direct Lake looks identical to one that is slow for another reason.

**Test as an RLS user, not as an admin.** A model that performs well for whoever built it and badly for its audience is the most commonly misdiagnosed symptom in this area, and admin-context testing cannot see it.

**Monitor Delta file counts per table.** Layout degrades as writes accumulate, and the engine is reading Parquet — many small files cost real time with no change to the model.

**Size capacity for refresh spikes, not steady state.** Refresh is a separate spike from serving, and because throttling is smoothed the effect appears as general slowness rather than as a refresh failure.

## Troubleshooting

### Scenario 1: A Direct Lake report is inconsistently slow with no errors anywhere

**Likely cause:** The model is silently falling back to DirectQuery — fallback degrades rather than failing

**Resolution:** Check the fallback triggers in order: row-level security first, then capacity guardrails, then unreadable views

### Scenario 2: The report is fast for the developer and slow for everyone else

**Likely cause:** A row-level security predicate is forcing fallback, and RLS is applied per user

**Resolution:** Test in the security context of an actual consumer; admin-context testing cannot reproduce it

### Scenario 3: Performance degraded gradually with no model change

**Likely cause:** The Delta table accumulated many small files as writes landed, and the engine is reading Parquet directly

**Resolution:** Compact the table and apply V-Order; layout is a runtime property, not a one-time design choice

### Scenario 4: Changing storage mode did not improve a slow report

**Likely cause:** The model grain is far below the grain the report consumes, which costs the same work in every mode

**Resolution:** Model at the grain the reports actually use; storage mode cannot compensate for grain

### Scenario 5: Memory pressure and intermittent slowness nobody can reproduce

**Likely cause:** The model does not fit the capacity and is being evicted under load

**Resolution:** Treat capacity planning as memory planning; CPU is rarely the binding constraint here

### Scenario 6: Everything slows during a nightly window

**Likely cause:** Refresh is a separate capacity spike from serving, and smoothing spreads the overage

**Resolution:** Size for the refresh spike or move refresh outside reporting hours; it will not appear as a refresh failure

## Interview questions

### 1. What is Direct Lake and what problem does it solve?

It reads Delta Parquet from OneLake straight into the engine — no import copy and no per-query round trip to a SQL endpoint. That places it between the two older modes: Import is fastest but is a copy, so it carries a refresh window, a memory footprint and staleness; DirectQuery is always current but turns every visual into a query against a source that may not be tuned for interactive concurrency, and its usual failure is not that it is slow for one person, it is that ten concurrent users make it slow for everyone. Direct Lake only exists because OneLake gives every workload one copy of the data in one format, which is why Fabric genuinely changes the modelling conversation rather than just repackaging it.

### 2. How do you diagnose a Direct Lake model performing inconsistently?

The thing to know first is that fallback to DirectQuery is silent — when a model cannot be served in Direct Lake it falls back rather than failing, so the report still works and is just slower, and there is no exception to search for. I would check triggers in a specific order. Row-level security first, because a security predicate can force fallback and RLS is applied per user, which produces the symptom of a report that is fast for whoever tested it and slow for the audience — and that asymmetry sends people to the network and the browser for a long time before they think of the model. Then capacity row and memory guardrails. Then whether the Delta table has degraded into many small files, because the engine is reading Parquet and Parquet physics apply.

### 3. Does Direct Lake mean modelling matters less?

No, and that is the most expensive misunderstanding here. Direct Lake removes the import copy; it does not decide what one row means. A model stored at transaction grain serving a report that always aggregates to month does an enormous amount of work to produce a small answer, and it does that in every storage mode — so no mode change fixes it. Two other things stay true regardless: a star schema outperforms one flat wide table because the engine compresses and scans dimensions and facts differently, and teams arriving from a lake background very often ship the wide table and conclude the platform is slow. And calculated columns materialise, costing memory in every row forever, where the same logic expressed as a measure costs compute only when it is asked for.

### 4. How do you size capacity for this?

Treat it as memory planning rather than CPU planning — the binding constraint is almost always whether the model fits, and eviction under pressure is what produces the intermittent slowness nobody can reproduce. The second thing is to size for refresh, not just for steady-state serving: refresh is a separate spike, and a capacity sized for query load will throttle during it. What makes that hard to see is that Fabric smooths throttling rather than rejecting work, so the overage appears as general slowness across everything on the capacity rather than as a refresh failure with a timestamp. So the diagnosis you want to reach — refresh is too big for this capacity — is precisely the one the platform makes hardest to observe.

## Certification alignment

- Microsoft PL-300 — Power BI Data Analyst Associate
- Microsoft DP-600 — Fabric Analytics Engineer Associate
- Microsoft DP-700 — Fabric Data Engineer Associate
- Microsoft DP-203 — Data Engineering on Azure (semantic layer design)

## References

- Microsoft Learn: Direct Lake mode and fallback behaviour
- Microsoft Learn: semantic model storage modes compared
- VertiPaq compression and star schema guidance for Power BI
- Delta Lake V-Order and table compaction

## Suggested video search

Power BI semantic model Direct Lake import DirectQuery fallback row level security VertiPaq star schema grain calculated column measure capacity memory eviction

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
