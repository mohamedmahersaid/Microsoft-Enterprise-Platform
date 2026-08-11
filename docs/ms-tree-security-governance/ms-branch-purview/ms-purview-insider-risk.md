---
id: 'ms-purview-insider-risk'
title: 'Microsoft Purview Insider Risk Communication Compliance and Compliance Manager'
level: 'Enterprise'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Defender, Sentinel and Purview Governance'
branch: 'Microsoft Purview Information Protection and Compliance'
---

# Microsoft Purview Insider Risk Communication Compliance and Compliance Manager

**Level:** Enterprise
**Tree:** [Microsoft Defender, Sentinel and Purview Governance](../README.md)
**Branch:** [Microsoft Purview Information Protection and Compliance](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Insider Risk, Communication Compliance and Compliance Manager

These three sit together because they address what most security tooling does not: **risk originating from people who are legitimately authorised**. An access control cannot help when the access was granted correctly.

All three require E5 or the compliance add-on, which is a design constraint rather than a footnote.

## Insider risk management works on sequences, not events

It correlates signals — file downloads, USB transfers, cloud uploads, and crucially **HR indicators such as a resignation date** — into a risk score against a policy template.

The insight is that the interesting pattern is **a sequence, not an event**. Downloading a file is normal; downloading an unusual volume of files in the two weeks after submitting a resignation is a pattern, and no individual event in it is a violation.

**The HR connector is what makes it work**, and it is the part most often not connected — leaving the tool correlating technical signals without the context that makes them meaningful.

## Privacy is designed in, and it is not optional

**Pseudonymisation** shows analysts anonymised usernames until an investigation is escalated. Reviewers are a **scoped role**, not general security staff. And the audit trail records who de-anonymised whom.

In many jurisdictions this is a legal requirement rather than a nicety, and deployment typically needs **works council or employee representative consultation**. Treating insider risk as a purely technical rollout is how the programme gets stopped.

## Communication compliance addresses a different problem

It monitors messages — Teams, Exchange, and third-party sources — against policies covering **regulatory obligations** (undisclosed conflicts, unmonitored channels in financial services) and **conduct** (harassment, threats).

The practical reality is **volume and false positives**. A policy on offensive language will surface a great deal of ordinary workplace conversation, so it needs tuning, a scoped reviewer population, and an escalation path involving HR and legal rather than security operations.

**Reviewer capacity is the binding constraint.** A policy generating more alerts than the reviewers can process produces a queue nobody reads, which is worse than no policy because it creates a record of unreviewed detections.

## Compliance Manager is a different kind of tool entirely

It maps your tenant configuration against regulatory frameworks — ISO 27001, NIST, GDPR, sector-specific — and produces a score with recommended improvement actions.

What it is genuinely good at: **translating a framework control into a specific tenant setting**, which is otherwise slow manual work.

Where it misleads: **the score is not compliance**. It weights actions Microsoft can assess, so a high score with unimplemented non-technical controls is entirely possible — and many controls in any framework are procedural rather than technical. Reporting the score to a board as a compliance position overstates what it measures.

Used properly it is a **work list generator**, not an assurance instrument.

## What these share

All three produce findings a security team is the wrong owner for. Insider risk and communication compliance escalate to HR and legal; Compliance Manager actions belong to control owners. **Deploying them without those relationships agreed produces alerts nobody is authorised to act on.**

## Architecture and flow

```mermaid
flowchart TD
    W["All three address what other tooling does not"] --> W1["Risk from people who are LEGITIMATELY AUTHORISED"]
    W1 --> W2["Access control cannot help when access was granted correctly"]
    W --> W3["All require E5 or the compliance add-on"]
    W3 --> W4["A design constraint, not a footnote"]
    I["INSIDER RISK works on SEQUENCES, not events"] --> I1["Correlates downloads, USB, cloud uploads"]
    I1 --> I2["...and HR INDICATORS such as a resignation date"]
    I --> I3["The interesting pattern is a SEQUENCE"]
    I3 --> I4["Downloading a file is normal"]
    I4 --> I5["Unusual volume two weeks after resigning is a pattern"]
    I5 --> I6["No individual event in it is a violation"]
    I --> I7["The HR CONNECTOR is what makes it work"]
    I7 --> I8["And it is the part most often not connected"]
    I8 --> I9["Leaving technical signals with no meaningful context"]
    P["PRIVACY is designed in, and not optional"] --> P1["Pseudonymisation until an investigation escalates"]
    P --> P2["Reviewers are a SCOPED role, not general security staff"]
    P --> P3["Audit trail records who de-anonymised whom"]
    P --> P4["In many jurisdictions a LEGAL requirement"]
    P4 --> P5["Deployment needs works council consultation"]
    P5 --> P6["Treating it as a technical rollout is how it gets stopped"]
    C["COMMUNICATION COMPLIANCE - a different problem"] --> C1["Monitors Teams, Exchange and third-party messages"]
    C1 --> C2["REGULATORY: undisclosed conflicts, unmonitored channels"]
    C1 --> C3["CONDUCT: harassment, threats"]
    C --> C4["The reality is VOLUME and FALSE POSITIVES"]
    C4 --> C5["Offensive-language policy surfaces ordinary conversation"]
    C5 --> C6["Needs tuning, scoped reviewers, HR and legal escalation"]
    C --> C7["REVIEWER CAPACITY is the binding constraint"]
    C7 --> C8["More alerts than reviewers = a queue nobody reads"]
    C8 --> C9["Worse than no policy - a record of unreviewed detections"]
    M["COMPLIANCE MANAGER is a different kind of tool"] --> M1["Maps tenant config against frameworks"]
    M1 --> M2["ISO 27001 · NIST · GDPR · sector-specific"]
    M --> M3["GOOD AT: translating a control into a specific tenant setting"]
    M3 --> M4["Otherwise slow manual work"]
    M --> M5["MISLEADS: THE SCORE IS NOT COMPLIANCE"]
    M5 --> M6["Weights actions Microsoft can assess"]
    M6 --> M7["High score with unimplemented non-technical controls is possible"]
    M7 --> M8["Many framework controls are procedural, not technical"]
    M8 --> M9["Reporting the score to a board OVERSTATES what it measures"]
    M --> M10["Use it as a WORK LIST GENERATOR, not assurance"]
    S{"What all three share"} --> S1["Findings a SECURITY TEAM is the wrong owner for"]
    S1 --> S2["Insider risk and comms compliance -> HR and legal"]
    S1 --> S3["Compliance Manager actions -> control owners"]
    S --> S4["Deploy without those relationships agreed..."]
    S4 --> S5["...and you produce alerts nobody is authorised to act on"]
```

## Commands

### Command 1

Confirm the compliance entitlements exist, since all three capabilities require E5 or the add-on

```text
Get-MgSubscribedSku | Where-Object { $_.ServicePlans.ServicePlanName -match "INSIDER_RISK|M365_ADVANCED_AUDITING" } | Select-Object SkuPartNumber
```

### Command 2

List insider risk policies and which scenario template each uses

```text
Get-InsiderRiskPolicy | Select-Object Name, Enabled, InsiderRiskScenario, CreatedBy
```

### Command 3

Check whether the HR connector is configured, since it is what supplies the context that makes signals meaningful

```text
Get-InsiderRiskPolicy | Select-Object Name, @{n='HRConnector';e={$_.HRDataConnector}}; Get-DataConnector | Where-Object Type -match "HR"
```

### Command 4

Verify pseudonymisation and the scoped reviewer role group, both of which are frequently legal requirements

```text
Get-PolicyConfig | Select-Object -ExpandProperty InsiderRiskAnonymization 2>$null; Get-RoleGroup | Where-Object Name -match "Insider Risk" | Select-Object Name, Members
```

### Command 5

Read communication compliance policies with their reviewer list and population scope

```text
Get-SupervisoryReviewPolicyV2 | Select-Object Name, Enabled, Reviewers, @{n='Scope';e={$_.Users.Count}}
```

### Command 6

Inspect the matching conditions, which is where false-positive volume originates and is tuned

```text
Get-SupervisoryReviewRule | Select-Object Name, Policy, Condition | Select-Object -First 10
```

### Command 7

Review compliance alerting configuration alongside the policies that generate it

```text
Get-ComplianceSecurityFilter 2>$null; Get-ProtectionAlert | Where-Object Category -match "Compliance" | Select-Object Name, Severity, Disabled | Select-Object -First 10
```

## Automation scripts

### assess-purview-governance.py

```python
#!/usr/bin/env python3
"""Assesses Purview insider risk, communication compliance and Compliance Manager against
the things that determine whether they work, none of which is the configuration itself.

  HR CONNECTOR. Insider risk works on sequences rather than events - downloading a file is
  normal, downloading an unusual volume in the two weeks after submitting a resignation is
  a pattern, and no individual event in it is a violation. The HR connector supplies the
  context that makes the sequence meaningful, and it is the part most often not connected.

  REVIEWER CAPACITY. A communication compliance policy generating more alerts than the
  reviewers can process produces a queue nobody reads - which is worse than no policy,
  because it creates a documented record of detections that were never reviewed.

  OWNERSHIP. All three produce findings a security team is the wrong owner for. Insider
  risk and communication compliance escalate to HR and legal; Compliance Manager actions
  belong to control owners. Deployed without those relationships agreed, they produce
  alerts nobody is authorised to act on.

And it refuses to treat the Compliance Manager score as a compliance position, because the
score weights actions Microsoft can assess - so a high score alongside unimplemented
procedural controls is entirely possible.

Input CSV:
    capability,enabled,hr_connector,pseudonymised,reviewers,alerts_per_week,escalation_owner
    insider-risk,yes,no,yes,3,40,security
    comms-compliance,yes,,yes,2,600,
    compliance-manager,yes,,,0,0,security

Usage:
    python3 assess-purview-governance.py purview.csv --review-minutes 6
"""
import argparse
import csv
import sys

WRONG_OWNERS = {"security", "soc", "secops", "it", "infrastructure"}


def truthy(v):
    return (v or "").strip().lower() in ("yes", "y", "true", "1")


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("csvfile")
    ap.add_argument("--review-minutes", type=float, default=6.0,
                    help="minutes a reviewer needs per alert")
    ap.add_argument("--reviewer-hours-week", type=float, default=6.0,
                    help="hours per week each reviewer can actually give this")
    args = ap.parse_args()

    try:
        with open(args.csvfile, newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no capabilities listed", file=sys.stderr)
        return 1

    exit_code = 0

    for r in rows:
        cap = (r.get("capability") or "?").strip().lower()
        enabled = truthy(r.get("enabled"))
        owner = (r.get("escalation_owner") or "").strip().lower()
        try:
            reviewers = int(r.get("reviewers") or 0)
            alerts = float(r.get("alerts_per_week") or 0)
        except ValueError:
            reviewers, alerts = 0, 0.0

        print("%s  enabled=%s" % (cap, "yes" if enabled else "no"))
        if not enabled:
            print("    not deployed\n")
            continue

        if cap == "insider-risk":
            if not truthy(r.get("hr_connector")):
                print("    NO HR CONNECTOR. Insider risk works on sequences rather than events,")
                print("    and the HR indicators - a resignation date above all - are what make a")
                print("    sequence meaningful. Without it the tool correlates technical signals")
                print("    with no context, which is where the false positives come from.")
                exit_code = 1
            if not truthy(r.get("pseudonymised")):
                print("    PSEUDONYMISATION DISABLED. Analysts see real usernames before an")
                print("    investigation is escalated. In many jurisdictions this is a legal")
                print("    requirement rather than a preference, and deploying without it - and")
                print("    without works council or employee representative consultation - is how")
                print("    the programme gets stopped rather than tuned.")
                exit_code = 1

        if cap in ("insider-risk", "comms-compliance") and alerts > 0:
            capacity = reviewers * args.reviewer_hours_week * 60.0 / args.review_minutes
            print("    alerts/week %.0f   reviewer capacity %.0f" % (alerts, capacity))
            if capacity < alerts:
                print("    OVER CAPACITY by %.0f alert(s) per week." % (alerts - capacity))
                print("    A policy generating more alerts than reviewers can process produces a")
                print("    queue nobody reads - which is worse than no policy at all, because it")
                print("    creates a documented record of detections that were never reviewed.")
                print("    Tune the policy or add reviewers; do not simply let it run.")
                exit_code = 1

        if cap in ("insider-risk", "comms-compliance"):
            if not owner:
                print("    NO ESCALATION OWNER RECORDED.")
                exit_code = 1
            elif owner in WRONG_OWNERS:
                print("    ESCALATION OWNER IS '%s'. These findings concern conduct and" % owner)
                print("    employment, so they escalate to HR and legal rather than to security")
                print("    operations. A security team is not authorised to act on them, and")
                print("    deploying without that relationship agreed produces alerts nobody can")
                print("    do anything with.")
                exit_code = 1

        if cap == "compliance-manager":
            print("    Compliance Manager is a WORK LIST GENERATOR, not an assurance instrument.")
            print("    It is genuinely good at translating a framework control into a specific")
            print("    tenant setting, which is otherwise slow manual work. But the score is not")
            print("    compliance: it weights the actions Microsoft can assess, so a high score")
            print("    alongside unimplemented procedural controls is entirely possible - and")
            print("    many controls in any framework are procedural rather than technical.")
            print("    Reporting the score to a board as a compliance position overstates what")
            print("    it measures.")
            if owner in WRONG_OWNERS:
                print("    Improvement actions belong to CONTROL OWNERS rather than to '%s'." % owner)
                exit_code = 1
        print()

    print("All three address risk from people who are legitimately authorised - which is")
    print("precisely what access control cannot help with, because the access was granted")
    print("correctly. That is also why the escalation path matters more than the detection.")
    return exit_code


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Deploy insider risk and communication compliance with the privacy and ownership controls in place, and demonstrate why reviewer capacity binds.

### Steps

1. Confirm the tenant holds the compliance entitlements these capabilities require.
2. Create an insider risk policy from a departing-employee template.
3. Attempt to interpret findings without the HR connector configured.
4. Configure the HR connector and compare what the same signals now produce.
5. Verify pseudonymisation is active and confirm analysts see anonymised names.
6. Escalate a case and confirm the de-anonymisation is recorded in the audit trail.
7. Create a communication compliance policy on offensive language and measure alert volume for a week.
8. Calculate reviewer capacity against that volume and identify the shortfall.
9. Tune the policy and re-measure.
10. Open Compliance Manager, pick one improvement action, and identify who owns it.

### Validation

The HR connector demonstrably changes what the same technical signals mean.,Pseudonymisation hides identity until escalation and the de-anonymisation is auditable.,Reviewer capacity is calculated against real alert volume rather than assumed.,The Compliance Manager action is assigned to a control owner rather than to security.

## Operational automation

## Automating governance capability assurance

**Alert when the HR connector stops delivering.** Insider risk degrades to uncontextualised technical signals without it, and nothing about the policy indicates the context is missing.

**Report alert volume against reviewer capacity weekly.** A policy generating more than reviewers can process creates a record of unreviewed detections, which is a worse position than not deploying it.

**Verify pseudonymisation and reviewer role scoping continuously.** Both are legal requirements in many jurisdictions rather than preferences, and both are single settings that can be changed by anyone with the role.

**Never automate the Compliance Manager score into a report.** It weights what Microsoft can assess, so publishing it as a compliance position overstates what it measures — the improvement actions are the useful output.

## Troubleshooting

### Scenario 1: Insider risk produces high alert volume with little signal

**Likely cause:** The HR connector is not configured, so technical signals are correlated with no context

**Resolution:** Connect HR data — the resignation date in particular is what turns an ordinary download into a meaningful sequence

### Scenario 2: An insider risk deployment was halted by employee representatives

**Likely cause:** It was treated as a technical rollout without consultation, and pseudonymisation may not have been enabled

**Resolution:** Enable pseudonymisation, scope the reviewer role, and consult works councils before deployment; in many jurisdictions this is a legal requirement

### Scenario 3: A communication compliance queue is growing and unreviewed

**Likely cause:** Alert volume exceeds reviewer capacity, which is the binding constraint on this capability

**Resolution:** Tune the policy or add reviewers; an unreviewed queue is a documented record of detections nobody examined

### Scenario 4: Findings were raised and nobody could act on them

**Likely cause:** The escalation path routes to security operations, which is not authorised to act on conduct or employment matters

**Resolution:** Agree HR and legal ownership before deployment; the escalation path matters more than the detection quality

### Scenario 5: A high Compliance Manager score coexists with audit findings

**Likely cause:** The score weights actions Microsoft can assess, and many framework controls are procedural rather than technical

**Resolution:** Use it as a work list generator; reporting the score as a compliance position overstates what it measures

### Scenario 6: A capability could not be enabled at all

**Likely cause:** These require E5 or the compliance add-on

**Resolution:** Confirm licensing before designing around them; this is a design constraint rather than a footnote

## Interview questions

### 1. What problem do these tools address that other security tooling does not?

Risk originating from people who are legitimately authorised. An access control cannot help you when the access was granted correctly — the person is supposed to be able to read those files, and everything they do looks permitted because it is. Insider risk management addresses that by working on sequences rather than events: downloading a file is entirely normal, but downloading an unusual volume of files in the two weeks after submitting a resignation is a pattern, and no individual event within it is a violation. That framing is the whole value. The corollary is that the HR connector is what makes it work, because the resignation date is the signal that turns ordinary activity into a meaningful sequence — and it is the part most often left unconnected, which leaves the tool correlating technical signals with no context and generating noise.

### 2. Why is privacy design not optional here?

Because in many jurisdictions it is a legal requirement rather than a good practice, and because getting it wrong stops the programme rather than degrading it. Pseudonymisation shows analysts anonymised usernames until an investigation is formally escalated, reviewers are a scoped role rather than general security staff, and the audit trail records who de-anonymised whom and when. Beyond the technical controls, deployment typically requires works council or employee representative consultation — this is monitoring of employees, and treating it as a purely technical rollout is how organisations find the whole capability suspended after it has been built. I would sequence the consultation before the configuration rather than after it, because the alternative is doing the work twice or not at all.

### 3. What limits communication compliance in practice?

Reviewer capacity, and it binds much earlier than people expect. A policy on offensive language will surface a substantial amount of ordinary workplace conversation, so the volume is high and the false positive rate is high with it. If the policy generates more alerts than the reviewers can actually process, you get a queue nobody reads — and that is genuinely worse than not deploying the policy, because you have now created a documented record of detections that were never reviewed, which is a difficult position in any subsequent investigation or legal proceeding. So I would calculate capacity against expected volume before enabling anything, tune the policy down to what can be reviewed, and treat reviewer time as the constraint the design has to fit rather than something to be found later.

### 4. How should Compliance Manager be used?

As a work list generator, not as an assurance instrument. What it is genuinely good at is translating a framework control into a specific tenant setting — telling you that this ISO or NIST control maps to these particular configuration items — and that is otherwise slow manual work that requires someone who knows both the framework and the platform. Where it misleads is the score. The score weights actions Microsoft can assess, which means it is heavily technical, and many controls in any framework are procedural — training, documented processes, third-party management. So a high score coexisting with unimplemented procedural controls is entirely normal, and reporting that score to a board as a compliance position materially overstates what it measures. The improvement actions are the useful output; the number is not.

## Certification alignment

- Microsoft Information Protection Administrator (SC-400) — insider risk and compliance
- Microsoft Security, Compliance and Identity Fundamentals (SC-900)
- Microsoft Cybersecurity Architect Expert (SC-100) — governance and risk
- ISACA CRISC — insider risk and control monitoring

## References

- Microsoft Learn: Purview Insider Risk Management policies and HR connector
- Microsoft Learn: Communication Compliance policy configuration
- Microsoft Learn: Compliance Manager improvement actions and scoring
- Microsoft: privacy controls and pseudonymisation in insider risk

## Suggested video search

Microsoft Purview insider risk management HR connector pseudonymisation communication compliance policy tuning reviewer capacity Compliance Manager score improvement actions

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
