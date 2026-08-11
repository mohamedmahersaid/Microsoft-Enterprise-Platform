---
id: 'ms-licensing-ea-csp-mca'
title: 'Microsoft Enterprise Agreement CSP and MCA Licensing Agreements and True-Up'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft 365 Workplace and Commercial Models'
branch: 'Agreements, Licence Models and Support'
---

# Microsoft Enterprise Agreement CSP and MCA Licensing Agreements and True-Up

**Level:** Advanced
**Tree:** [Microsoft 365 Workplace and Commercial Models](../README.md)
**Branch:** [Agreements, Licence Models and Support](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Microsoft Enterprise Agreement, CSP and MCA Agreements

The agreement an organisation sits under decides what it can buy, at what price, on what commitment, and how a mistake is corrected. Architects who do not know which one applies design things the organisation cannot buy the way they assumed.

## The three vehicles

**Enterprise Agreement (EA)** — a three-year commitment with an organisation-wide minimum, historically the default for large estates. It fixes pricing for the term and settles growth annually at **true-up**. Its defining property is the commitment: you agree a floor and pay it whether or not you consume it.

**Cloud Solution Provider (CSP)** — bought through a partner, monthly or annual, no organisation-wide commitment. Flexible and typically more expensive per unit, and the partner sits between you and Microsoft for support and billing. That intermediation is the part architects miss: escalation paths and credit terms run through the partner.

**Microsoft Customer Agreement (MCA)** — the modern direct vehicle, evergreen rather than term-based, with commitment expressed separately as an Azure consumption commitment (**MACC**) rather than baked into the agreement.

Estates commonly hold **more than one at once** — EA for on-premises server licensing, CSP for a subsidiary, MCA for Azure. Which one a given purchase lands on is often decided by whoever raised the request.

## True-up is the mechanism that surprises people

Under an EA, licences added during the year are reconciled annually. Two consequences follow.

Adding users or servers mid-year does not produce an immediate cost signal, so **growth is invisible until true-up**. A project that deployed two hundred servers in March produces a bill the following anniversary, attributed to nobody.

And true-up is **one-directional**: it counts additions. Reducing consumption mid-term does not reduce the commitment. Decommissioning does not refund; at best it avoids future growth. That asymmetry is why over-committing is materially worse than under-committing.

## Where this reaches architecture

**A design that adds licensed components has a cost that appears later**, in a different budget, under a different owner. The architect is usually the only person who can see it at design time.

**Server versus subscription licensing changes the deployment decision.** A workload licensed per core, per server, or per named user produces different answers about consolidation, scaling and DR — a passive DR node may be free under one model and fully licensed under another.

**Agreement type constrains where a product may run.** Some entitlements apply on-premises only; some allow cloud use only with Software Assurance; some prohibit deployment on a competitor's cloud without dedicated hardware.

## The practical discipline

**Know which agreement covers the component you are designing with, before you design with it.** For anything non-trivial, get the entitlement confirmed in writing by whoever owns the agreement — licensing advice given verbally is worth nothing at audit, and Microsoft licensing terms change between product versions in ways that are not obvious from the product name.

## Architecture and flow

```mermaid
flowchart TD
    A["The agreement decides what you can buy and how"] --> A1["Architects who do not know which applies"]
    A1 --> A2["...design things the organisation cannot buy that way"]
    E["ENTERPRISE AGREEMENT - 3-year term"] --> E1["Organisation-wide minimum commitment"]
    E1 --> E2["Fixed pricing for the term"]
    E1 --> E3["A FLOOR you pay whether consumed or not"]
    E --> E4["Growth settled annually at TRUE-UP"]
    C["CSP - bought through a partner"] --> C1["Monthly or annual, no org-wide commitment"]
    C --> C2["Flexible, typically more expensive per unit"]
    C --> C3["Partner sits between you and Microsoft"]
    C3 --> C4["Escalation and credit terms run THROUGH the partner"]
    M["MCA - modern direct vehicle"] --> M1["Evergreen rather than term-based"]
    M --> M2["Commitment expressed separately as MACC"]
    X{"Estates commonly hold MORE THAN ONE"} --> X1["EA for on-prem servers"]
    X --> X2["CSP for a subsidiary"]
    X --> X3["MCA for Azure"]
    X3 --> X4["Which one a purchase lands on is often decided by whoever raised it"]
    T["TRUE-UP surprises people"] --> T1["Licences added mid-year reconciled ANNUALLY"]
    T1 --> T2["No immediate cost signal - growth invisible until true-up"]
    T2 --> T3["200 servers in March bill next anniversary, attributed to nobody"]
    T --> T4["True-up is ONE-DIRECTIONAL - it counts additions"]
    T4 --> T5["Reducing mid-term does not reduce the commitment"]
    T5 --> T6["Decommissioning does not refund"]
    T6 --> T7["Over-committing is materially worse than under-committing"]
    R["Where it reaches architecture"] --> R1["Licensed components cost LATER, in another budget"]
    R1 --> R2["The architect is often the only one who sees it at design time"]
    R --> R3["Per-core vs per-server vs per-user changes the design"]
    R3 --> R4["A passive DR node: free under one model, fully licensed under another"]
    R --> R5["Agreement type constrains WHERE a product may run"]
    R5 --> R6["On-prem only · cloud use needs SA · competitor cloud needs dedicated hardware"]
    D["The discipline"] --> D1["Know the agreement BEFORE designing with the component"]
    D --> D2["Get entitlement confirmed IN WRITING by the agreement owner"]
    D2 --> D3["Verbal licensing advice is worth nothing at audit"]
    D2 --> D4["Terms change between product versions, invisibly from the name"]
```

## Commands

### Command 1

Identify which agreement type the Azure estate actually sits under rather than assuming

```text
az billing account list --query "[].{name:displayName,type:agreementType,status:agreementType}" --output table
```

### Command 2

Read the agreement term and expiry, which determines when commitment can next be renegotiated

```text
az billing agreement list --query "[].{name:name,category:category,effective:effectiveDate,expiry:expirationDate}" --output table
```

### Command 3

Enumerate EA enrollment accounts to find where subscriptions are attached and who owns them

```text
az billing enrollment-account list --query "[].{name:name,principal:principalName}" --output table
```

### Command 4

Compare configured budgets against the commitment floor that is payable regardless of consumption

```text
az consumption budget list --query "[].{name:name,amount:amount,grain:timeGrain,notify:notifications}" --output table
```

### Command 5

Count enabled users by department, which is the population that drives per-user licence true-up

```text
Get-ADUser -Filter "Enabled -eq 'True'" -Properties Department | Group-Object Department | Select-Object Count, Name
```

### Command 6

Compare consumed against purchased licence units, which is the gap that settles at true-up

```text
Get-MgSubscribedSku | Select-Object SkuPartNumber, @{n='Consumed';e={$_.ConsumedUnits}}, @{n='Enabled';e={$_.PrepaidUnits.Enabled}}
```

### Command 7

Find SKUs already over-consumed, which is unbilled growth accruing to the next anniversary

```text
Get-MgSubscribedSku | Where-Object { $_.ConsumedUnits -gt $_.PrepaidUnits.Enabled } | Select-Object SkuPartNumber, ConsumedUnits
```

## Automation scripts

### forecast-true-up-exposure.py

```python
#!/usr/bin/env python3
"""Forecasts true-up exposure from consumption growth, and separates the two directions
because they are NOT symmetric.

True-up counts additions. Licences added during the year are reconciled annually, so
growth produces no immediate cost signal - a project that deployed two hundred servers
in March bills the following anniversary, attributed to nobody. Reducing consumption
mid-term does not reduce the commitment: decommissioning does not refund, it only
avoids future growth. That asymmetry is why over-committing is materially worse than
under-committing.

Input CSV:
    sku,purchased,consumed_jan,consumed_now,months_elapsed
    M365-E5,4000,3820,4310,7
    WinSvr-DC-Core,2400,2400,2960,7

Usage:
    python3 forecast-true-up-exposure.py licences.csv --unit-cost costs.csv
"""
import argparse
import csv
import sys


def load_costs(path):
    if not path:
        return {}
    try:
        with open(path, newline="", encoding="utf-8") as fh:
            return dict((r["sku"], float(r["unit_cost"])) for r in csv.DictReader(fh))
    except (OSError, KeyError, ValueError) as exc:
        print("error reading costs: %s" % exc, file=sys.stderr)
        sys.exit(1)


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("csvfile")
    ap.add_argument("--unit-cost", help="CSV of sku,unit_cost for money figures")
    ap.add_argument("--term-months", type=int, default=12)
    args = ap.parse_args()

    costs = load_costs(args.unit_cost)
    try:
        with open(args.csvfile, newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no SKUs listed", file=sys.stderr)
        return 1

    total_exposure = 0.0
    stranded = []
    print("TRUE-UP EXPOSURE AT ANNIVERSARY")
    for r in rows:
        try:
            purchased = int(r["purchased"])
            start = int(r["consumed_jan"])
            now = int(r["consumed_now"])
            months = int(r["months_elapsed"])
        except (KeyError, ValueError):
            print("error: bad numbers for %r" % r.get("sku"), file=sys.stderr)
            return 1
        if months <= 0:
            print("error: months_elapsed must be positive for %r" % r.get("sku"), file=sys.stderr)
            return 1

        rate = (now - start) / float(months)
        projected = now + rate * (args.term_months - months)
        over = max(0.0, projected - purchased)
        unit = costs.get(r["sku"])
        money = ""
        if unit is not None:
            total_exposure += over * unit
            money = "  %12.0f" % (over * unit)

        print("  %-20s purchased %6d  now %6d  projected %8.0f  true-up %7.0f%s"
              % (r["sku"][:20], purchased, now, projected, over, money))

        if now < purchased:
            stranded.append((r["sku"], purchased - now))

    if costs:
        print("\n  total projected true-up cost  %.0f" % total_exposure)

    if stranded:
        print("\nUNDER-CONSUMED SKUs (%d)" % len(stranded))
        for sku, n in stranded:
            print("  %-20s %6d licences purchased and unused" % (sku[:20], n))
        print("  These do NOT reduce at true-up. True-up is one-directional: it counts")
        print("  additions. Reducing consumption mid-term does not reduce the commitment,")
        print("  and decommissioning does not refund - at best it avoids future growth.")
        print("  This asymmetry is why over-committing costs more than under-committing.")

    print("\nGrowth produces no immediate cost signal under an EA, so the project that adds")
    print("the licences and the budget that pays for them are usually different owners.")
    print("The architect is often the only person who can see the cost at design time.")
    print("Confirm entitlement IN WRITING with the agreement owner before designing with a")
    print("licensed component - verbal licensing advice is worth nothing at audit.")
    return 1 if total_exposure > 0 or stranded else 0


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Establish which agreement governs a real estate, then demonstrate that growth carries no immediate cost signal and that reduction does not reverse it.

### Steps

1. Identify the billing account agreement type and record its term and expiry.
2. Determine whether more than one agreement vehicle is in use across the organisation.
3. For one licensed product, establish which agreement its entitlement comes from.
4. Compare consumed against purchased units for the main subscription SKUs.
5. Identify any SKU already consuming more than purchased and calculate the accrued exposure.
6. Add a user to a licensed group and confirm no immediate billing event occurs.
7. Remove a licence and confirm the commitment does not decrease.
8. Project consumption growth to the anniversary and forecast the true-up quantity.
9. For one product, establish whether its entitlement permits deployment on a non-Microsoft cloud.
10. Request written confirmation of one non-obvious entitlement from the agreement owner.

### Validation

The agreement type is read from the billing account rather than assumed.,Adding a licence produces no immediate cost signal, demonstrating the true-up lag.,Removing a licence is shown not to reduce the commitment.,A written entitlement confirmation exists for at least one non-obvious case.

## Operational automation

## Automating licence position tracking

**Reconcile consumed against purchased units on a schedule and forecast to the anniversary.** Under an EA, growth generates no cost signal until true-up, so the only early warning is a consumption trend nobody is otherwise watching.

**Alert on any SKU crossing its purchased count.** From that moment the organisation is accruing an unbilled liability, and the project responsible is usually still running and still able to change course.

**Track which agreement each subscription is attached to.** Estates routinely hold EA, CSP and MCA simultaneously, and which one a purchase lands on is frequently decided by whoever raised the request rather than by design.

**Do not automate entitlement interpretation.** Licensing terms change between product versions in ways that are not visible from the product name, and a script that asserts an entitlement gives false confidence at exactly the moment written confirmation is what matters.

## Troubleshooting

### Scenario 1: A large unbudgeted licensing bill arrived at the agreement anniversary

**Likely cause:** Licences added during the year reconcile annually under an EA, so mid-year growth produces no cost signal

**Resolution:** Forecast consumption to the anniversary continuously; the project that adds the licences and the budget that pays for them are usually different owners

### Scenario 2: Decommissioning a large workload did not reduce the licence bill

**Likely cause:** True-up is one-directional — it counts additions, and reducing consumption mid-term does not reduce the commitment

**Resolution:** Plan reductions to land at term renewal, which is the only point the commitment is renegotiable; mid-term decommissioning avoids future growth rather than producing a refund

### Scenario 3: A support escalation stalled because Microsoft would not engage directly

**Likely cause:** The subscription is under CSP, so the partner sits between the organisation and Microsoft for support and billing

**Resolution:** Route escalation through the partner and establish the escalation path before an incident rather than during one

### Scenario 4: A design was rejected late because the licence did not permit that deployment

**Likely cause:** Entitlement was assumed from the product name; some entitlements are on-premises only, some require Software Assurance for cloud use, and some prohibit deployment on a competitor cloud without dedicated hardware

**Resolution:** Confirm entitlement in writing with the agreement owner before designing with the component, since terms change between product versions invisibly

### Scenario 5: Two parts of the organisation paid different prices for the same product

**Likely cause:** One purchase landed under CSP and the other under EA, decided by whoever raised the request rather than by design

**Resolution:** Maintain a mapping of which agreement covers which product family, and route purchases deliberately

### Scenario 6: A commitment was set from a forecast that then did not materialise

**Likely cause:** The commitment is a floor payable regardless of consumption and was sized on an optimistic growth plan

**Resolution:** Size commitment conservatively — over-committing is materially worse than under-committing because the shortfall is paid in full and cannot be recovered

## Interview questions

### 1. What are the differences between EA, CSP and MCA?

They differ on commitment, term and who sits between you and Microsoft. An Enterprise Agreement is a three-year term with an organisation-wide minimum commitment; it fixes pricing for the term and settles growth annually at true-up, and the commitment is a floor you pay whether or not you consume it. CSP is bought through a partner, monthly or annual, with no organisation-wide commitment — more flexible, typically more expensive per unit, and the partner sits between you and Microsoft for support and billing, which matters more than people expect because escalation paths and credit terms run through them. MCA is the modern direct vehicle, evergreen rather than term-based, with commitment expressed separately as an Azure consumption commitment rather than baked into the agreement. The practical point is that most estates hold more than one at once — EA for on-premises servers, CSP for a subsidiary, MCA for Azure — and which one a given purchase lands on is often decided by whoever raised the request.

### 2. Why does true-up surprise people?

Because it is delayed and one-directional, and both properties break the intuition that cost follows usage. Under an EA, licences added during the year are reconciled at the anniversary, so adding two hundred servers in March produces no cost signal at all until the following year — and by then the project is closed and the bill is attributed to nobody. That is the delay. The asymmetry is worse: true-up counts additions. Reducing consumption mid-term does not reduce the commitment, and decommissioning does not refund; at best it avoids future growth. So an organisation that over-committed pays the shortfall in full with no route to recover it, while one that under-committed simply trues up. That is why I would size a commitment conservatively — the two errors are not equally costly.

### 3. How does licensing reach architecture decisions?

Three ways, and all of them arrive before the technical comparison. First, licence model changes the deployment shape: per-core, per-server and per-named-user produce genuinely different answers about consolidation, scaling and DR — a passive DR node can be free under one model and fully licensed under another, which can invert a resilience design. Second, entitlement constrains where a product may run: some are on-premises only, some permit cloud use only with Software Assurance, and some prohibit deployment on a competitor cloud without dedicated hardware. Third, a design that adds licensed components creates a cost that appears later, in a different budget, under a different owner — and at design time the architect is usually the only person in the room who can see it coming.

### 4. What would you do before designing with a licensed Microsoft component?

Establish which agreement covers it and get the entitlement confirmed in writing by whoever owns that agreement. Not because I distrust colleagues, but because Microsoft licensing terms change between product versions in ways that are entirely invisible from the product name, and the person answering is usually remembering the terms from the last version they dealt with. Verbal licensing advice is worth nothing at audit, and a licensing audit is the point at which the assumption gets tested. I would also resist automating the interpretation — reconciling consumed against purchased units is worth scripting, but a script that asserts an entitlement gives false confidence at exactly the moment written confirmation is what actually protects the organisation.

## Certification alignment

- Microsoft Azure Fundamentals (AZ-900) — pricing, agreements and support plans
- Microsoft 365 Fundamentals (MS-900) — licensing and subscription models
- FinOps Certified Practitioner — commitment and rate optimisation
- Azure Solutions Architect Expert (AZ-305) — cost governance in design

## References

- Microsoft Product Terms and Licensing Documentation
- Microsoft Customer Agreement overview
- Microsoft Cloud Solution Provider programme documentation
- Microsoft Enterprise Agreement true-up guidance

## Suggested video search

Microsoft Enterprise Agreement true-up CSP partner MCA Microsoft Customer Agreement volume licensing MACC commitment

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
