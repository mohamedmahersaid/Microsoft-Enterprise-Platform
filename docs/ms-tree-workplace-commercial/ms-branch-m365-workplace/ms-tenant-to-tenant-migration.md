---
id: 'ms-tenant-to-tenant-migration'
title: 'Microsoft 365 Tenant-to-Tenant Migration for Mergers and Divestitures'
level: 'Enterprise'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft 365 Workplace and Commercial Models'
branch: 'Teams Governance and Tenant Moves'
---

# Microsoft 365 Tenant-to-Tenant Migration for Mergers and Divestitures

**Level:** Enterprise
**Tree:** [Microsoft 365 Workplace and Commercial Models](../README.md)
**Branch:** [Teams Governance and Tenant Moves](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Microsoft 365 Tenant-to-Tenant Migration for Mergers and Divestitures

This is among the hardest programmes in the Microsoft estate, and the reason is structural: **a tenant is an identity boundary, and identity cannot be merged**. Objects are recreated in the target and re-associated with content. Everything else follows from that one fact.

## What cannot move

Being explicit about this early is what makes the plan credible.

**Object identifiers change.** Every user, group and device gets a new object ID in the target tenant. Anything referencing the old ID — permissions, sharing links, application assignments, Conditional Access exclusions — must be re-established.

**Teams chat history** is the perennial disappointment. Channel messages have limited migration support through third-party tooling; **private chat history generally does not move**, and stakeholders should hear this at the start rather than during acceptance.

**Some things simply have no path** — Power Automate flow run history, certain Power BI artefacts, delegated mailbox relationships that must be rebuilt.

**Retention and eDiscovery holds** complicate everything, and content under legal hold may not be movable without a documented legal decision.

## The three shapes

**Merger** — two tenants become one. Usually the larger absorbs the smaller.

**Divestiture** — one tenant becomes two, which is harder because you must *separate* commingled data rather than move it wholesale, and deciding what belongs to whom is a legal exercise before it is a technical one.

**Rebrand or consolidation** — a domain moves, which sounds simple and carries the same identity problems.

## Sequencing, and the constraint that dominates it

The hard constraint is that **a domain can exist in only one tenant at a time**. That makes domain cutover the pivot point of the whole programme: mail routing, sign-in and every UPN change together, and the window is not extendable.

The realistic sequence is: discovery and inventory; identity provisioning in the target; content pre-migration in bulk; a delta pass; **domain cutover** in a defined window; then a long tail of remediation.

**Coexistence during the transition** is where most of the complexity lives — cross-tenant mail flow, free/busy sharing, Teams federation and unified GAL. Getting coexistence right is what makes a phased migration possible; getting it wrong forces a big-bang cutover nobody wanted.

## What actually goes wrong

**Underestimating the long tail.** Bulk content moves predictably. What consumes the schedule is the residue: shared mailboxes, distribution lists with external members, application service principals, per-user MFA registration, device re-enrolment, and every hardcoded reference to the old domain in an application nobody documented.

**Devices.** Windows devices joined to the source tenant generally need re-enrolment or re-provisioning, which is a per-device user-visible event and frequently the largest single work item.

**Licence sequencing.** Licences must exist in the target before users land there, and the commercial agreement may not permit the count on the date the technical plan requires it — a constraint that is invisible to a purely technical plan and can move the cutover date.

## Judging the alternative honestly

Full migration is sometimes not the right answer. **Long-term coexistence** — two tenants with cross-tenant collaboration configured — is a legitimate architecture when the organisations remain operationally distinct, and is dramatically cheaper. Recommending it takes some courage because it looks like not delivering the project, and it is frequently the better outcome.

## Architecture and flow

```mermaid
flowchart TD
    S["The structural fact everything follows from"] --> S1["A TENANT IS AN IDENTITY BOUNDARY"]
    S1 --> S2["Identity cannot be merged - objects are RECREATED and re-associated"]
    N["What cannot move - say this early"] --> N1["OBJECT IDs CHANGE - every user, group, device"]
    N1 --> N2["Permissions · sharing links · app assignments · CA exclusions must be re-established"]
    N --> N3["Teams PRIVATE CHAT history generally does not move"]
    N3 --> N4["Stakeholders hear this at the start, not during acceptance"]
    N --> N5["No path at all: flow run history, some Power BI, delegated mailbox relationships"]
    N --> N6["Legal hold content may not be movable without a legal decision"]
    T["Three shapes"] --> T1["MERGER - two become one"]
    T --> T2["DIVESTITURE - one becomes two; must SEPARATE commingled data"]
    T2 --> T2a["A legal exercise before it is a technical one"]
    T --> T3["Rebrand / consolidation - a domain moves, same identity problems"]
    P{"The dominating constraint"} --> P1["A DOMAIN EXISTS IN ONE TENANT AT A TIME"]
    P1 --> P2["Domain cutover is the pivot: mail routing + sign-in + every UPN together"]
    P2 --> P3["The window is not extendable"]
    Q["Sequence"] --> Q1["discovery -> identity provisioning -> bulk content -> delta"]
    Q1 --> Q2["-> DOMAIN CUTOVER -> long tail of remediation"]
    C["Coexistence is where the complexity lives"] --> C1["Cross-tenant mail flow · free/busy · Teams federation · unified GAL"]
    C1 --> C2["Right: a phased migration is possible"]
    C1 --> C3["Wrong: forces a big-bang nobody wanted"]
    W["What goes wrong"] --> W1["THE LONG TAIL - shared mailboxes, DLs, service principals, MFA, devices"]
    W --> W2["DEVICES need re-enrolment - per-device, user-visible, often the largest item"]
    W --> W3["LICENCE SEQUENCING - agreement may not permit the count on the date needed"]
    A["Judge the alternative honestly"] --> A1["LONG-TERM COEXISTENCE is a legitimate architecture"]
    A1 --> A2["Dramatically cheaper when the organisations stay operationally distinct"]
    A2 --> A3["Recommending it looks like not delivering the project"]
```

## Commands

### Command 1

Baseline the user population in each tenant, which sizes identity provisioning and licence demand

```text
Get-MgUser -All -Property UserPrincipalName,Mail,AccountEnabled | Measure-Object
```

### Command 2

List verified domains — a domain can exist in only one tenant at a time, which makes cutover the programme pivot

```text
Get-MgDomain | Select-Object Id,IsVerified,IsDefault,SupportedServices
```

### Command 3

Count shared mailboxes, a classic long-tail item whose delegated permissions must be rebuilt after migration

```text
Get-Mailbox -ResultSize Unlimited -RecipientTypeDetails SharedMailbox | Measure-Object
```

### Command 4

Find distribution groups that may contain external members needing re-creation rather than migration

```text
Get-DistributionGroup -ResultSize Unlimited | Where-Object { $_.MemberJoinRestriction -ne "Closed" } | Select-Object Name,PrimarySmtpAddress
```

### Command 5

Count application service principals — each one is a re-consent and re-configuration item in the target tenant

```text
Get-MgServicePrincipal -All -Property DisplayName,AppId,ServicePrincipalType | Where-Object ServicePrincipalType -eq "Application" | Measure-Object
```

### Command 6

Profile the managed device estate, which usually needs re-enrolment and is frequently the largest single work item

```text
Get-MgDeviceManagementManagedDevice -All -Property DeviceName,OperatingSystem,ComplianceState | Group-Object OperatingSystem
```

### Command 7

Inspect tenant-level configuration that must be recreated rather than migrated

```text
Get-MgIdentityGovernanceLifecycleWorkflow -All 2>$null; Get-OrganizationConfig | Select-Object Name,IsDehydrated
```

### Command 8

Review cross-tenant access policy, which is what makes coexistence and phased migration possible

```text
Get-MgPolicyCrossTenantAccessPolicyPartner | Select-Object TenantId,B2BCollaborationInbound
```

## Automation scripts

### Get-TenantMigrationLongTail.ps1

```powershell
# Inventories the LONG TAIL, which is what consumes a tenant migration schedule.
# Bulk mailbox and file movement is predictable and estimable; the residue below
# is not, and it is almost always discovered incrementally during cutover rather
# than during planning.
[CmdletBinding()]
param(
    [string]$OutFile = 'tenant-migration-longtail.csv'
)
$ErrorActionPreference = 'Stop'

if (-not (Get-MgContext)) {
    Write-Error 'Not connected. Run: Connect-MgGraph -Scopes "Directory.Read.All","DeviceManagementManagedDevices.Read.All"'
    exit 1
}

$findings = New-Object System.Collections.Generic.List[object]
function Add-Item($area, $count, $note) {
    $findings.Add([pscustomobject]@{ Area = $area; Count = $count; Note = $note })
}

# Bulk - predictable, and NOT where the schedule goes
$users = Get-MgUser -All -Property UserPrincipalName, AccountEnabled
Add-Item 'Users (bulk)' @($users).Count 'Predictable. Licence must exist in target BEFORE users land.'

$groups = Get-MgGroup -All -Property DisplayName, GroupTypes, Mail
Add-Item 'Groups (bulk)' @($groups).Count 'Recreated with NEW object IDs - every reference to the old ID breaks.'

# Long tail - where the schedule actually goes
$sps = Get-MgServicePrincipal -All -Property DisplayName, ServicePrincipalType |
    Where-Object { $_.ServicePrincipalType -eq 'Application' }
Add-Item 'Application service principals' @($sps).Count 'Each needs re-registration and re-consent in the target.'

try {
    $devices = Get-MgDeviceManagementManagedDevice -All -Property DeviceName, OperatingSystem
    Add-Item 'Managed devices' @($devices).Count 'Usually need re-enrolment. Per-device, user-visible, often the LARGEST item.'
}
catch { Add-Item 'Managed devices' -1 'Could not read - check DeviceManagementManagedDevices.Read.All' }

$guests = Get-MgUser -All -Filter "userType eq 'Guest'" -Property UserPrincipalName
Add-Item 'Guest identities' @($guests).Count 'Each external relationship must be re-established.'

$labelled = Get-MgGroup -All -Property DisplayName, AssignedLabels |
    Where-Object { $_.AssignedLabels -and @($_.AssignedLabels).Count -gt 0 }
Add-Item 'Labelled groups' @($labelled).Count 'Label GUIDs differ per tenant - labels are re-applied, not moved.'

$domains = Get-MgDomain | Where-Object { $_.IsVerified }
Add-Item 'Verified domains' @($domains).Count 'A domain lives in ONE tenant at a time. This is the cutover pivot.'

Write-Host ''
Write-Host 'TENANT MIGRATION INVENTORY'
$findings | Format-Table -AutoSize -Wrap
$findings | Export-Csv -Path $OutFile -NoTypeInformation

Write-Host ''
Write-Host 'WHAT THIS INVENTORY CANNOT SIZE, and which still must be planned:'
Write-Host '  - Teams PRIVATE CHAT history: generally does not move at all'
Write-Host '  - Power Automate flow RUN history: no migration path'
Write-Host '  - Delegated mailbox relationships: rebuilt manually'
Write-Host '  - Content under legal hold: may not be movable without a legal decision'
Write-Host '  - Hardcoded references to the old domain in undocumented applications'
Write-Host ''
Write-Host 'Say the chat-history limitation to stakeholders during PLANNING.'
Write-Host 'Discovering it during acceptance testing is the single most damaging'
Write-Host 'surprise in this class of programme.'
Write-Host ''
Write-Host 'Before committing: is long-term COEXISTENCE the better answer? Two tenants'
Write-Host 'with cross-tenant collaboration is a legitimate architecture, dramatically'
Write-Host 'cheaper, and correct whenever the organisations stay operationally distinct.'
```

## Lab

**Objective:** Establish what a tenant migration can and cannot preserve, and demonstrate that coexistence is a real alternative rather than a fallback.

### Steps

1. Inventory both tenants for users, groups, service principals, devices, guests and verified domains.
2. Record the object ID of one user and one group in the source tenant.
3. Configure cross-tenant access policy to allow B2B collaboration between the two tenants.
4. Establish cross-tenant mail flow and free/busy sharing, and verify both work.
5. Add a user from the source tenant to a team in the target tenant and confirm collaboration functions without any migration.
6. Provision one user into the target tenant and confirm the object ID differs from the source.
7. Identify one permission or sharing link that references the old object ID and confirm it does not resolve.
8. Attempt to migrate Teams private chat history and record the result.
9. List every item in your inventory that has no migration path, and size the remediation.
10. Write a one-page comparison of full migration against long-term coexistence for this scenario.

### Validation

Object IDs demonstrably differ between tenants, and at least one broken reference is identified.,Cross-tenant collaboration works without migration, proving coexistence is viable.,The private chat history limitation is reproduced rather than assumed.,The no-migration-path list is explicit and sized.,The comparison states the conditions under which coexistence would be the better answer.

## Operational automation

## Automating a tenant migration

**Inventory continuously through the programme, not once at kickoff.** Both tenants keep changing during a multi-month migration, and a scope baselined at the start is wrong by cutover.

**Automate the long tail explicitly.** Shared mailbox permissions, distribution list membership, service principal re-registration and device re-enrolment are all scriptable, and they are what consume the schedule when done by hand.

**Script the coexistence configuration and test it before committing to a phased plan.** Cross-tenant mail flow, free/busy and Teams federation working correctly is the precondition for phasing; if it does not work, the programme is a big-bang whether anyone planned one or not.

**Verify licence availability in the target against the cutover date, not against the technical plan.** The commercial agreement may not permit the count on the date required, which is invisible to a technical plan and can move the date.

## Troubleshooting

### Scenario 1: Permissions and sharing links broke after migration

**Likely cause:** Object IDs are new in the target tenant, and anything referencing the old identifier no longer resolves

**Resolution:** Re-establish permissions and re-create sharing links as a planned workstream; treat every reference to an object ID as a remediation item rather than expecting it to migrate

### Scenario 2: Stakeholders discovered at acceptance that Teams chat history did not migrate

**Likely cause:** Private chat history generally has no migration path, and the limitation was not communicated during planning

**Resolution:** State the chat-history limitation explicitly at the start; there is no technical remedy, and the only variable is whether people hear it early or late

### Scenario 3: The cutover window was insufficient

**Likely cause:** Domain cutover requires mail routing, sign-in and every UPN change together and cannot be extended, but the plan treated it as a phase rather than a single event

**Resolution:** Plan cutover as one atomic window with pre-migrated content and a delta pass immediately before, and rehearse it end to end

### Scenario 4: The programme ran months beyond schedule after bulk migration completed

**Likely cause:** The long tail was not inventoried — shared mailboxes, distribution lists, service principals, per-user MFA and device re-enrolment

**Resolution:** Inventory the long tail during planning and size it separately from bulk content; bulk movement is predictable and the residue is what consumes the schedule

### Scenario 5: Users could not sign in on the day of cutover because licences were unavailable

**Likely cause:** Licences must exist in the target before users land, and the commercial agreement did not permit the count on that date

**Resolution:** Validate licence availability against the cutover date with the licensing team early; this is a commercial constraint that a technical plan cannot see

### Scenario 6: Devices stopped being managed after the users moved

**Likely cause:** Devices joined to the source tenant require re-enrolment or re-provisioning in the target

**Resolution:** Plan device re-enrolment as its own workstream with user communication; it is per-device, user-visible and frequently the largest single item in the programme

## Interview questions

### 1. Why is tenant-to-tenant migration so difficult?

Because a tenant is an identity boundary and identity cannot be merged — objects are recreated in the target and re-associated with content, rather than moved. Everything else follows from that one fact. Object IDs change for every user, group and device, so permissions, sharing links, application assignments and Conditional Access exclusions all reference identifiers that no longer resolve and must be re-established. Some things have no migration path at all: Teams private chat history generally does not move, Power Automate run history does not, and delegated mailbox relationships are rebuilt manually. And content under legal hold may not be movable without a documented legal decision. The programme is therefore mostly re-creation and remediation rather than movement, and plans that treat it as a data migration underestimate it structurally rather than by a margin.

### 2. What dominates the sequencing?

The constraint that a domain can exist in only one tenant at a time. That makes domain cutover the pivot of the entire programme — mail routing, sign-in and every UPN change happen together in a window that cannot be extended, so it is a single atomic event rather than a phase. The realistic sequence around it is discovery and inventory, identity provisioning in the target, bulk content pre-migration, a delta pass immediately before, then the cutover, then a long remediation tail. Getting coexistence working beforehand is what makes any of this phaseable: cross-tenant mail flow, free/busy sharing, Teams federation and a unified address list. If coexistence does not work, the programme becomes a big-bang cutover regardless of what was planned, which is where the risk concentrates.

### 3. What consumes the schedule in practice?

The long tail, almost always. Bulk mailbox and file movement is predictable and estimable — tooling handles it and the throughput is measurable. What overruns is the residue: shared mailboxes and their delegated permissions, distribution lists with external members, application service principals each needing re-registration and re-consent, per-user MFA re-registration, guest relationships, and every hardcoded reference to the old domain in an application nobody documented. Device re-enrolment deserves separate mention because it is usually the single largest item — it is per-device, user-visible, and cannot be done invisibly overnight. The practical lesson is to inventory the long tail during planning and size it separately from bulk content, because a plan that sizes only the predictable part is wrong by a large multiple.

### 4. When would you recommend not migrating?

When the organisations will remain operationally distinct, which is more often than the framing of a merger programme suggests. Long-term coexistence — two tenants with cross-tenant access policy, B2B collaboration, shared free/busy and Teams federation — is a legitimate architecture, not a fallback. It is dramatically cheaper, avoids the entire re-creation and remediation problem, and preserves the chat history and permissions a migration would break. Recommending it takes some courage, because it looks like declining to deliver the project everyone has already been briefed on, and the honest position is that the migration is a means rather than the objective. I would frame it as a comparison with the conditions stated — if the entities genuinely integrate, migrate; if they operate as separate businesses under one owner, coexist — and let the business answer that question rather than deciding it technically.

## Certification alignment

- MS-102 — Microsoft 365 Administrator: tenant management
- SC-300 — Microsoft Identity and Access Administrator: external identities and cross-tenant access
- MS-700 — Managing Microsoft Teams: migration and coexistence
- AZ-305 — Designing Microsoft Azure Infrastructure Solutions: identity and migration design

## References

- Microsoft Learn: Microsoft 365 tenant-to-tenant migration overview
- Microsoft Learn: Cross-tenant access settings and B2B collaboration
- Microsoft Learn: Cross-tenant mailbox migration
- Microsoft Learn: Microsoft 365 tenant-to-tenant migration architecture models

## Suggested video search

Microsoft 365 tenant to tenant migration merger divestiture cross-tenant collaboration domain cutover coexistence

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
