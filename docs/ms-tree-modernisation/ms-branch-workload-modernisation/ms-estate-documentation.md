---
id: 'ms-estate-documentation'
title: 'Microsoft Estate As-Built Documentation Configuration Baseline and Handover Records'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Estate Modernisation and End-of-Support'
branch: 'Workload Modernisation and Decommissioning'
---

# Microsoft Estate As-Built Documentation Configuration Baseline and Handover Records

**Level:** Advanced
**Tree:** [Microsoft Estate Modernisation and End-of-Support](../README.md)
**Branch:** [Workload Modernisation and Decommissioning](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# As-Built Documentation and Configuration Baselines

As-built documentation describes **what was actually built**, as distinct from the design, which describes what was intended. The gap between the two is where operational problems live, and it opens immediately — the first change after go-live makes the design inaccurate.

## Generate it, do not write it

A hand-written document describes the estate on the day it was written and drifts from that moment. **Documentation generated from the estate is accurate by construction**, and the discipline that matters is that the generation runs on a schedule rather than at a milestone.

The practical split:

**Generate** the inventory, configuration, dependencies and settings — anything the platform can be queried for.

**Write** the reasoning: why this design, what was rejected, what constraints applied, and what is deliberately non-standard. **No tool can extract intent**, and intent is what the next person actually needs.

That second half is where hand-written documentation earns its cost, and it is usually the part that is missing while three hundred pages of screenshots are present.

## What a handover pack must contain

The test is whether an engineer who has never seen the estate could operate it. Concretely:

**Current configuration**, generated. **The reasoning** behind non-obvious decisions. **Break-glass procedures and where the credentials are** — which is the item most often omitted and most urgently needed. **Known issues and accepted risks with owners**, so the next team does not rediscover them as incidents. **Escalation paths including vendor contract references.** And **what is deliberately not configured**, because absence looks like an oversight otherwise.

That last one is underrated: a control left off for a stated reason reads as a gap in every subsequent review unless the reason is written down.

## Baselines make drift measurable

A configuration baseline is a captured known-good state. Its value is entirely in the **comparison** — without a baseline, drift is invisible, and with one it is a diff.

The operational rule: **re-baseline as part of the change process**. A planned change updates the baseline, so an unplanned change stands out. Without that, every legitimate change produces a drift report so large it is ignored, and the habit of ignoring persists into the report where something real appears.

## Where documentation fails

**Written once at project close** and never again, so it describes an estate that no longer exists.

**Screenshots**, which cannot be diffed, searched or regenerated.

**Stored inside the system it documents** — a runbook on a SharePoint that authenticates against the AD you are recovering is not available when it matters, which is the same failure as a forest recovery plan stored inside the forest.

**Describing the how and not the why**, so a future engineer can see the setting and not whether it can safely change.

## The test worth applying

**Could someone recover this estate using only what is written down, without access to the people who built it?** Most organisations discover the answer during an incident or after a resignation, which is the worst possible moment to find out.

## Architecture and flow

```mermaid
flowchart TD
    A["AS-BUILT describes what was ACTUALLY BUILT"] --> A1["The design describes what was INTENDED"]
    A1 --> A2["The gap is where operational problems live"]
    A2 --> A3["And it opens immediately"]
    A3 --> A4["The first change after go-live makes the design inaccurate"]
    G{"Generate it, do not write it"} --> G1["A hand-written document describes one day"]
    G1 --> G2["And drifts from that moment"]
    G --> G3["Generated documentation is ACCURATE BY CONSTRUCTION"]
    G3 --> G4["Run the generation on a SCHEDULE, not at a milestone"]
    S["The practical split"] --> S1["GENERATE: inventory, configuration, dependencies, settings"]
    S1 --> S1a["Anything the platform can be queried for"]
    S --> S2["WRITE: the reasoning"]
    S2 --> S2a["Why this design · what was rejected · what constrained it"]
    S2 --> S2b["What is deliberately non-standard"]
    S2b --> S3["NO TOOL CAN EXTRACT INTENT"]
    S3 --> S4["And intent is what the next person actually needs"]
    S4 --> S5["Usually the missing half, beside 300 pages of screenshots"]
    H["A handover pack must contain"] --> H1["Current configuration, GENERATED"]
    H --> H2["The reasoning behind non-obvious decisions"]
    H --> H3["BREAK-GLASS procedures and where the credentials are"]
    H3 --> H3a["Most often omitted, most urgently needed"]
    H --> H4["Known issues and accepted risks WITH OWNERS"]
    H4 --> H4a["So the next team does not rediscover them as incidents"]
    H --> H5["Escalation paths including vendor contract references"]
    H --> H6["WHAT IS DELIBERATELY NOT CONFIGURED"]
    H6 --> H7["Absence looks like an oversight otherwise"]
    H7 --> H8["A control left off for a reason reads as a gap in every review"]
    B["BASELINES make drift measurable"] --> B1["A captured known-good state"]
    B1 --> B2["The value is entirely in the COMPARISON"]
    B2 --> B3["No baseline: drift is invisible. With one: it is a diff."]
    B --> B4["RE-BASELINE as part of the change process"]
    B4 --> B5["A planned change updates it; an unplanned one stands out"]
    B5 --> B6["Without that, every change produces an ignored drift report"]
    B6 --> B7["And the habit persists into the report that matters"]
    F["Where documentation fails"] --> F1["Written once at project close"]
    F1 --> F1a["Describes an estate that no longer exists"]
    F --> F2["SCREENSHOTS - cannot be diffed, searched or regenerated"]
    F --> F3["Stored INSIDE the system it documents"]
    F3 --> F3a["A runbook on SharePoint authenticating against the AD you are recovering"]
    F3a --> F3b["Same failure as a forest recovery plan stored inside the forest"]
    F --> F4["Describes the HOW and not the WHY"]
    F4 --> F5["You can see the setting, not whether it can safely change"]
    T{"The test worth applying"} --> T1["Could someone recover this estate from what is written"]
    T1 --> T2["...without access to the people who built it?"]
    T2 --> T3["Most find out during an incident or after a resignation"]
```

## Commands

### Command 1

Capture installed roles as a machine-readable baseline that can be diffed rather than read

```text
Get-WindowsFeature | Where-Object Installed | Export-Csv baseline-features.csv -NoTypeInformation
```

### Command 2

Export tenant identity configuration as generated documentation rather than transcribing it

```text
Get-MgContext; Get-MgOrganization | Select-Object DisplayName, Id, VerifiedDomains | ConvertTo-Json -Depth 4 > tenant-baseline.json
```

### Command 3

Baseline conditional access policy, which is high-value configuration that changes without announcement

```text
Get-MgIdentityConditionalAccessPolicy | Select-Object DisplayName, State, Conditions, GrantControls | ConvertTo-Json -Depth 6 > ca-baseline.json
```

### Command 4

Export the resource inventory, which is the part that should always be generated rather than written

```text
az resource list --query "[].{name:name,type:type,rg:resourceGroup,location:location}" --output json > azure-baseline.json
```

### Command 5

Diff current state against the baseline, which is the comparison that makes drift visible at all

```text
Compare-Object (Import-Csv baseline-features.csv) (Get-WindowsFeature | Where-Object Installed) -Property Name
```

### Command 6

Confirm generated documentation is committed on a schedule rather than at project milestones

```text
git -C ./estate-docs log --format="%ad %s" --date=short -- generated/ | head -10
```

### Command 7

Check that written reasoning exists alongside the generated output, since no tool can extract intent

```text
git -C ./estate-docs log --diff-filter=A --format="%ad %s" --date=short -- decisions/ | head
```

## Automation scripts

### check-handover-completeness.py

```python
#!/usr/bin/env python3
"""Tests a handover pack against the question that actually matters: could an engineer who
has never seen this estate operate it, using only what is written down and without access
to the people who built it?

Most organisations discover the answer during an incident or after a resignation, which is
the worst possible moment. This checks in advance.

The split it enforces: GENERATE the inventory, configuration, dependencies and settings -
anything the platform can be queried for, which is then accurate by construction. WRITE the
reasoning - why this design, what was rejected, what constrained it, what is deliberately
non-standard. No tool can extract intent, and intent is what the next person needs. The
second half is usually the missing one, sitting beside three hundred pages of screenshots.

Two items get specific attention because they are the most often omitted:
  BREAK-GLASS procedures and where the credentials are - most urgently needed, most often
  absent, and useless if stored inside the system being recovered.
  WHAT IS DELIBERATELY NOT CONFIGURED - a control left off for a stated reason reads as a
  gap in every subsequent review unless the reason is written down.

Usage:
    python3 check-handover-completeness.py /path/to/handover
"""
import os
import re
import sys

REQUIRED = [
    ("inventory", ["inventory", "resources", "assets", "estate"], True,
     "Generated inventory of what exists. Should be machine-produced and regenerated on a "
     "schedule rather than written at a milestone."),
    ("configuration", ["config", "baseline", "settings"], True,
     "Current configuration, generated. A baseline is only valuable for the COMPARISON - "
     "without one drift is invisible, with one it is a diff."),
    ("decisions", ["decision", "rationale", "why", "adr", "design"], False,
     "The reasoning: why this design, what was rejected, what constrained it. No tool can "
     "extract intent, and this is the half that is usually missing."),
    ("break-glass", ["break-glass", "breakglass", "emergency", "recovery"], False,
     "Break-glass procedures AND where the credentials are. The most often omitted item and "
     "the most urgently needed."),
    ("known-issues", ["known-issue", "accepted-risk", "caveat", "limitation"], False,
     "Known issues and accepted risks with owners, so the next team does not rediscover "
     "them as incidents."),
    ("escalation", ["escalation", "support", "vendor", "contract"], False,
     "Escalation paths including vendor contract references."),
    ("not-configured", ["not-configured", "out-of-scope", "deliberate", "exclusion"], False,
     "What is deliberately NOT configured. Absence looks like an oversight otherwise, and a "
     "control left off for a good reason reads as a gap in every subsequent review."),
]

GENERATED_HINTS = ("generated", "export", "baseline", "auto")
IMAGE_EXT = (".png", ".jpg", ".jpeg", ".gif", ".bmp")


def main(argv):
    if len(argv) != 2:
        print(__doc__)
        return 2
    root = argv[1]
    if not os.path.isdir(root):
        print("error: %s is not a directory" % root, file=sys.stderr)
        return 1

    files = []
    for dirpath, _dirnames, filenames in os.walk(root):
        for f in filenames:
            files.append(os.path.join(dirpath, f))
    if not files:
        print("error: no files found under %s" % root, file=sys.stderr)
        return 1

    lowered = [f.lower() for f in files]
    missing, present = [], []

    for label, patterns, machine, why in REQUIRED:
        hit = any(any(p in f for p in patterns) for f in lowered)
        if hit:
            present.append(label)
        else:
            missing.append((label, machine, why))

    print("HANDOVER PACK: %s" % root)
    print("  files: %d" % len(files))
    print("  present: %s" % (", ".join(present) if present else "none"))

    exit_code = 0

    if missing:
        print("\nMISSING (%d)" % len(missing))
        for label, machine, why in missing:
            print("  %-16s %s" % (label, why))
        exit_code = 1

    # --- screenshots -----------------------------------------------------------------------
    images = [f for f in lowered if f.endswith(IMAGE_EXT)]
    textish = [f for f in lowered if f.endswith((".md", ".json", ".csv", ".yaml", ".yml", ".txt", ".xml"))]
    print("\nFORMAT")
    print("  image files : %d" % len(images))
    print("  text/data   : %d" % len(textish))
    if len(images) > len(textish):
        print("  MOSTLY SCREENSHOTS. These cannot be diffed, searched or regenerated, so they")
        print("  describe the estate on the day they were taken and drift from that moment.")
        exit_code = 1

    # --- generated versus written -------------------------------------------------------------
    generated = [f for f in lowered if any(h in f for h in GENERATED_HINTS)]
    print("\nGENERATED VERSUS WRITTEN")
    print("  files suggesting generation: %d of %d" % (len(generated), len(files)))
    if not generated:
        print("  NOTHING APPEARS GENERATED. Inventory, configuration, dependencies and settings")
        print("  should be produced from the estate and regenerated on a schedule - that is")
        print("  what makes them accurate by construction rather than accurate on one day.")
        exit_code = 1

    # --- intent ---------------------------------------------------------------------------------
    intent_words = re.compile(r"\b(because|rationale|we chose|rejected|instead of|trade-?off|"
                              r"deliberately|constraint)\b", re.I)
    intent_files = 0
    for f in files:
        if not f.lower().endswith((".md", ".txt")):
            continue
        try:
            with open(f, encoding="utf-8", errors="replace") as fh:
                if intent_words.search(fh.read(20000)):
                    intent_files += 1
        except OSError:
            continue
    print("\nINTENT")
    print("  documents containing reasoning language: %d" % intent_files)
    if intent_files == 0:
        print("  NO REASONING FOUND. The pack may describe the HOW without the WHY, which")
        print("  leaves a future engineer able to see a setting but unable to tell whether it")
        print("  can safely be changed. That is the single most valuable thing a human can")
        print("  contribute here, because it is the one thing no tool can produce.")
        exit_code = 1

    print("\nOne thing this cannot check: WHERE the pack is stored. Documentation held inside")
    print("the system it documents is not available when it matters - a runbook on a")
    print("SharePoint that authenticates against the directory you are recovering is the same")
    print("failure as a forest recovery plan stored inside the forest. Confirm this pack is")
    print("readable without authenticating to the estate it describes.")
    return exit_code


if __name__ == "__main__":
    sys.exit(main(sys.argv))
```

## Lab

**Objective:** Produce a handover pack that survives the test of an engineer who has never seen the estate, and demonstrate that baselines make drift measurable.

### Steps

1. Generate an inventory and configuration export from the live estate.
2. Commit it and record the date.
3. Make a deliberate configuration change without updating the baseline.
4. Diff current state against the baseline and confirm the change appears.
5. Update the baseline as part of the change and repeat the diff.
6. Write the reasoning for one non-obvious design decision, including what was rejected.
7. Document one control that is deliberately not configured, with the reason.
8. Record where break-glass credentials are held and confirm the location is outside the estate.
9. Ask a colleague unfamiliar with the estate to perform one operational task using only the pack.
10. Record what they had to ask about, and add it.

### Validation

An unplanned change appears in the baseline diff and a planned one does not.,The pack contains reasoning as well as configuration.,The break-glass location is readable without authenticating to the estate.,The unfamiliar colleague completes the task, or the gaps they hit are documented.

## Operational automation

## Automating documentation currency

**Generate inventory and configuration on a schedule and commit it.** Documentation produced from the estate is accurate by construction; the schedule is what stops it becoming accurate on one day only.

**Diff against the baseline continuously and re-baseline inside the change process.** A planned change updates the baseline so an unplanned one stands out — without that, every legitimate change produces a drift report large enough to be ignored.

**Fail a build if reasoning is absent for a new component.** No tool can extract intent, so the only way to get it is to require it while the reasoning still exists in someone head.

**Verify the pack is readable without authenticating to the estate it documents.** A runbook stored inside the system being recovered is unavailable exactly when it is needed.

## Troubleshooting

### Scenario 1: Documentation does not match the running estate

**Likely cause:** It was written by hand at project close and describes one day, drifting from that moment

**Resolution:** Generate the factual content from the estate on a schedule; hand-written documentation is accurate only on the day it was produced

### Scenario 2: A drift report is so large it is ignored every time

**Likely cause:** The baseline is not updated as part of the change process, so legitimate changes dominate it

**Resolution:** Re-baseline inside the change process so a planned change is absorbed and an unplanned one stands out

### Scenario 3: An engineer can see a setting but not whether it can be changed

**Likely cause:** The documentation records the how and not the why

**Resolution:** Write the reasoning, what was rejected and what constrained the choice; this is the part no tool can produce

### Scenario 4: A runbook was unavailable during an incident

**Likely cause:** It is stored inside the system it documents and required authentication against the thing being recovered

**Resolution:** Hold operational documentation outside the estate; this is the same failure as a forest recovery plan stored inside the forest

### Scenario 5: A review repeatedly raises a control as a gap

**Likely cause:** It was deliberately not configured for a good reason that was never written down

**Resolution:** Document what is deliberately not configured and why; absence reads as oversight otherwise

### Scenario 6: Documentation cannot be searched or compared

**Likely cause:** It consists largely of screenshots

**Resolution:** Use text and structured data, which can be diffed, searched and regenerated

## Interview questions

### 1. What is the difference between design and as-built documentation?

The design describes what was intended; as-built describes what was actually built. The gap between them is where operational problems live, and it opens immediately — the first change after go-live makes the design inaccurate, and nothing about that is a failure of the design, it is just what happens. The consequence is that as-built documentation has to be maintained continuously rather than produced once, and the way to do that is to generate it. Anything the platform can be queried for — inventory, configuration, dependencies, settings — should be produced from the estate on a schedule, which makes it accurate by construction. Hand-writing that content produces a document that was accurate on one day.

### 2. What should be written by hand then?

The reasoning, and only the reasoning: why this design, what alternatives were rejected, what constraints applied, and what is deliberately non-standard. No tool can extract intent, and intent is what the next person actually needs — a generated export tells an engineer what the setting is, and the written reasoning tells them whether it can safely be changed. That second question is the one that matters during an incident. The pattern I would look out for is a handover pack containing three hundred pages of screenshots and no explanation of a single decision, which is a great deal of effort producing almost nothing useful. The valuable half is the one that takes an afternoon and gets skipped.

### 3. What is most often missing from a handover pack?

Break-glass procedures and where the credentials are held — simultaneously the most urgently needed item and the most commonly absent, and useless if held inside the system being recovered. After that, what is deliberately not configured. That one is underrated: a control left off for a perfectly good reason reads as a gap in every subsequent security review, so the same conversation happens repeatedly and the team looks careless rather than deliberate. Writing down the exclusions with their reasons ends that. And known issues with accepted risks and named owners, so the incoming team does not rediscover them one incident at a time — which is the normal alternative.

### 4. What makes a configuration baseline useful?

The comparison, not the capture. A baseline on its own is just a snapshot; its entire value is that drift becomes a diff rather than being invisible. The discipline that makes it work is re-baselining as part of the change process — a planned change updates the baseline, so an unplanned change stands out against it. Without that, every legitimate change produces a drift report large enough that people stop reading it, and the habit of not reading it persists into the report where something real has appeared. It is the same structural problem as file integrity monitoring or CIS scanning: the tool is fine and the process around it determines whether anyone acts on the output. The test I would apply to the whole pack is simpler though — could someone recover this estate using only what is written, without access to the people who built it? Most organisations find out during an incident or after a resignation.

## Certification alignment

- TOGAF 10 — architecture documentation and repository
- Windows Server Hybrid Administrator (AZ-800) — configuration management
- ITIL 4 — service configuration management and knowledge management
- ISACA CISA — documentation and change control

## References

- Microsoft Learn: Azure Resource Graph and configuration export
- Microsoft Learn: Desired State Configuration and configuration drift
- ITIL 4: configuration management database and service knowledge
- Microsoft: Windows Server documentation and baseline tooling

## Suggested video search

as-built documentation configuration baseline drift detection handover pack break-glass runbook generated documentation DSC configuration export intent

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
