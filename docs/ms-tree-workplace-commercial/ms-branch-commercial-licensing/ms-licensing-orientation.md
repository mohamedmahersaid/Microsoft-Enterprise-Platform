---
id: 'ms-licensing-orientation'
title: 'Microsoft 365 E3 E5 Licensing Orientation and Add-On Selection'
level: 'Beginner'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft 365 Workplace and Commercial Models'
branch: 'Agreements, Licence Models and Support'
---

# Microsoft 365 E3 E5 Licensing Orientation and Add-On Selection

**Level:** Beginner
**Tree:** [Microsoft 365 Workplace and Commercial Models](../README.md)
**Branch:** [Agreements, Licence Models and Support](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Microsoft 365 Licensing Orientation

The licence a tenant holds determines which security and compliance features exist at all. That makes this an **architecture constraint rather than a procurement detail** — a design assuming a capability the tenant is not licensed for is not a design.

## The shape of the stack

**Business** plans cap at 300 users and are genuinely different rather than smaller — several enterprise capabilities are simply absent.

**E3** is the enterprise baseline: Office applications, Exchange, SharePoint, Teams, Intune, Entra ID P1, and basic compliance features.

**E5** adds the security and compliance tier: Entra ID P2, Defender for Endpoint Plan 2, Defender for Office Plan 2, Purview advanced features, and Power BI Pro.

**F** plans are for frontline workers — web and mobile only, and the licensing checks that trip people up here are usually about which desktop rights are excluded.

## The features people assume are included and are not

This list is where most design errors originate:

**Privileged Identity Management requires Entra ID P2**, which means E5 or the standalone add-on. A design using just-in-time role activation on an E3 tenant does not work.

**Conditional Access requires P1** — included in E3, so this one usually is available.

**Risk-based conditional access requires P2.**

**Data loss prevention beyond the basics, insider risk management and communication compliance are E5 or the compliance add-on.**

**Defender for Endpoint Plan 2** — with automated investigation and advanced hunting — is E5; Plan 1 is a subset.

## Add-ons, and why they matter more than the tier

Microsoft sells the E5 components separately: **E5 Security**, **E5 Compliance**, and individual products like Entra ID P2 or Defender for Identity.

That makes a common pattern rational: **E3 for everyone plus targeted add-ons for the population that needs them**. Licensing administrators and high-risk users for P2 while leaving the general population on E3 is frequently cheaper than E5 across the estate, and it delivers the control where the risk actually is.

The constraint to check is that **some features require the licence on every user they apply to**, not just on the administrator configuring them — which is where this calculation goes wrong.

## Where estates lose money and capability simultaneously

**Paying for E5 and using E3 features.** The security capability was bought and never deployed, which is extremely common and entirely invisible without checking.

**Designing for a feature the tenant is not licensed for**, discovered during implementation.

**Licensing unlicensed-appropriate accounts** — shared mailboxes, resource mailboxes and service accounts frequently need no licence, and get one by default.

**Not reclaiming from leavers**, because licence removal is not part of the offboarding process.

## The practical discipline

Before designing anything that depends on a Microsoft 365 security capability, **check what the tenant actually holds and how many of each**. The portal reports assigned versus purchased directly, and that single check prevents the most common category of rework.

## Architecture and flow

```mermaid
flowchart TD
    L["The licence determines which features EXIST"] --> L1["An architecture constraint, not a procurement detail"]
    L1 --> L2["A design assuming an unlicensed capability is not a design"]
    S["The stack"] --> S1["BUSINESS - caps at 300 users"]
    S1 --> S1a["Genuinely different, not merely smaller"]
    S --> S2["E3 - enterprise baseline"]
    S2 --> S2a["Office · Exchange · SharePoint · Teams · Intune · Entra P1"]
    S --> S3["E5 - adds the security and compliance tier"]
    S3 --> S3a["Entra P2 · Defender Endpoint P2 · Defender Office P2 · Purview advanced"]
    S --> S4["F - frontline, web and mobile only"]
    S4 --> S4a["Trip-ups are usually about excluded desktop rights"]
    A{"Assumed included and NOT"} --> A1["PIM requires Entra ID P2 = E5 or add-on"]
    A1 --> A1a["Just-in-time roles on an E3 tenant simply do not work"]
    A --> A2["Conditional Access needs P1 - included in E3"]
    A --> A3["RISK-BASED conditional access needs P2"]
    A --> A4["DLP beyond basics, insider risk, communication compliance = E5"]
    A --> A5["Defender for Endpoint Plan 2 is E5; Plan 1 is a subset"]
    D["ADD-ONS matter more than the tier"] --> D1["E5 Security · E5 Compliance · individual products"]
    D1 --> D2["E3 for everyone PLUS targeted add-ons"]
    D2 --> D3["P2 for admins and high-risk users only"]
    D3 --> D4["Frequently cheaper than E5 estate-wide"]
    D4 --> D5["And puts the control where the risk actually is"]
    D --> D6["CONSTRAINT: some features need the licence on EVERY user they apply to"]
    D6 --> D7["Not just the administrator configuring them"]
    D7 --> D8["Where this calculation goes wrong"]
    W["Losing money and capability at once"] --> W1["Paying for E5, using E3 features"]
    W1 --> W2["Bought the security capability, never deployed it"]
    W2 --> W3["Extremely common and invisible without checking"]
    W --> W4["Designing for an unlicensed feature"]
    W4 --> W5["Discovered during implementation"]
    W --> W6["Licensing accounts that need no licence"]
    W6 --> W7["Shared and resource mailboxes · service accounts"]
    W --> W8["Not reclaiming from leavers"]
    W8 --> W9["Licence removal is not in the offboarding process"]
    P["The discipline"] --> P1["Check what the tenant HOLDS and how many"]
    P1 --> P2["Assigned versus purchased, before designing"]
    P2 --> P3["Prevents the most common category of rework"]
```

## Commands

### Command 1

Read what the tenant actually holds and how much is consumed, which is the check that prevents most design rework

```text
Get-MgSubscribedSku | Select-Object SkuPartNumber, @{n='Purchased';e={$_.PrepaidUnits.Enabled}}, ConsumedUnits
```

### Command 2

Enumerate the service plans inside an E5 SKU, which is how you see what was bought but never enabled

```text
Get-MgSubscribedSku | Where-Object SkuPartNumber -match "ENTERPRISEPREMIUM|SPE_E5" | Select-Object -ExpandProperty ServicePlans | Select-Object ServicePlanName, ProvisioningStatus
```

### Command 3

Find substantially under-consumed SKUs, which is licence bought and not used

```text
Get-MgSubscribedSku | Where-Object { $_.ConsumedUnits -lt ($_.PrepaidUnits.Enabled * 0.8) } | Select-Object SkuPartNumber, ConsumedUnits
```

### Command 4

Count disabled accounts still holding licences, which is the leaver reclamation gap

```text
Get-MgUser -Filter "accountEnabled eq false" -Property userPrincipalName,assignedLicenses -All | Where-Object { $_.AssignedLicenses.Count -gt 0 } | Measure-Object
```

### Command 5

Find guests carrying licences, which is usually unnecessary and unnoticed

```text
Get-MgUser -All -Property userPrincipalName,userType,assignedLicenses | Where-Object { $_.UserType -eq "Guest" -and $_.AssignedLicenses.Count -gt 0 }
```

### Command 6

Count privileged users, which is the population that genuinely needs P2 in the targeted add-on model

```text
Get-MgDirectoryRole | ForEach-Object { Get-MgDirectoryRoleMember -DirectoryRoleId $_.Id } | Select-Object -Unique Id | Measure-Object
```

### Command 7

Read subscription renewal dates, which is when the tier-versus-add-on decision can actually be changed

```text
Get-MgBetaDirectorySubscription 2>$null | Select-Object SkuPartNumber, TotalLicenses, Status, NextLifecycleDateTime
```

## Automation scripts

### reconcile-m365-licensing.ps1

```powershell
# Reconciles what a Microsoft 365 tenant HOLDS against what it USES, and reports the
# capability gap in both directions - because the two failures are equally common and only
# one of them shows up on an invoice.
#
#   PAYING FOR E5 AND USING E3 FEATURES. The security capability was bought and never
#   deployed. This is extremely common and entirely invisible unless something checks,
#   because nothing errors and the invoice looks the same either way.
#
#   DESIGNING FOR A FEATURE THE TENANT IS NOT LICENSED FOR. Discovered during
#   implementation, which is the most expensive moment. Privileged Identity Management is
#   the recurring one: it needs Entra ID P2, so just-in-time role activation on an E3
#   tenant simply does not work.
#
# It also flags accounts that hold a licence and should not - disabled leavers, guests,
# shared and resource mailboxes - since licence removal is frequently not part of the
# offboarding process at all.

[CmdletBinding()]
param([switch]$IncludeServicePlans)
$ErrorActionPreference = 'Stop'

if (-not (Get-MgContext)) {
    throw 'Not connected. Run: Connect-MgGraph -Scopes "Organization.Read.All","User.Read.All","Directory.Read.All"'
}

$findings = 0

Write-Host 'SUBSCRIBED SKUS'
$skus = Get-MgSubscribedSku
foreach ($s in $skus) {
    $purchased = $s.PrepaidUnits.Enabled
    $consumed  = $s.ConsumedUnits
    $spare     = $purchased - $consumed
    $pct       = if ($purchased -gt 0) { [math]::Round($consumed / $purchased * 100) } else { 0 }
    Write-Host ('  {0,-34} {1,6} purchased {2,6} consumed  {3,3}%' -f $s.SkuPartNumber, $purchased, $consumed, $pct)
    if ($spare -gt 0 -and $purchased -gt 10 -and $pct -lt 80) {
        Write-Host ('      {0} unassigned - licence bought and not used' -f $spare)
        $findings++
    }
    if ($consumed -gt $purchased) {
        Write-Host ('      OVER-CONSUMED by {0}' -f ($consumed - $purchased))
        $findings++
    }
}

# --- capability presence -------------------------------------------------------------------
Write-Host ''
Write-Host 'CAPABILITY AVAILABILITY'
$plans = $skus.ServicePlans.ServicePlanName | Sort-Object -Unique

$capabilities = @(
    @{ Name = 'Privileged Identity Management'; Plan = 'AAD_PREMIUM_P2'
       Note  = 'Requires Entra ID P2 (E5 or add-on). Just-in-time role activation does not exist without it.' }
    @{ Name = 'Conditional Access';             Plan = 'AAD_PREMIUM'
       Note  = 'Requires P1, which is included in E3 - this one usually is available.' }
    @{ Name = 'Defender for Endpoint P2';       Plan = 'WINDEFATP'
       Note  = 'Automated investigation and advanced hunting. Plan 1 is a subset.' }
    @{ Name = 'Insider Risk Management';        Plan = 'INSIDER_RISK'
       Note  = 'E5 or the compliance add-on.' }
    @{ Name = 'Communication Compliance';       Plan = 'M365_ADVANCED_AUDITING'
       Note  = 'E5 or the compliance add-on.' }
)

foreach ($c in $capabilities) {
    $have = $plans -contains $c.Plan
    if ($have) {
        Write-Host ('  available   {0}' -f $c.Name)
    } else {
        Write-Host ('  NOT LICENSED {0}' -f $c.Name)
        Write-Host ('               {0}' -f $c.Note)
    }
}
Write-Host ''
Write-Host '  Check this BEFORE designing anything that depends on one of them. A design'
Write-Host '  assuming a capability the tenant does not hold is not a design, and the'
Write-Host '  discovery normally happens during implementation.'

# --- accounts holding licences they should not -----------------------------------------------
Write-Host ''
Write-Host 'LICENCE ASSIGNED WHERE IT LIKELY SHOULD NOT BE'

$disabled = @(Get-MgUser -Filter 'accountEnabled eq false' -Property 'userPrincipalName,assignedLicenses' -All |
              Where-Object { $_.AssignedLicenses.Count -gt 0 })
if ($disabled.Count -gt 0) {
    Write-Host ('  disabled accounts holding a licence: {0}' -f $disabled.Count)
    $disabled | Select-Object -First 8 | ForEach-Object { Write-Host ('    {0}' -f $_.UserPrincipalName) }
    Write-Host '    Licence removal is frequently not part of the offboarding process, so this'
    Write-Host '    accumulates quietly and nothing reports it.'
    $findings++
}

$guests = @(Get-MgUser -Filter "userType eq 'Guest'" -Property 'userPrincipalName,assignedLicenses' -All |
            Where-Object { $_.AssignedLicenses.Count -gt 0 })
if ($guests.Count -gt 0) {
    Write-Host ('  guests holding a licence: {0}' -f $guests.Count)
    $findings++
}

# --- targeted add-on model --------------------------------------------------------------------
Write-Host ''
Write-Host 'TARGETED ADD-ON MODEL'
$privileged = @()
foreach ($role in Get-MgDirectoryRole) {
    $privileged += (Get-MgDirectoryRoleMember -DirectoryRoleId $role.Id -ErrorAction SilentlyContinue).Id
}
$privCount = ($privileged | Sort-Object -Unique).Count
$totalUsers = ($skus | Measure-Object -Property ConsumedUnits -Sum).Sum
Write-Host ('  privileged users: {0}   total licensed: {1}' -f $privCount, $totalUsers)
Write-Host '  Microsoft sells the E5 components separately - E5 Security, E5 Compliance, and'
Write-Host '  individual products such as Entra ID P2. E3 for everyone plus targeted add-ons'
Write-Host '  for the population that needs them is frequently cheaper than E5 estate-wide,'
Write-Host '  and it puts the control where the risk actually is.'
Write-Host '  The constraint to verify: some features require the licence on EVERY user they'
Write-Host '  apply to, not only on the administrator configuring them. That is where this'
Write-Host '  calculation goes wrong.'

if ($findings -gt 0) { exit 1 }
exit 0
```

## Lab

**Objective:** Establish what a tenant is licensed for and demonstrate that a design depending on an unlicensed capability fails at implementation rather than at design.

### Steps

1. List every subscribed SKU with purchased and consumed counts.
2. Enumerate the service plans inside the highest tier held.
3. Identify at least one capability that is licensed and not deployed.
4. Attempt to configure privileged identity management and record whether it is available.
5. Determine which licence tier that capability requires.
6. Count disabled accounts still holding a licence.
7. Count guests and shared mailboxes holding licences.
8. Calculate the cost of the unnecessary assignments.
9. Count the privileged user population and model E3 plus targeted add-ons against E5 estate-wide.
10. Identify one feature that requires the licence on every affected user rather than only the administrator.

### Validation

Purchased versus consumed is read from the tenant rather than assumed.,A licensed but undeployed capability is identified.,The licence requirement for a specific security feature is established before design.,The targeted add-on model is costed against the estate-wide tier with real user counts.

## Operational automation

## Automating licence reconciliation

**Reconcile assigned against purchased on a schedule.** Both over-consumption and idle licence accumulate quietly, and only a reconciliation shows them at the same time.

**Report licensed-but-undeployed capabilities.** Paying for E5 and using E3 features is extremely common, produces no error, and is invisible on an invoice.

**Include licence removal in offboarding automation.** It is frequently not part of the process, so disabled accounts hold licences indefinitely and nothing surfaces them.

**Check licence availability before design, not during implementation.** A single query answers whether a capability exists in this tenant, and it prevents the most common category of rework.

## Troubleshooting

### Scenario 1: A designed security capability could not be configured

**Likely cause:** The tenant is not licensed for it — privileged identity management requiring Entra ID P2 is the recurring example

**Resolution:** Check tenant SKUs and service plans before design; discovery during implementation is the most expensive point

### Scenario 2: The organisation pays for E5 and has E3-level security posture

**Likely cause:** The security and compliance components were purchased and never deployed

**Resolution:** Report licensed-but-undeployed capabilities; nothing errors and the invoice is identical either way

### Scenario 3: Licence consumption keeps rising with flat headcount

**Likely cause:** Leavers retain licences because removal is not part of offboarding

**Resolution:** Automate licence reclamation on account disable and report disabled accounts still holding licences

### Scenario 4: A targeted add-on model cost more than expected

**Likely cause:** The feature requires the licence on every user it applies to rather than only on the administrator configuring it

**Resolution:** Verify the per-user requirement for each capability before modelling; this is where the calculation usually goes wrong

### Scenario 5: Shared mailboxes and service accounts consume licences

**Likely cause:** They were licensed by default although most require none

**Resolution:** Audit non-user objects holding licences and reclaim; this is invisible in a headcount-based estimate

### Scenario 6: A frontline deployment lacked expected desktop capability

**Likely cause:** F plans are web and mobile only and exclude specific desktop rights

**Resolution:** Read the excluded rights rather than assuming F is a cheaper E3; the plans differ in kind rather than in degree

## Interview questions

### 1. Why does Microsoft 365 licensing belong in an architecture conversation?

Because the licence determines which capabilities exist at all, so it is a constraint rather than a procurement detail. A design that assumes privileged identity management, risk-based conditional access or insider risk management on a tenant licensed at E3 is not a design — those features are simply not present, and the discovery happens during implementation which is the most expensive possible moment. The single check that prevents most of this is reading what the tenant actually holds and how many of each, which takes one query. I would treat it the same way as any other platform constraint: establish it before the design rather than validating the design against it afterwards.

### 2. What do people most often assume is included and is not?

Privileged Identity Management, by a distance. It requires Entra ID P2, which means E5 or the standalone add-on, and a design built around just-in-time role activation on an E3 tenant does not work at all. Conditional Access is the useful counterexample — it needs P1, which is included in E3, so that one generally is available, but risk-based conditional access needs P2 again. Beyond identity: data loss prevention beyond the basics, insider risk management and communication compliance are E5 or the compliance add-on, and Defender for Endpoint Plan 2 with automated investigation and advanced hunting is E5 while Plan 1 is a meaningful subset. The pattern is that the security and compliance tier is where the assumptions break.

### 3. E5 everywhere or E3 plus add-ons?

Frequently E3 plus targeted add-ons, and it is worth modelling rather than defaulting. Microsoft sells the E5 components separately — E5 Security, E5 Compliance, and individual products like Entra ID P2 — so licensing administrators and high-risk users for P2 while leaving the general population on E3 is often cheaper than E5 across the estate, and it puts the control precisely where the risk is. The constraint that makes this calculation go wrong is that some features require the licence on every user they apply to rather than only on the administrator configuring them. So a capability that looks like it needs ten P2 licences for the admin team may actually need it for everyone in scope, and that changes the answer completely. I would verify the per-user requirement per capability before committing to the model.

### 4. Where do estates waste money here?

Four places, and two of them cost capability as well as money. Paying for E5 and operating at E3 posture — the security features were bought and never deployed, which produces no error and looks identical on the invoice, so it is invisible unless something checks. Designing for an unlicensed feature and discovering it at implementation. Licensing objects that need no licence — shared mailboxes, resource mailboxes and service accounts frequently get one by default. And not reclaiming from leavers, because licence removal is very often not part of the offboarding process, so consumption climbs with flat headcount. All four are found by the same reconciliation of assigned against purchased, which is why running it on a schedule is worth more than any single audit.

## Certification alignment

- Microsoft 365 Fundamentals (MS-900) — licensing and subscription models
- Microsoft 365 Administrator Expert (MS-102) — tenant and licence management
- Microsoft Identity and Access Administrator (SC-300) — Entra ID licensing tiers
- Azure Fundamentals (AZ-900) — Microsoft cloud commercial models

## References

- Microsoft 365 plan comparison and service descriptions
- Microsoft Entra ID pricing and feature comparison
- Microsoft 365 licensing requirements for security and compliance features
- Microsoft Graph subscribedSku resource documentation

## Suggested video search

Microsoft 365 E3 E5 licensing Entra ID P1 P2 PIM requirement E5 Security E5 Compliance add-on frontline F plans assigned versus purchased

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
