---
id: 'ms-powerapps-dataverse'
title: 'Power Apps Dataverse and Low-Code Application Platform Governance'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Power Platform, Dataverse and Low-Code Governance'
branch: 'Application Platform and Conversational Agents'
---

# Power Apps Dataverse and Low-Code Application Platform Governance

**Level:** Advanced
**Tree:** [Power Platform, Dataverse and Low-Code Governance](../README.md)
**Branch:** [Application Platform and Conversational Agents](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Power Apps, Dataverse and Low-Code Platform Governance

The governance problem is created by the default: **Power Platform is enabled in every Microsoft 365 tenant** and users can build and share applications without asking anyone. So the question is never whether to adopt it — it is already in use — but whether what is being built is visible, supportable and inside the data boundary.

## Environments are the unit of governance

An **environment** is a container for apps, flows and data, bound to a region and a security boundary. Three things follow.

Every user gets a **personal default environment** automatically, and it is the worst place for anything real: everyone in the tenant is effectively a maker there, and it is where shadow applications accumulate.

**Environments are the regional boundary.** Data residency is decided at environment creation and an environment cannot be moved between regions, so a residency mistake is a rebuild.

**Dev, test and production should be separate environments** with solutions moved between them, which is the difference between a platform and a collection of individually edited applications.

## Dataverse versus connectors is the architectural fork

**Dataverse** is a managed relational store with a security model — table, column and row-level security, business rules, auditing. It is the right answer when the application owns data.

**Connectors** reach existing systems — SharePoint, SQL, an API. The right answer when the data already lives somewhere with its own governance.

The common mistake is **SharePoint lists as a database**. It works for a form and a hundred rows and degrades badly: no referential integrity, delegation limits that silently return partial results, and throttling at scale. **The silent-partial-results behaviour is the dangerous part** — a delegation warning is a design-time notice, not a runtime error, so an application that worked in testing quietly returns the first 500 records in production.

## Data loss prevention is the control that actually matters

Power Platform **DLP policies** classify connectors as Business, Non-Business or Blocked, and prevent an app or flow from combining connectors across groups.

This is what stops the characteristic incident: a flow that reads from SharePoint and posts to a personal cloud storage or a social platform. Nothing in the tenant blocks that by default; the DLP policy is the control, and it must be applied at the tenant scope, not per environment, or the default environment remains open.

## Licensing changes the design

**Seeded** rights included with Microsoft 365 permit apps using standard connectors only. **Premium** connectors — SQL, custom connectors, on-premises data gateway — and Dataverse require per-user or per-app licensing.

This is where low-code projects fail commercially: an application prototyped with a premium connector is unbudgeted at rollout, and the discovery happens after the business has seen it working.

## Support is the unglamorous risk

The application built by an analyst who then changes role is the recurring failure. It becomes business-critical and has **no owner, no source control, no documentation and no test**.

The controls that address it: solutions rather than unmanaged customisations, **a named owner recorded and reviewed**, environment routing so new makers do not land in production, and a **Center of Excellence toolkit inventory** so the estate is at least enumerable.

An ungoverned low-code estate is not a technology problem. It is an inventory problem that becomes a continuity problem.

## Architecture and flow

```mermaid
flowchart TD
    D["The default CREATES the problem"] --> D1["Power Platform enabled in EVERY M365 tenant"]
    D1 --> D2["Users build and share apps without asking anyone"]
    D2 --> D3["Never whether to adopt - it is already in use"]
    D3 --> D4["Question: is it visible, supportable, inside the data boundary?"]
    E["ENVIRONMENTS are the unit of governance"] --> E1["Container for apps, flows and data; region + security boundary"]
    E --> E2["Every user gets a PERSONAL DEFAULT environment"]
    E2 --> E2a["Everyone is effectively a maker there"]
    E2a --> E2b["Where shadow applications accumulate"]
    E --> E3["Environments are the REGIONAL boundary"]
    E3 --> E3a["Residency decided at creation · cannot be moved"]
    E3a --> E3b["A residency mistake is a REBUILD"]
    E --> E4["Dev / test / prod as separate environments, solutions moved between"]
    F{"Dataverse vs connectors - the architectural fork"} --> F1["DATAVERSE - managed relational store with a security model"]
    F1 --> F1a["Table, column, row-level security · business rules · auditing"]
    F1 --> F1b["Right when the APPLICATION OWNS the data"]
    F --> F2["CONNECTORS - reach existing systems"]
    F2 --> F2a["Right when data already lives somewhere governed"]
    F --> F3["MISTAKE: SharePoint lists as a database"]
    F3 --> F3a["Fine for a form and 100 rows"]
    F3 --> F3b["No referential integrity · throttling at scale"]
    F3 --> F3c["DELEGATION LIMITS return partial results SILENTLY"]
    F3c --> F3d["A design-time warning, not a runtime error"]
    F3d --> F3e["Worked in test; returns first 500 rows in production"]
    P["DLP is the control that matters"] --> P1["Connectors classified Business / Non-Business / Blocked"]
    P1 --> P2["Apps and flows cannot COMBINE across groups"]
    P2 --> P3["Stops the characteristic incident"]
    P3 --> P4["Flow reads SharePoint, posts to personal cloud storage"]
    P4 --> P5["Nothing blocks that by default"]
    P --> P6["Apply at TENANT scope - per-environment leaves the default open"]
    L["Licensing changes the design"] --> L1["SEEDED with M365: standard connectors only"]
    L --> L2["PREMIUM: SQL, custom connectors, on-prem gateway, Dataverse"]
    L2 --> L3["Prototyped with premium = unbudgeted at rollout"]
    L3 --> L4["Discovered AFTER the business has seen it working"]
    S["Support is the unglamorous risk"] --> S1["Built by an analyst who then changes role"]
    S1 --> S2["Business-critical with no owner, source control, docs or tests"]
    S --> S3["Solutions, not unmanaged customisations"]
    S --> S4["Named owner recorded AND reviewed"]
    S --> S5["Environment routing so new makers avoid production"]
    S --> S6["CoE toolkit inventory so the estate is enumerable"]
    S6 --> S7["An inventory problem that becomes a CONTINUITY problem"]
```

## Commands

### Command 1

Install and authenticate the Power Platform admin module, which is the only way to see the estate at scale

```text
Install-Module Microsoft.PowerApps.Administration.PowerShell -Scope CurrentUser; Add-PowerAppsAccount
```

### Command 2

List environments with region and Dataverse presence, since region is fixed at creation and cannot be moved

```text
Get-AdminPowerAppEnvironment | Select-Object DisplayName, EnvironmentType, Location, @{n='Dataverse';e={$_.CommonDataServiceDatabaseType}}
```

### Command 3

Enumerate applications with their owner, which is the inventory an ungoverned estate does not have

```text
Get-AdminPowerApp | Select-Object DisplayName, Owner, EnvironmentName, CreatedTime | Sort-Object CreatedTime -Descending
```

### Command 4

Count applications sitting in personal default environments, where shadow applications accumulate

```text
Get-AdminPowerApp | Where-Object { $_.EnvironmentName -like "*default*" } | Measure-Object
```

### Command 5

Check DLP policy scope — a policy that is not tenant-wide leaves the default environment open

```text
Get-DlpPolicy | Select-Object DisplayName, @{n='Scope';e={$_.environmentType}}, @{n='Blocked';e={$_.connectorGroups.Count}}
```

### Command 6

List running flows, which are where cross-connector data movement actually happens

```text
Get-AdminFlow | Select-Object DisplayName, UserType, State, CreatedTime | Where-Object State -eq Started
```

### Command 7

Group connections by connector to find premium connector use that carries an unbudgeted licence requirement

```text
Get-AdminPowerAppConnection | Select-Object ConnectorName, ConnectionName, CreatedBy | Group-Object ConnectorName | Sort-Object Count -Descending
```

## Automation scripts

### audit-power-platform-estate.ps1

```powershell
# Inventories a Power Platform estate and reports the four findings that turn a low-code
# platform from a productivity story into a continuity problem.
#
# The platform is enabled in every Microsoft 365 tenant by default, so this is never an
# adoption question - things are already being built. It is an inventory question, and an
# ungoverned low-code estate becomes a continuity problem precisely because nobody can
# enumerate it.
#
#   1. DEFAULT-ENVIRONMENT APPS - every user gets a personal default environment and
#      everyone in the tenant is effectively a maker there. It is where shadow applications
#      accumulate and it is the worst place for anything real.
#   2. ORPHANED OWNERS         - the analyst who built it changed role. The app is now
#      business-critical with no owner, no source control, no documentation and no test.
#   3. PREMIUM CONNECTORS      - SQL, custom connectors, the on-premises gateway and
#      Dataverse all require per-user or per-app licensing beyond the seeded M365 rights.
#      Prototyped with premium means unbudgeted at rollout, discovered after the business
#      has already seen it working.
#   4. DLP SCOPE              - a policy applied per environment rather than tenant-wide
#      leaves the default environment open, which is exactly where the ungoverned apps are.

[CmdletBinding()]
param(
    [string]$OutFile = 'power-platform-estate.csv'
)
$ErrorActionPreference = 'Stop'

if (-not (Get-Module -ListAvailable Microsoft.PowerApps.Administration.PowerShell)) {
    throw 'Install Microsoft.PowerApps.Administration.PowerShell first, then run Add-PowerAppsAccount.'
}

$PREMIUM = @('shared_sql', 'shared_azureblob', 'shared_commondataserviceforapps',
             'shared_documentdb', 'shared_servicebus', 'shared_customconnector')

Write-Host 'Enumerating environments ...'
$envs = Get-AdminPowerAppEnvironment
if (-not $envs) { throw 'No environments returned - check the account has Power Platform admin rights.' }

$defaultEnvs = @($envs | Where-Object { $_.EnvironmentType -eq 'Default' })
Write-Host ("Environments: {0}  (default: {1})" -f @($envs).Count, $defaultEnvs.Count)

$byRegion = $envs | Group-Object Location
Write-Host ''
Write-Host 'REGIONS - fixed at creation, an environment cannot be moved:'
foreach ($g in $byRegion) { Write-Host ("  {0,-16} {1}" -f $g.Name, $g.Count) }

Write-Host ''
Write-Host 'Enumerating applications ...'
$apps = Get-AdminPowerApp
$rows = New-Object System.Collections.Generic.List[object]
$inDefault = 0; $orphaned = 0; $premium = 0

foreach ($a in $apps) {
    $env = $envs | Where-Object EnvironmentName -eq $a.EnvironmentName | Select-Object -First 1
    $isDefault = ($env -and $env.EnvironmentType -eq 'Default')

    $ownerActive = $true
    if ($a.Owner -and $a.Owner.email) {
        try   { $null = Get-AzureADUser -ObjectId $a.Owner.email -ErrorAction Stop }
        catch { $ownerActive = $false }
    }
    else { $ownerActive = $false }

    $conns = @()
    try { $conns = @($a.Internal.properties.connectionReferences.PSObject.Properties.Name) } catch { }
    $usesPremium = @($conns | Where-Object { $PREMIUM -contains $_ }).Count -gt 0

    if ($isDefault)    { $inDefault++ }
    if (-not $ownerActive) { $orphaned++ }
    if ($usesPremium)  { $premium++ }

    $rows.Add([pscustomobject]@{
        App         = $a.DisplayName
        Environment = if ($env) { $env.DisplayName } else { $a.EnvironmentName }
        IsDefault   = $isDefault
        Owner       = if ($a.Owner) { $a.Owner.email } else { '(none)' }
        OwnerActive = $ownerActive
        Premium     = $usesPremium
        Created     = $a.CreatedTime
    })
}

$rows | Export-Csv $OutFile -NoTypeInformation
Write-Host ("Applications: {0}   (written to {1})" -f $rows.Count, $OutFile)

Write-Host ''
Write-Host 'FINDINGS'
Write-Host ("  in a DEFAULT environment      {0}" -f $inDefault)
if ($inDefault) {
    Write-Host '      Everyone in the tenant is effectively a maker in a default environment.'
    Write-Host '      Route new makers to a managed environment instead.'
}
Write-Host ("  owner inactive or missing     {0}" -f $orphaned)
if ($orphaned) {
    Write-Host '      These have no owner, and typically no source control, documentation or'
    Write-Host '      test either. Record a named owner and REVIEW it - recording it once is'
    Write-Host '      what produced this list.'
}
Write-Host ("  using premium connectors      {0}" -f $premium)
if ($premium) {
    Write-Host '      Each needs per-user or per-app licensing beyond seeded M365 rights.'
    Write-Host '      Confirm the licence position BEFORE rollout, not after the business has'
    Write-Host '      seen the prototype working.'
}

Write-Host ''
Write-Host 'Now check DLP scope separately with Get-DlpPolicy. Connector classification into'
Write-Host 'Business / Non-Business / Blocked is what stops a flow reading from SharePoint and'
Write-Host 'posting to personal cloud storage - nothing blocks that by default. A policy applied'
Write-Host 'per environment rather than tenant-wide leaves the default environment open, which'
Write-Host 'is exactly where the ungoverned applications above are sitting.'

if ($inDefault -or $orphaned -or $premium) { exit 1 }
exit 0
```

## Lab

**Objective:** Inventory a Power Platform tenant, demonstrate the delegation trap, and prove that DLP scope determines whether the control applies where the risk is.

### Steps

1. Enumerate every environment with its type and region.
2. Identify which environments are personal defaults and count the applications in them.
3. Establish whether an environment can be moved to another region and record the implication.
4. Build an app over a SharePoint list containing more than the delegation limit.
5. Filter on a non-delegable column and compare the result against the true row count.
6. Record why this failure is more dangerous than an error would be.
7. Rebuild the same data in Dataverse and repeat the filter.
8. Create a DLP policy scoped to one environment and test whether it constrains the default environment.
9. Re-scope the policy tenant-wide and retest.
10. Identify every application using a premium connector and calculate the licence requirement.

### Validation

The delegation limit produces silently incorrect results rather than an error, and this is demonstrated with real counts.,A DLP policy scoped to one environment is shown not to protect the default environment.,The tenant-wide policy blocks a cross-group connector combination.,Premium connector usage is enumerated with its licence consequence stated.

## Operational automation

## Automating low-code governance

**Inventory the estate on a schedule with the admin PowerShell module.** An ungoverned low-code estate is an inventory problem first, and the platform is enabled by default in every tenant, so the applications exist whether or not anyone is looking.

**Reconcile application owners against active directory accounts.** The characteristic failure is a business-critical app whose builder changed role, and recording an owner once is what produces that situation — the control is reviewing it, not capturing it.

**Apply DLP at tenant scope and alert on any environment-scoped-only policy.** A policy that does not cover the default environment does not cover where the ungoverned applications are.

**Detect premium connector use at build time rather than at rollout.** The commercial failure in low-code is an application prototyped on a premium connector and budgeted as if it were seeded.

## Troubleshooting

### Scenario 1: An app returned incomplete data in production after testing correctly

**Likely cause:** A delegation limit was exceeded, and the platform returns partial results silently rather than raising a runtime error

**Resolution:** Treat the design-time delegation warning as a defect; move to Dataverse or a delegable source, because silently wrong is worse than failing

### Scenario 2: A flow was found copying corporate data to a personal cloud storage account

**Likely cause:** No tenant-wide DLP policy exists, and nothing prevents combining connectors across trust boundaries by default

**Resolution:** Classify connectors as Business, Non-Business or Blocked and apply the policy at tenant scope, since per-environment scoping leaves the default environment open

### Scenario 3: A business-critical app has no owner and cannot be changed

**Likely cause:** It was built by an individual who changed role, with no source control, documentation or test

**Resolution:** Require solutions rather than unmanaged customisations, record a named owner and review it periodically, and route new makers away from production environments

### Scenario 4: A low-code project became unaffordable at rollout

**Likely cause:** It was prototyped using premium connectors or Dataverse, which need per-user or per-app licensing beyond the seeded Microsoft 365 rights

**Resolution:** Detect premium connector use during build and confirm the licence position before the business sees a working prototype

### Scenario 5: A residency requirement could not be met without rebuilding

**Likely cause:** Region is fixed at environment creation and an environment cannot be moved

**Resolution:** Decide residency before creating the environment; this is one of the few genuinely irreversible decisions in the platform

### Scenario 6: A SharePoint-backed application degraded badly as it grew

**Likely cause:** SharePoint lists were used as a database, which gives no referential integrity and throttles at scale

**Resolution:** Use Dataverse where the application owns its data and connectors where the data already lives in a governed system

## Interview questions

### 1. How do you govern Power Platform?

Starting from the fact that it is already in use — it is enabled by default in every Microsoft 365 tenant, so there is no adoption decision to make, only an inventory to build. Environments are the unit of governance: they are the container for apps, flows and data, and they are the security and regional boundary. The specific problem is that every user gets a personal default environment where everyone is effectively a maker, and that is where shadow applications accumulate. So the practical controls are routing new makers into managed environments, separating dev, test and production and moving solutions between them, applying DLP at tenant scope, and running a Center of Excellence inventory so the estate is at least enumerable. An ungoverned low-code estate is not really a technology problem — it is an inventory problem that turns into a continuity problem when someone leaves.

### 2. Dataverse or connectors?

Dataverse when the application owns its data, connectors when the data already lives somewhere with its own governance. Dataverse gives you a managed relational store with a real security model — table, column and row-level security, business rules, auditing — which is what you want when the app is the system of record. Connectors are right when you are surfacing SQL or an existing API and that system already has the controls. The mistake I would look for is SharePoint lists used as a database. It works fine for a form and a hundred rows and then degrades badly: no referential integrity, throttling, and — the dangerous one — delegation limits. A non-delegable filter returns partial results silently, because the delegation warning is a design-time notice rather than a runtime error. So an app that tested correctly against 200 rows quietly returns the first 500 of 50,000 in production, and nothing errors.

### 3. What is the single most important Power Platform control?

A tenant-scoped DLP policy. It classifies connectors as Business, Non-Business or Blocked and prevents an app or flow from combining connectors across those groups. That is what stops the characteristic incident: a flow that reads from SharePoint and posts to personal cloud storage or a social platform. Nothing in a default tenant prevents that — it is not a misconfiguration, it is the out-of-the-box state. The detail that matters is scope. A policy applied to a specific environment feels like progress and protects the environments that were already being managed, while leaving the personal default environments open. And the default environments are precisely where the ungoverned applications are. So a per-environment policy can produce a governance report that looks good and covers none of the actual risk.

### 4. Why do low-code projects fail commercially?

Because the licensing model does not match how people prototype. Microsoft 365 includes seeded rights that permit apps using standard connectors only. The moment an application touches a premium connector — SQL, a custom connector, the on-premises data gateway — or uses Dataverse, it needs per-user or per-app licensing. A maker prototyping does not think about that, and reasonably so; they are solving a business problem. The failure is sequencing: the prototype gets built, demonstrated, and the business decides it wants it, and only then does someone price the rollout. At that point the choice is an unbudgeted licence cost or telling a stakeholder that the thing they have already seen working cannot be deployed. The fix is detection at build time — inventory connector usage continuously — so the licence conversation happens before the demo rather than after it.

## Certification alignment

- Power Platform Fundamentals (PL-900) — environments, Dataverse and connectors
- Power Platform Administrator Associate (PL-600 / PL-200) — governance and DLP
- Microsoft 365 Certified: Administrator Expert (MS-102) — tenant-level controls
- Power Platform Solution Architect Expert (PL-600) — solution and environment design

## References

- Microsoft Learn: Power Platform environments overview
- Microsoft Learn: Data loss prevention policies for Power Platform
- Microsoft Learn: Delegation in Power Apps
- Microsoft: Power Platform Center of Excellence starter kit

## Suggested video search

Power Platform environments Dataverse DLP policy connectors delegation limits Center of Excellence toolkit premium licensing

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
