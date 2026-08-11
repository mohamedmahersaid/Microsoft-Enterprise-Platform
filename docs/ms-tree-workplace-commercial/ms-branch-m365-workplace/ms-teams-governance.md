---
id: 'ms-teams-governance'
title: 'Microsoft Teams Governance, Lifecycle and Guest Access Policy'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft 365 Workplace and Commercial Models'
branch: 'Teams Governance and Tenant Moves'
---

# Microsoft Teams Governance, Lifecycle and Guest Access Policy

**Level:** Advanced
**Tree:** [Microsoft 365 Workplace and Commercial Models](../README.md)
**Branch:** [Teams Governance and Tenant Moves](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Microsoft Teams Governance, Lifecycle and Guest Access Policy

Teams governance is unusual among Microsoft estate topics because the failure is not technical and arrives slowly. Nothing breaks. The tenant simply accumulates thousands of teams, most abandoned, many containing data nobody has classified, owned by people who have left — and by the time anyone looks, remediation is a project rather than a task.

## What creating a team actually creates

This is the fact most governance discussions skip. A team is not one object. Creating one provisions **a Microsoft 365 group, a SharePoint site, an Exchange mailbox and calendar, a OneNote notebook, and a Planner plan**, plus optional Power BI and Stream artefacts.

Two consequences follow. **Governance applied to Teams alone is incomplete** — the SharePoint site behind a team is where the files actually live, and sharing policy there is what determines exposure. And **deleting a team deletes all of it**, which is why deletion needs a retention decision rather than a confirmation dialogue.

## The creation decision

**Open creation** gives adoption and sprawl. **Restricted creation** gives control and a request queue that people route around by using something else entirely — which is worse, because the data leaves the governed estate.

The workable middle is **open creation with a naming policy, a mandatory classification at creation, and an expiry policy**. Users self-serve; the estate stays describable.

**Naming policy** — prefix or suffix conventions plus blocked words — is what makes a tenant with 4,000 teams navigable rather than a list. **Sensitivity labels** applied at creation drive the actual controls: guest access, external sharing, unmanaged-device access.

## Lifecycle is the part that decides the outcome

**Expiry policy** requires an owner to renew periodically or the team is deleted after a retention window. This is the single highest-value control, and it is the one most often not enabled because it feels risky. The risk of not enabling it is a tenant nobody can inventory.

**Ownerless teams** are the recurring problem: owners leave and group ownership is not part of the leaver process. A team with no owner cannot be governed, renewed or deleted properly, and the ownerless count only ever rises without an explicit reclamation process.

**Archiving** is the answer to *we might need it* — a team can be made read-only while remaining searchable, which removes almost all the objection to expiry.

## Guest access, where the real exposure is

Guest access is controlled at several layers that must agree: **Entra ID external collaboration settings**, **Microsoft 365 group guest settings**, **Teams guest access**, and **SharePoint external sharing**. A permissive setting at any layer can undermine a restrictive one above it, and the layer people forget is SharePoint — because that is where the files are.

Sensitivity labels are the mechanism that makes this coherent: label the team at creation, and guest access and external sharing follow the label rather than being set per team by whoever created it.

## Architecture and flow

```mermaid
flowchart TD
    F["The failure is not technical and arrives slowly"] --> F1["Nothing breaks - the tenant just accumulates"]
    F1 --> F2["Thousands of teams · most abandoned · owners gone · data unclassified"]
    F2 --> F3["By the time anyone looks, remediation is a PROJECT"]
    C["Creating ONE team provisions"] --> C1["Microsoft 365 group"]
    C --> C2["SharePoint site  <- where the files actually live"]
    C --> C3["Exchange mailbox and calendar"]
    C --> C4["OneNote notebook · Planner plan"]
    C2 --> CX["Governance applied to Teams ALONE is incomplete"]
    C1 --> CY["Deleting a team deletes ALL of it - needs a retention decision"]
    D{"Creation policy"} --> D1["OPEN - adoption and sprawl"]
    D --> D2["RESTRICTED - control, plus a queue people route around"]
    D2 --> D3["They use something else; the data leaves the governed estate - worse"]
    D --> D4["MIDDLE: open + naming policy + classification at creation + EXPIRY"]
    L["Lifecycle decides the outcome"] --> L1["EXPIRY - owner renews or it is deleted after retention"]
    L1 --> L2["Highest-value control; most often not enabled because it feels risky"]
    L2 --> L3["The risk of NOT enabling it is a tenant nobody can inventory"]
    L --> L4["OWNERLESS teams - owners leave, ownership not in the leaver process"]
    L4 --> L5["Cannot be governed, renewed or deleted; the count only rises"]
    L --> L6["ARCHIVE answers 'we might need it' - read-only but searchable"]
    G["Guest access - layers that must AGREE"] --> G1["Entra external collaboration settings"]
    G --> G2["M365 group guest settings"]
    G --> G3["Teams guest access"]
    G --> G4["SharePoint external sharing  <- the layer people forget"]
    G4 --> G5["Permissive at any layer undermines restrictive above it"]
    G5 --> G6["Sensitivity labels make it coherent: label at creation, access follows label"]
```

## Commands

### Command 1

Count teams in the tenant, which is the baseline every governance conversation needs and rarely has

```text
Get-MgGroup -Filter "resourceProvisioningOptions/Any(x:x eq 'Team')" -All -Property Id,DisplayName,CreatedDateTime,Visibility | Measure-Object
```

### Command 2

Find ownerless teams — these cannot be governed, renewed or deleted properly and the count only rises

```text
Get-MgGroup -Filter "resourceProvisioningOptions/Any(x:x eq 'Team')" -All -ExpandProperty Owners | Where-Object { -not $_.Owners } | Select-Object DisplayName,Id
```

### Command 3

Show whether an expiry policy exists at all, which is the highest-value control and the most commonly absent

```text
Get-MgGroupLifecyclePolicy | Select-Object Id,GroupLifetimeInDays,ManagedGroupTypes,AlternateNotificationEmails
```

### Command 4

Inspect the group naming policy and blocked-word list that make a large tenant navigable

```text
Get-MgBetaDirectorySettingTemplate | Where-Object DisplayName -eq "Group.Unified" | Select-Object -ExpandProperty Values
```

### Command 5

Check SharePoint external sharing — the guest-access layer people forget, and where the files actually are

```text
Get-SPOTenant | Select-Object SharingCapability,DefaultSharingLinkType,RequireAnonymousLinksExpireInDays
```

### Command 6

Count groups with no sensitivity label, since unlabelled teams do not inherit access controls from a label

```text
Get-MgGroup -All -Property DisplayName,AssignedLabels | Where-Object { -not $_.AssignedLabels } | Measure-Object
```

### Command 7

List archived teams — archiving is what removes the objection to expiry, since content stays searchable

```text
Get-Team -Archived $true | Select-Object DisplayName,GroupId
```

### Command 8

Identify teams not renewed in a year, which is the abandonment signal expiry policy acts on

```text
Get-MgGroup -All -Property DisplayName,CreatedDateTime,RenewedDateTime | Where-Object { $_.RenewedDateTime -lt (Get-Date).AddYears(-1) } | Measure-Object
```

## Automation scripts

### Get-TeamsGovernancePosture.ps1

```powershell
# Reports the four numbers that decide whether a Teams estate is governable.
# None of them appears on an adoption dashboard, and all four get worse silently
# until remediation is a project rather than a task.
[CmdletBinding()]
param(
    [int]$StaleDays = 365,
    [string]$OutFile = 'teams-governance-posture.csv'
)
$ErrorActionPreference = 'Stop'

if (-not (Get-MgContext)) {
    Write-Error 'Not connected. Run: Connect-MgGraph -Scopes "Group.Read.All","Directory.Read.All"'
    exit 1
}

Write-Host 'Enumerating teams (this walks all pages) ...'
$groupParams = @{
    Filter   = "resourceProvisioningOptions/Any(x:x eq 'Team')"
    All      = $true
    Property = 'Id', 'DisplayName', 'CreatedDateTime', 'RenewedDateTime', 'Visibility', 'AssignedLabels'
}
$teams = Get-MgGroup @groupParams

if (-not $teams) { Write-Warning 'No teams found.'; return }
Write-Host ("Teams: {0}" -f @($teams).Count)

$rows = New-Object System.Collections.Generic.List[object]
$ownerless = 0; $unlabelled = 0; $stale = 0; $public = 0

foreach ($t in $teams) {
    $owners = @()
    try { $owners = Get-MgGroupOwner -GroupId $t.Id -ErrorAction Stop } catch { }
    $renewed = if ($t.RenewedDateTime) { $t.RenewedDateTime } else { $t.CreatedDateTime }
    $ageDays = if ($renewed) { [int]((Get-Date) - $renewed).TotalDays } else { 9999 }

    $isOwnerless = (@($owners).Count -eq 0)
    $isUnlabelled = (-not $t.AssignedLabels -or @($t.AssignedLabels).Count -eq 0)
    $isStale = ($ageDays -gt $StaleDays)
    $isPublic = ($t.Visibility -eq 'Public')

    if ($isOwnerless) { $ownerless++ }
    if ($isUnlabelled) { $unlabelled++ }
    if ($isStale) { $stale++ }
    if ($isPublic) { $public++ }

    if ($isOwnerless -or $isUnlabelled -or $isStale) {
        $rows.Add([pscustomobject]@{
            Team = $t.DisplayName; Owners = @($owners).Count
            Labelled = (-not $isUnlabelled); AgeDays = $ageDays
            Visibility = $t.Visibility
        })
    }
}

$total = @($teams).Count
$pct = { param($n) [math]::Round(($n / $total) * 100, 1) }

Write-Host ''
Write-Host 'GOVERNANCE POSTURE'
Write-Host ("  ownerless        {0,5}  ({1}%)" -f $ownerless, (& $pct $ownerless))
Write-Host ("  no sensitivity label {0,1}  ({1}%)" -f $unlabelled, (& $pct $unlabelled))
Write-Host ("  not renewed {0}d+ {1,4}  ({2}%)" -f $StaleDays, $stale, (& $pct $stale))
Write-Host ("  public visibility{0,5}  ({1}%)" -f $public, (& $pct $public))

$policy = $null
try { $policy = Get-MgGroupLifecyclePolicy -ErrorAction Stop } catch { }
Write-Host ''
if ($policy) {
    Write-Host ("Expiry policy: {0} day lifetime on {1}" -f $policy.GroupLifetimeInDays, $policy.ManagedGroupTypes)
}
else {
    Write-Warning 'NO EXPIRY POLICY CONFIGURED.'
    Write-Host '  This is the highest-value control and the most commonly absent one.'
    Write-Host '  Without it the stale count above only ever rises, and nothing removes'
    Write-Host '  abandoned teams from the estate.'
    Write-Host '  Enable archiving first - a read-only but searchable team removes almost'
    Write-Host '  all of the objection to expiry.'
}

if ($ownerless -gt 0) {
    Write-Host ''
    Write-Host 'OWNERLESS TEAMS are the recurring failure: owners leave and group'
    Write-Host 'ownership is not part of the leaver process. A team with no owner cannot'
    Write-Host 'be renewed or deleted properly, so it will survive every cleanup.'
    Write-Host 'Fix the leaver process, not just this list.'
}

$rows | Export-Csv -Path $OutFile -NoTypeInformation
Write-Host ''
Write-Host ("Written to {0}" -f $OutFile)
if ($ownerless -or $stale -or -not $policy) { exit 1 }
```

## Lab

**Objective:** Prove that a team is several objects rather than one, and that guest access is decided by the least restrictive layer — then measure the estate against the four governance signals.

### Steps

1. Create a team and enumerate every object it provisioned, including the SharePoint site and the group mailbox.
2. Upload a file through Teams and locate it in the underlying SharePoint document library.
3. Set Teams guest access to restrictive but leave SharePoint external sharing permissive, then attempt to share the file externally.
4. Record which layer actually governed the outcome.
5. Apply a sensitivity label to the team and confirm guest access and external sharing now follow the label.
6. Configure a group naming policy with a prefix and a blocked-word list, then attempt to create a team violating it.
7. Enable an expiry policy with a short lifetime in a test scope and observe the renewal notification.
8. Remove the only owner from a test team and confirm it becomes ownerless and unrenewable.
9. Archive a team and confirm content remains searchable while the team is read-only.
10. Run the posture script and record ownerless, unlabelled, stale and public counts.

### Validation

You can list every object created by a single team, including the SharePoint site.,The external share succeeds or fails according to the least restrictive layer, and you can name which one decided it.,After labelling, access controls follow the label rather than per-team configuration.,The ownerless team demonstrably cannot be renewed.,The archived team is read-only and still searchable.,Four posture numbers are recorded for the real estate.

## Operational automation

## Automating Teams governance

**Reclaim ownerless teams on a schedule and fix the leaver process.** Ownership is not usually part of offboarding, so the ownerless count rises with every departure; a job that reassigns or flags them treats the symptom, and adding group ownership to the leaver checklist treats the cause.

**Enable expiry with archiving already in place.** Archiving removes almost all resistance to expiry, because the objection is nearly always we might need it — and a read-only searchable team answers that completely.

**Drive guest access from sensitivity labels rather than per-team settings.** Labels make the multi-layer control coherent; per-team configuration means the outcome depends on who created it and what they happened to know.

**Report the four posture numbers monthly.** Ownerless, unlabelled, stale and public counts all degrade silently and none of them appears on an adoption dashboard, which is what makes the discovery late and the remediation a project.

## Troubleshooting

### Scenario 1: A file was shared externally despite Teams guest access being restricted

**Likely cause:** SharePoint external sharing is a separate layer and was more permissive; the file lives in SharePoint, not in Teams

**Resolution:** Align all four layers — Entra external collaboration, M365 group guest settings, Teams guest access and SharePoint external sharing — and drive them from sensitivity labels so they cannot drift apart

### Scenario 2: The tenant has thousands of teams and nobody can say which are in use

**Likely cause:** Open creation with no naming policy, no classification and no expiry policy

**Resolution:** Add naming policy and mandatory labelling at creation for new teams, then enable expiry with archiving to reclaim the existing population gradually

### Scenario 3: Teams cannot be renewed or deleted cleanly

**Likely cause:** They are ownerless — the owners left and group ownership was never part of the leaver process

**Resolution:** Run ownerless reclamation on a schedule and add group ownership transfer to offboarding, otherwise the count rises with every departure

### Scenario 4: Deleting a team unexpectedly removed files, chats and a calendar

**Likely cause:** A team is a Microsoft 365 group with a SharePoint site, mailbox, notebook and plan; deletion removes all of them

**Resolution:** Treat deletion as a retention decision, use archiving where content may still be needed, and confirm the retention policy covers the SharePoint site rather than only the team

### Scenario 5: Restricting team creation caused shadow IT

**Likely cause:** The request queue was slower than the alternative, so users moved data to tools outside the governed estate

**Resolution:** Return to self-service creation with naming, classification and expiry controls; governed sprawl is recoverable and data outside the tenant is not

### Scenario 6: Sensitivity labels exist but most teams have none

**Likely cause:** Labelling was not made mandatory at creation, so it applies only to teams created after the policy by users who bothered

**Resolution:** Require a label at creation and run a labelling campaign for existing teams, prioritising those with guest members

## Interview questions

### 1. What does creating a team actually create?

Considerably more than a chat workspace, and this is the fact most governance discussions skip. A team provisions a Microsoft 365 group, a SharePoint site, an Exchange mailbox and calendar, a OneNote notebook and a Planner plan, plus optional Power BI and Stream artefacts. Two consequences follow directly. Governance applied to Teams alone is incomplete, because the SharePoint site behind the team is where the files actually live and its external sharing setting is what determines exposure — which is why restricting Teams guest access while leaving SharePoint permissive achieves very little. And deleting a team deletes all of those objects, so deletion is a retention decision rather than a confirmation dialogue, and the retention policy needs to cover the SharePoint site rather than only the team object.

### 2. Should team creation be restricted?

Usually not, and the reasoning matters more than the answer. Restricted creation gives control on paper and produces a request queue; when that queue is slower than the alternative, people use something outside the tenant instead, and data leaving the governed estate is a worse outcome than sprawl inside it, because sprawl is recoverable and exfiltrated data is not. The workable position is open self-service creation combined with three controls that keep the estate describable: a naming policy so a tenant with thousands of teams is navigable rather than an undifferentiated list, mandatory sensitivity labelling at creation so access controls follow the label, and an expiry policy so abandonment is reclaimed automatically. That gives adoption and governability simultaneously, which restriction does not.

### 3. What is the highest-value Teams governance control?

Expiry policy, and it is the one most often left disabled because it feels risky. It requires an owner to renew periodically, and deletes the team after a retention window if nobody does — so abandonment is reclaimed without anyone running a cleanup project. The perceived risk is losing something needed, and archiving answers that almost completely: an archived team is read-only but still searchable, so the we might need it objection has a real response. The risk of not enabling it is the one people underweight — a tenant that accumulates indefinitely until nobody can inventory it, at which point remediation is a project with a business case rather than a policy setting. I would enable archiving first, then expiry, so the mitigation is in place before the control.

### 4. Why do ownerless teams matter so much?

Because a team with no owner cannot be governed at all — it cannot be renewed under an expiry policy, cannot be deleted cleanly, and has nobody to make a retention or classification decision about its contents. So ownerless teams survive every cleanup and the count only ever rises. The cause is almost always that group ownership is not part of the leaver process: when someone departs, their accounts are disabled and their group ownerships are simply orphaned. That means a scheduled reclamation job treats the symptom while the population regenerates with every departure. The durable fix is adding group ownership transfer to offboarding, and running reclamation as a backstop rather than as the primary mechanism.

## Certification alignment

- MS-700 — Managing Microsoft Teams
- MS-102 — Microsoft 365 Administrator
- SC-400 — Information Protection and Compliance Administrator
- SC-300 — Microsoft Identity and Access Administrator: external identities

## References

- Microsoft Learn: Microsoft 365 groups and Teams governance planning
- Microsoft Learn: Group expiration policy and archiving in Microsoft Teams
- Microsoft Learn: Guest access in Teams and the layers that control it
- Microsoft Learn: Sensitivity labels for Microsoft Teams, groups and sites

## Suggested video search

Microsoft Teams governance naming policy expiration policy sensitivity labels guest access SharePoint external sharing

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
