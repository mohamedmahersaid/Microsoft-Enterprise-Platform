---
id: 'ms-security-copilot'
title: 'Microsoft Security Copilot and AI-Assisted Security Operations'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'AI-Assisted Security Operations and Directory Recovery'
branch: 'AI in the SOC and Forest Recovery'
---

# Microsoft Security Copilot and AI-Assisted Security Operations

**Level:** Advanced
**Tree:** [AI-Assisted Security Operations and Directory Recovery](../README.md)
**Branch:** [AI in the SOC and Forest Recovery](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Microsoft Security Copilot and AI-Assisted Security Operations

The useful question is not whether the AI is impressive. It is **which analyst task it removes**, because a security operations centre has a specific, measurable bottleneck and most AI assistance does not touch it.

## Where analyst time actually goes

Not in deciding what to do — experienced analysts decide quickly. It goes in **assembling context**: pivoting between the endpoint console, the identity logs, the mail trace and the network data to answer *what else did this account touch*.

That assembly is mechanical, slow, and the thing worth automating. It is also where a tired analyst at 3am makes the omission that matters.

Security Copilot targets this: **summarise an incident**, **explain a script**, **translate a question into a KQL query**, **produce a written summary for a handover or report**.

## What it is composed of

**Prompts** are single questions. **Promptbooks** are saved sequences — the real unit of value, because they encode a *procedure*. A promptbook that runs the same twelve enrichment steps every time is worth more than a clever one-off prompt, for the same reason a runbook beats an expert: it is repeatable and it does not have bad nights.

**Plugins** connect data sources — Defender, Sentinel, Entra, Intune, third-party tools. Coverage is what determines quality: **an agent reasoning over three of your seven data sources will produce a confident and incomplete answer**, which is worse than an obviously incomplete one.

## Provisioned capacity is a design constraint

Capacity is purchased as **Security Compute Units** and consumed by usage. Two consequences.

It is a **shared, finite pool** — an automated promptbook running on every incident can exhaust the capacity an analyst needs during a real one. Capacity allocation is a platform decision, not a per-analyst one.

And cost scales with **usage rather than provisioning**, so there is no natural ceiling. This is the same argument as any token-based service.

## What it does not change

**It does not decide.** Output is a draft, and containment, eradication and notification remain analyst decisions with accountability attached. A regulated organisation cannot attribute a containment action to a model.

**It does not improve poor detection.** An AI summary of a low-quality alert is a well-written description of noise, and summarising noise faster produces confident noise.

**It does not remove the need to verify.** The characteristic failure is a plausible, well-structured summary that is wrong in one particular — a misattributed account, an inverted direction of travel. Because the output reads authoritatively, it is *less* likely to be challenged than a raw log would be.

## Measuring whether it is working

**Time to context** — how long from alert to knowing what happened — is the metric it should move.

Metrics that look good and mean nothing: prompts run, summaries generated, analysts with access. Those measure adoption, not effect, and they rise regardless of whether anything improved.

## Architecture and flow

```mermaid
flowchart TD
    Q["The useful question is not whether the AI is impressive"] --> Q1["It is WHICH ANALYST TASK it removes"]
    Q1 --> Q2["A SOC has a specific bottleneck; most AI does not touch it"]
    T["Where analyst time actually goes"] --> T1["NOT in deciding - experienced analysts decide quickly"]
    T --> T2["In ASSEMBLING CONTEXT"]
    T2 --> T3["Pivot: endpoint console, identity logs, mail trace, network"]
    T3 --> T4["To answer 'what else did this account touch'"]
    T4 --> T5["Mechanical, slow, worth automating"]
    T5 --> T6["Where a tired analyst at 3am makes the omission that matters"]
    C["Composed of"] --> C1["PROMPTS - single questions"]
    C --> C2["PROMPTBOOKS - saved sequences"]
    C2 --> C2a["The real unit of value: they encode a PROCEDURE"]
    C2a --> C2b["Same twelve enrichment steps every time"]
    C2b --> C2c["Beats a clever one-off, like a runbook beats an expert"]
    C2c --> C2d["Repeatable, and it does not have bad nights"]
    C --> C3["PLUGINS - Defender, Sentinel, Entra, Intune, third-party"]
    C3 --> C3a["COVERAGE determines quality"]
    C3a --> C3b["Reasoning over 3 of your 7 sources"]
    C3b --> C3c["Confident and incomplete - worse than obviously incomplete"]
    P["Provisioned capacity is a DESIGN constraint"] --> P1["Security Compute Units, consumed by usage"]
    P1 --> P2["Shared and FINITE"]
    P2 --> P3["An automated promptbook on every incident"]
    P3 --> P4["...can exhaust the capacity an analyst needs during a real one"]
    P4 --> P5["Allocation is a PLATFORM decision, not per-analyst"]
    P1 --> P6["Cost scales with usage, not provisioning - no natural ceiling"]
    N["What it does NOT change"] --> N1["It does not DECIDE"]
    N1 --> N2["Containment, eradication, notification stay analyst decisions"]
    N2 --> N3["A regulated org cannot attribute containment to a model"]
    N --> N4["It does not improve poor DETECTION"]
    N4 --> N5["A summary of a low-quality alert is well-written noise"]
    N --> N6["It does not remove VERIFICATION"]
    N6 --> N7["Plausible, well-structured, wrong in one particular"]
    N7 --> N8["Misattributed account · inverted direction of travel"]
    N8 --> N9["Reads authoritatively, so LESS likely to be challenged than a raw log"]
    M{"Measuring whether it works"} --> M1["TIME TO CONTEXT - alert to knowing what happened"]
    M --> M2["Meaningless: prompts run · summaries generated · analysts with access"]
    M2 --> M3["Those measure adoption, not effect - they rise regardless"]
```

## Commands

### Command 1

Locate provisioned Security Copilot capacity, which is a shared finite pool rather than a per-analyst entitlement

```text
az resource list --resource-type Microsoft.SecurityCopilot/capacities --query "[].{name:name,rg:resourceGroup,location:location}" --output table
```

### Command 2

Read the compute unit allocation and geography settings, since cross-geo processing is a residency decision

```text
az resource show --ids CAPACITY_ID --query "properties.{units:numberOfUnits,geo:geoAllowed,crossGeo:crossGeoCompute}"
```

### Command 3

Track capacity consumption over time so an automated promptbook is not starving interactive analyst use

```text
az monitor metrics list --resource CAPACITY_ID --metric SCUConsumption --interval PT1H --output table
```

### Command 4

List open incidents that a promptbook would enrich, which is the input side of the workflow

```text
az sentinel incident list --resource-group rg-soc --workspace-name law-soc --query "value[?properties.status=='New'].{id:name,severity:properties.severity,title:properties.title}" --output table
```

### Command 5

Baseline incident volume and severity mix before claiming an AI capability improved anything

```text
az monitor log-analytics query --workspace WS_ID --analytics-query "SecurityIncident | summarize count() by Severity, Status" --output table
```

### Command 6

Measure time to first analyst action, which is the metric AI assistance should actually move

```text
az monitor log-analytics query --workspace WS_ID --analytics-query "SecurityIncident | extend ttc = datetime_diff('minute', FirstModifiedTime, CreatedTime) | summarize avg(ttc), percentile(ttc, 50) by Severity" --output table
```

### Command 7

Pull incidents through Graph to confirm which data sources a plugin set actually reaches

```text
az rest --method get --uri "https://graph.microsoft.com/v1.0/security/incidents?$top=20&$select=id,status,severity,createdDateTime"
```

## Automation scripts

### measure-soc-time-to-context.py

```python
#!/usr/bin/env python3
"""Measures whether AI assistance in a SOC changed anything real, by comparing TIME TO
CONTEXT before and after - and refuses to report the adoption metrics that rise whether or
not the capability helped.

Analyst time does not go into deciding; experienced analysts decide quickly. It goes into
assembling context - pivoting between the endpoint console, identity logs, mail trace and
network data to answer 'what else did this account touch'. That assembly is mechanical and
slow, and it is where a tired analyst at 3am makes the omission that matters. Time to
context is therefore the metric an AI assistant should move.

Metrics deliberately NOT reported here: prompts run, summaries generated, analysts with
access. Those measure adoption rather than effect, and they rise regardless.

Input CSV:
    incident_id,severity,created,first_action,contained,period,plugins_covering
    INC-1001,High,2026-06-01T02:14:00,2026-06-01T02:51:00,2026-06-01T03:40:00,before,3
    INC-2001,High,2026-07-01T01:02:00,2026-07-01T01:19:00,2026-07-01T02:05:00,after,7

Usage:
    python3 measure-soc-time-to-context.py incidents.csv --total-sources 7
"""
import argparse
import csv
import statistics
import sys
from collections import defaultdict
from datetime import datetime


def parse(ts):
    try:
        return datetime.fromisoformat(ts.strip().replace("Z", "+00:00"))
    except (ValueError, AttributeError):
        return None


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("csvfile")
    ap.add_argument("--total-sources", type=int, required=True,
                    help="how many data sources the SOC actually has")
    args = ap.parse_args()

    try:
        with open(args.csvfile, newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no incidents listed", file=sys.stderr)
        return 1

    ttc = defaultdict(list)
    ttcontain = defaultdict(list)
    coverage = []
    skipped = 0

    for r in rows:
        created = parse(r.get("created", ""))
        first = parse(r.get("first_action", ""))
        contained = parse(r.get("contained", ""))
        period = (r.get("period") or "").strip().lower()
        if not created or not first or period not in ("before", "after"):
            skipped += 1
            continue
        ttc[period].append((first - created).total_seconds() / 60.0)
        if contained:
            ttcontain[period].append((contained - created).total_seconds() / 60.0)
        try:
            coverage.append(int(r.get("plugins_covering") or 0))
        except ValueError:
            pass

    if skipped:
        print("skipped %d row(s) with unparseable timestamps or period\n" % skipped)

    if not ttc.get("before") or not ttc.get("after"):
        print("error: need incidents in BOTH periods to compare", file=sys.stderr)
        print("A single-period measurement cannot distinguish an improvement from a", file=sys.stderr)
        print("quieter month.", file=sys.stderr)
        return 1

    print("TIME TO CONTEXT (minutes from alert to first analyst action)")
    for period in ("before", "after"):
        vals = ttc[period]
        print("  %-7s n=%-4d median %6.1f   p90 %6.1f   mean %6.1f"
              % (period, len(vals), statistics.median(vals),
                 sorted(vals)[int(len(vals) * 0.9) - 1] if len(vals) > 1 else vals[0],
                 statistics.mean(vals)))

    before_med = statistics.median(ttc["before"])
    after_med = statistics.median(ttc["after"])
    delta = before_med - after_med
    pct = (delta / before_med * 100) if before_med else 0.0
    print("\n  median change: %+.1f min (%+.0f%%)" % (-delta, -pct))

    if delta <= 0:
        print("  NO IMPROVEMENT in time to context.")
        print("  Before concluding the capability is not working, check two things. AI does")
        print("  not improve poor detection - a summary of a low-quality alert is a")
        print("  well-written description of noise. And single prompts do not encode a")
        print("  procedure; promptbooks do, which is why a saved sequence running the same")
        print("  twelve enrichment steps beats a clever one-off prompt.")

    if ttcontain.get("before") and ttcontain.get("after"):
        cb = statistics.median(ttcontain["before"])
        ca = statistics.median(ttcontain["after"])
        print("\n  time to containment: %.1f -> %.1f min" % (cb, ca))
        if ca >= cb and delta > 0:
            print("  Context got faster and containment did not. That is consistent with the")
            print("  tool doing what it should: it does not decide. Containment, eradication")
            print("  and notification remain analyst decisions with accountability attached.")

    if coverage:
        avg_cov = statistics.mean(coverage)
        print("\nPLUGIN COVERAGE  %.1f of %d data sources" % (avg_cov, args.total_sources))
        if avg_cov < args.total_sources:
            print("  An assistant reasoning over %.0f of %d sources will produce a CONFIDENT"
                  % (avg_cov, args.total_sources))
            print("  and INCOMPLETE answer, which is worse than an obviously incomplete one.")
            print("  Coverage is what determines output quality here.")

    print("\nNot reported, deliberately: prompts run, summaries generated, analysts with")
    print("access. Those measure adoption rather than effect and rise regardless of whether")
    print("anything improved. Also watch capacity: Security Compute Units are a shared finite")
    print("pool, and an automated promptbook running on every incident can exhaust the")
    print("capacity an analyst needs during a real one.")
    return 0 if delta > 0 else 1


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Determine whether AI assistance changes time to context in a real workflow, and demonstrate why plugin coverage decides output quality.

### Steps

1. Baseline time from alert creation to first analyst action across a month of incidents.
2. List every data source the SOC holds and which are reachable by plugins.
3. Run an enrichment prompt against an incident with partial plugin coverage.
4. Identify what the answer omitted and judge whether the omission was visible in the output.
5. Connect the missing sources and repeat the same prompt on the same incident.
6. Convert the enrichment sequence into a promptbook and run it against three incidents.
7. Compare the promptbook results for consistency against the ad-hoc prompt results.
8. Verify one generated summary against the raw logs and record any inaccuracy.
9. Measure time to context after the change and compare against the baseline.
10. Measure capacity consumption during the exercise and project the effect of running the promptbook automatically on every incident.

### Validation

The partial-coverage answer is shown to be confident and incomplete, with the omission not visible in the output.,The promptbook produces consistent enrichment where ad-hoc prompting did not.,At least one generated summary is verified against raw logs.,Capacity consumption is measured and the automation scenario projected against the pool.

## Operational automation

## Automating AI-assisted operations sensibly

**Encode enrichment as promptbooks, not prompts.** A saved sequence is a procedure and a prompt is a question; the procedure is what makes results consistent across analysts and across a bad night.

**Alert on plugin coverage gaps.** An assistant reasoning over a subset of your data produces a confident, incomplete answer, and the incompleteness is not visible in the output — which makes coverage a control rather than a configuration detail.

**Budget capacity as a shared pool with headroom reserved for interactive use.** Automating a promptbook onto every incident is exactly how the capacity an analyst needs during a real incident gets consumed by routine ones.

**Measure time to context, not prompts run.** Adoption metrics rise whether or not anything improved, and reporting them is how a capability gets declared successful without evidence.

## Troubleshooting

### Scenario 1: An incident summary was confident and missed the actual lateral movement

**Likely cause:** Plugin coverage does not reach every data source, so the assistant reasoned over a subset

**Resolution:** Treat coverage as a control and track it; a partial answer that reads complete is more dangerous than an obviously partial one

### Scenario 2: A generated summary misattributed activity to the wrong account

**Likely cause:** Output is a draft and the characteristic failure is a plausible summary wrong in one particular

**Resolution:** Verify against raw logs before acting; because the output reads authoritatively it is less likely to be challenged than a raw log would be

### Scenario 3: Analysts got inconsistent enrichment for similar incidents

**Likely cause:** Enrichment was done with ad-hoc prompts rather than a saved promptbook, so the steps varied by analyst

**Resolution:** Encode the sequence as a promptbook — it is repeatable and, unlike an expert, it does not have bad nights

### Scenario 4: Capacity was exhausted during a live incident

**Likely cause:** An automated promptbook running on every incident consumes the same shared finite Security Compute Unit pool as interactive use

**Resolution:** Allocate capacity as a platform decision with headroom reserved for interactive analysis, and monitor consumption

### Scenario 5: Adoption metrics rose and incident outcomes did not change

**Likely cause:** Prompts run and summaries generated measure adoption rather than effect

**Resolution:** Measure time to context — alert to knowing what happened — and compare periods rather than reporting usage

### Scenario 6: AI summaries made a noisy detection set feel more manageable without improving it

**Likely cause:** Summarising a low-quality alert produces a well-written description of noise

**Resolution:** Fix detection quality first; faster processing of noise produces confident noise rather than better security

## Interview questions

### 1. What should AI actually do for a SOC?

Remove the context-assembly work, because that is where analyst time genuinely goes. Experienced analysts decide quickly — deciding is not the bottleneck. What takes the time is pivoting between the endpoint console, the identity logs, the mail trace and the network data to answer what else this account touched. That work is mechanical, it is slow, and it is exactly where a tired analyst at three in the morning makes the omission that matters. So summarising an incident, explaining a script, translating a question into a query, drafting a handover note — those are well-targeted. What I would be sceptical of is anything positioned as improving decisions, because that is not the constraint, and anything positioned as fixing alert quality, because an AI summary of a low-quality alert is a well-written description of noise.

### 2. Prompts or promptbooks?

Promptbooks, clearly, and the reason is the same reason a runbook beats an expert. A prompt is a question and a promptbook is a saved sequence, which means it encodes a procedure. A promptbook that runs the same twelve enrichment steps on every incident produces consistent results across analysts and across shifts, and it does not have bad nights. A clever one-off prompt produces a good answer from the analyst who wrote it and nothing reusable. The related constraint is plugin coverage: an assistant reasoning over three of your seven data sources will give you a confident and incomplete answer, and the incompleteness is not visible in the output. That is worse than an obviously incomplete one, because nobody goes looking for what is missing from something that reads as finished.

### 3. What does it not change?

Three things. It does not decide — the output is a draft, and containment, eradication and notification remain analyst decisions with accountability attached. In a regulated organisation you cannot attribute a containment action to a model, so the human stays in the loop by design rather than by caution. It does not improve poor detection; summarising noise faster gives you confident noise. And it does not remove the need to verify. The characteristic failure is a plausible, well-structured summary that is wrong in one particular — a misattributed account, an inverted direction of travel — and because it reads authoritatively it is actually less likely to be challenged than a raw log would be. That inversion is the thing I would train analysts on specifically.

### 4. How would you know whether it is working?

Time to context — how long from alert to the analyst knowing what happened — measured before and after, on comparable incident populations. That is the metric the capability targets, so that is the metric that should move. What I would refuse to report is prompts run, summaries generated, or analysts with access. Those measure adoption rather than effect and they rise whether or not anything improved, which makes them the metrics a struggling programme reaches for. I would also expect time to containment to move less than time to context, and I would treat that as evidence the tool is behaving correctly rather than as a disappointment — it is not supposed to be making the containment decision. And separately I would watch capacity consumption, because Security Compute Units are a shared finite pool and automating a promptbook onto every routine incident is how you find you have no capacity during a real one.

## Certification alignment

- Microsoft Security Operations Analyst (SC-200) — Defender and Sentinel operations
- Microsoft Certified: Cybersecurity Architect Expert (SC-100)
- Azure AI Engineer Associate (AI-102) — responsible AI in operational use
- Microsoft Security, Compliance and Identity Fundamentals (SC-900)

## References

- Microsoft Learn: Security Copilot promptbooks and plugins
- Microsoft Learn: Provision Security Copilot capacity and compute units
- Microsoft: Security Copilot data handling and geography
- MITRE ATT&CK: analyst workflow and enrichment practice

## Suggested video search

Microsoft Security Copilot promptbooks plugins security compute units Defender Sentinel KQL incident summarisation SOC metrics

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
