---
id: 'ms-pim-jit'
title: 'Entra Privileged Identity Management and Just-in-Time Role Activation'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Windows Server & Hybrid Identity'
branch: 'Entra ID & Hybrid Identity'
---

# Entra Privileged Identity Management and Just-in-Time Role Activation

**Level:** Advanced
**Tree:** [Windows Server & Hybrid Identity](../README.md)
**Branch:** [Entra ID & Hybrid Identity](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Privileged Identity Management and Just-in-Time Roles

PIM changes privileged access from **a property someone has** to **a state someone enters deliberately, briefly, and with a record**. That single shift is what it is for.

**It requires Entra ID P2.** On a tenant without it, none of this exists — a design assuming just-in-time activation on E3 does not work.

## Eligible versus active is the whole model

An **active** assignment is standing privilege — the role is held continuously, exactly as before.

An **eligible** assignment means the person can activate the role when they need it, subject to conditions, for a bounded period. Between activations they are an ordinary user.

The consequence that matters for security: **a compromised account with only eligible assignments holds no privilege at that moment**. The attacker must also satisfy whatever the activation requires — multifactor authentication, justification, approval — which converts a credential compromise into a much harder problem.

## Activation conditions are where the control actually lives

Eligibility alone changes little; the conditions do the work.

**Require MFA on activation** — separate from sign-in MFA, so the token cannot simply be replayed.

**Require justification**, which produces a searchable record of why privilege was used.

**Require approval** for the highest roles, which introduces a second person. This is the strongest control and the one that generates the most friction, so it belongs on Global Administrator rather than on everything.

**Maximum duration**, deliberately short — long enough for the task, not for the day.

**Require a ticket reference**, which links the activation to work that was authorised elsewhere.

## Access reviews close the loop

Eligibility accumulates exactly as standing privilege did. Someone eligible for a role they used once two years ago is still eligible, and PIM alone does not fix that.

**Recurring access reviews** — where the reviewer must affirmatively confirm continued need — are what stop eligibility becoming the new standing privilege. A review that defaults to approve is theatre.

## The break-glass exception

**At least two accounts must be excluded from PIM and from conditional access**, with permanently active Global Administrator, stored offline, monitored for any use.

The failure this prevents is real and has happened to many organisations: a conditional access or PIM misconfiguration locks every administrator out of the tenant, and there is no path back in. Break-glass accounts are the deliberate hole, and they must be **excluded from the controls they exist to survive**.

## Where it goes wrong

**Eligible-in-name-only**, where the maximum duration is set long enough that people activate once and stay privileged.

**Approval workflows with a single approver** who is on leave, which produces pressure to remove approval entirely.

**Applying it to Entra roles and not Azure resource roles**, which are separate scopes — a subscription Owner assignment is untouched by tenant role PIM.

**Never testing break-glass**, so nobody knows whether it works until the day it must.

## Architecture and flow

```mermaid
flowchart TD
    P["PIM changes privilege from a PROPERTY to a STATE"] --> P1["Entered deliberately, briefly, with a record"]
    P --> P2["REQUIRES ENTRA ID P2"]
    P2 --> P3["On E3 none of this exists - the design does not work"]
    M{"Eligible versus active is the whole model"} --> M1["ACTIVE - standing privilege, held continuously"]
    M --> M2["ELIGIBLE - can activate when needed, bounded period"]
    M2 --> M3["Between activations they are an ordinary user"]
    M3 --> M4["A compromised account holds NO privilege at that moment"]
    M4 --> M5["Attacker must also satisfy activation conditions"]
    M5 --> M6["Converts credential compromise into a much harder problem"]
    C["Conditions do the work - eligibility alone changes little"] --> C1["MFA ON ACTIVATION - separate from sign-in MFA"]
    C1 --> C1a["So the token cannot simply be replayed"]
    C --> C2["JUSTIFICATION - a searchable record of why"]
    C --> C3["APPROVAL - introduces a second person"]
    C3 --> C3a["Strongest control, most friction"]
    C3a --> C3b["Belongs on Global Administrator, not everything"]
    C --> C4["MAXIMUM DURATION - long enough for the task, not the day"]
    C --> C5["TICKET REFERENCE - links activation to authorised work"]
    R["Access reviews close the loop"] --> R1["Eligibility accumulates exactly as standing privilege did"]
    R1 --> R2["Eligible for a role used once two years ago, still eligible"]
    R2 --> R3["PIM alone does not fix that"]
    R --> R4["Recurring reviews with AFFIRMATIVE confirmation"]
    R4 --> R5["Stops eligibility becoming the new standing privilege"]
    R4 --> R6["A review defaulting to approve is theatre"]
    B["BREAK-GLASS is the deliberate exception"] --> B1["At least two accounts"]
    B1 --> B2["Excluded from PIM AND conditional access"]
    B2 --> B3["Permanently active Global Administrator"]
    B3 --> B4["Stored offline · monitored for any use"]
    B --> B5["Prevents a real and common failure"]
    B5 --> B6["A CA or PIM misconfiguration locks every admin out"]
    B6 --> B7["...and there is no path back in"]
    B --> B8["Excluded from the controls they exist to SURVIVE"]
    W["Where it goes wrong"] --> W1["Eligible in name only - duration long enough to stay privileged"]
    W --> W2["Single approver on leave"]
    W2 --> W3["Produces pressure to remove approval entirely"]
    W --> W4["Applied to Entra roles and NOT Azure resource roles"]
    W4 --> W5["Separate scopes - subscription Owner is untouched"]
    W --> W6["Break-glass never tested"]
    W6 --> W7["Nobody knows if it works until the day it must"]
```

## Commands

### Command 1

Confirm the tenant holds Entra ID P2, without which none of this exists

```text
Get-MgSubscribedSku | Where-Object { $_.ServicePlans.ServicePlanName -contains "AAD_PREMIUM_P2" } | Select-Object SkuPartNumber
```

### Command 2

List eligible assignments, which is the population that can activate rather than the population holding privilege

```text
Get-MgRoleManagementDirectoryRoleEligibilitySchedule -All | Select-Object PrincipalId, RoleDefinitionId, Status
```

### Command 3

Count standing active assignments, which are the ones PIM has not yet converted

```text
Get-MgRoleManagementDirectoryRoleAssignmentSchedule -All | Where-Object { $_.AssignmentType -eq "Assigned" } | Measure-Object
```

### Command 4

Read the activation policies where the actual control lives, since eligibility alone changes little

```text
Get-MgPolicyRoleManagementPolicy -Filter "scopeId eq '/' and scopeType eq 'DirectoryRole'" | Select-Object Id, DisplayName
```

### Command 5

Check that recurring access reviews exist, which is what stops eligibility becoming the new standing privilege

```text
Get-MgIdentityGovernanceAccessReviewDefinition -All | Select-Object DisplayName, Status, @{n='Recurs';e={$_.Settings.Recurrence.Pattern.Type}}
```

### Command 6

Read activation history, which is the record that makes privileged use auditable

```text
Get-MgAuditLogDirectoryAudit -Filter "category eq 'RoleManagement'" -Top 20 | Select-Object ActivityDisplayName, ActivityDateTime, InitiatedBy
```

### Command 7

Verify break-glass accounts are excluded from conditional access, since they exist to survive a misconfiguration of it

```text
Get-MgIdentityConditionalAccessPolicy | Select-Object DisplayName, State, @{n='ExcludedUsers';e={$_.Conditions.Users.ExcludeUsers.Count}}
```

## Automation scripts

### audit-pim-posture.ps1

```powershell
# Audits Privileged Identity Management posture, leading with the three things that make
# the difference between PIM as a control and PIM as a configuration.
#
#   1. STANDING ACTIVE ASSIGNMENTS. PIM changes privilege from a property someone has to a
#      state they enter deliberately. An active assignment is standing privilege - exactly
#      what existed before - so every one of them is a role PIM has not yet converted.
#   2. ACTIVATION CONDITIONS. Eligibility alone changes very little; the conditions do the
#      work. MFA on activation matters specifically because it is separate from sign-in MFA,
#      so a stolen token cannot simply be replayed. Approval is the strongest control and
#      generates the most friction, which is why it belongs on Global Administrator rather
#      than on everything.
#   3. BREAK-GLASS. At least two accounts excluded from PIM and from conditional access,
#      permanently active Global Administrator, stored offline, monitored for any use. This
#      prevents a real and common failure: a conditional access or PIM misconfiguration
#      locking every administrator out of the tenant with no path back in. They must be
#      excluded from the controls they exist to survive.
#
# It also checks access reviews, because eligibility accumulates exactly as standing
# privilege did - someone eligible for a role they used once two years ago is still
# eligible, and PIM alone does not fix that.

[CmdletBinding()]
param([string[]]$BreakGlassUpn = @())
$ErrorActionPreference = 'Stop'

if (-not (Get-MgContext)) {
    throw 'Not connected. Connect-MgGraph -Scopes "RoleManagement.Read.Directory","Policy.Read.All","AuditLog.Read.All","Directory.Read.All"'
}

$findings = 0

# --- licence gate -----------------------------------------------------------------------------
$p2 = Get-MgSubscribedSku | Where-Object { $_.ServicePlans.ServicePlanName -contains 'AAD_PREMIUM_P2' }
if (-not $p2) {
    Write-Host 'ENTRA ID P2 NOT PRESENT.'
    Write-Host 'Privileged Identity Management requires P2, which means E5 or the standalone'
    Write-Host 'add-on. On this tenant just-in-time role activation does not exist at all, so'
    Write-Host 'any design depending on it will fail at implementation.'
    exit 1
}
Write-Host ('Entra ID P2 present via {0}' -f ($p2.SkuPartNumber -join ', '))
Write-Host ''

# --- standing versus eligible -------------------------------------------------------------------
Write-Host 'ASSIGNMENT MODEL'
$eligible = @(Get-MgRoleManagementDirectoryRoleEligibilitySchedule -All -ErrorAction SilentlyContinue)
$active   = @(Get-MgRoleManagementDirectoryRoleAssignmentSchedule -All -ErrorAction SilentlyContinue |
              Where-Object { $_.AssignmentType -eq 'Assigned' })

Write-Host ('  eligible assignments : {0}' -f $eligible.Count)
Write-Host ('  standing ACTIVE      : {0}' -f $active.Count)

if ($active.Count -gt 0) {
    Write-Host '  Standing active assignments are privilege held continuously - the state PIM'
    Write-Host '  exists to remove. A compromised account with only ELIGIBLE assignments holds'
    Write-Host '  no privilege at that moment; one with an active assignment holds all of it.'
    $roleNames = @{}
    foreach ($a in ($active | Select-Object -First 10)) {
        if (-not $roleNames.ContainsKey($a.RoleDefinitionId)) {
            $rd = Get-MgRoleManagementDirectoryRoleDefinition -UnifiedRoleDefinitionId $a.RoleDefinitionId -ErrorAction SilentlyContinue
            $roleNames[$a.RoleDefinitionId] = if ($rd) { $rd.DisplayName } else { $a.RoleDefinitionId }
        }
        Write-Host ('    {0}' -f $roleNames[$a.RoleDefinitionId])
    }
    $findings++
}

# --- activation conditions ---------------------------------------------------------------------------
Write-Host ''
Write-Host 'ACTIVATION CONDITIONS'
$policies = Get-MgPolicyRoleManagementPolicy -Filter "scopeId eq '/' and scopeType eq 'DirectoryRole'" -ErrorAction SilentlyContinue
if (-not $policies) {
    Write-Host '  could not read role management policies'
} else {
    foreach ($pol in ($policies | Select-Object -First 8)) {
        $rules = Get-MgPolicyRoleManagementPolicyRule -UnifiedRoleManagementPolicyId $pol.Id -ErrorAction SilentlyContinue
        $mfa      = $rules | Where-Object { $_.Id -match 'Enablement_EndUser_Assignment' }
        $approval = $rules | Where-Object { $_.Id -match 'Approval_EndUser_Assignment' }
        $expiry   = $rules | Where-Object { $_.Id -match 'Expiration_EndUser_Assignment' }

        $maxDur = if ($expiry) { $expiry.AdditionalProperties['maximumDuration'] } else { $null }
        $needsApproval = if ($approval) { $approval.AdditionalProperties['setting'].isApprovalRequired } else { $false }

        Write-Host ('  {0,-42} maxDuration={1} approval={2}' -f $pol.DisplayName, ($maxDur -replace 'PT',''), $needsApproval)

        if ($maxDur -and $maxDur -match 'PT(\d+)H' -and [int]$Matches[1] -gt 8) {
            Write-Host '      MAXIMUM DURATION OVER 8 HOURS. This is eligible in name only - people'
            Write-Host '      activate once and stay privileged for the working day.'
            $findings++
        }
    }
}

# --- access reviews -----------------------------------------------------------------------------------
Write-Host ''
Write-Host 'ACCESS REVIEWS'
$reviews = @(Get-MgIdentityGovernanceAccessReviewDefinition -All -ErrorAction SilentlyContinue)
if ($reviews.Count -eq 0) {
    Write-Host '  NONE CONFIGURED. Eligibility accumulates exactly as standing privilege did -'
    Write-Host '  someone eligible for a role they used once two years ago is still eligible,'
    Write-Host '  and PIM alone does not fix that. Recurring reviews requiring affirmative'
    Write-Host '  confirmation are what stop eligibility becoming the new standing privilege.'
    $findings++
} else {
    foreach ($r in ($reviews | Select-Object -First 8)) {
        $rec = $r.Settings.Recurrence.Pattern.Type
        Write-Host ('  {0,-40} status={1} recurrence={2}' -f $r.DisplayName, $r.Status, ($rec ?? 'ONE-OFF'))
        if (-not $rec) {
            Write-Host '      one-off rather than recurring'
            $findings++
        }
    }
}

# --- break-glass ------------------------------------------------------------------------------------------
Write-Host ''
Write-Host 'BREAK-GLASS'
if ($BreakGlassUpn.Count -lt 2) {
    Write-Host '  Fewer than two break-glass accounts supplied. At least two are needed, with'
    Write-Host '  permanently active Global Administrator, stored offline and monitored for any'
    Write-Host '  use. Pass them with -BreakGlassUpn to check their exclusions.'
    $findings++
} else {
    $caPolicies = Get-MgIdentityConditionalAccessPolicy -ErrorAction SilentlyContinue
    foreach ($upn in $BreakGlassUpn) {
        $u = Get-MgUser -Filter "userPrincipalName eq '$upn'" -ErrorAction SilentlyContinue
        if (-not $u) { Write-Host ("  {0}: NOT FOUND" -f $upn); $findings++; continue }

        $notExcluded = @($caPolicies | Where-Object {
            $_.State -eq 'enabled' -and $_.Conditions.Users.ExcludeUsers -notcontains $u.Id
        })
        if ($notExcluded.Count -gt 0) {
            Write-Host ("  {0}: NOT EXCLUDED from {1} enabled CA policy/policies" -f $upn, $notExcluded.Count)
            Write-Host '      Break-glass accounts must be excluded from the controls they exist to'
            Write-Host '      survive. A conditional access misconfiguration that locks out every'
            Write-Host '      administrator has happened to many organisations, and without a'
            Write-Host '      working exclusion there is no path back into the tenant.'
            $findings++
        } else {
            Write-Host ("  {0}: excluded from all enabled CA policies" -f $upn)
        }
    }
}

Write-Host ''
Write-Host 'Also check Azure RESOURCE roles separately. PIM for Entra directory roles and PIM'
Write-Host 'for Azure resource roles are different scopes - a subscription Owner assignment is'
Write-Host 'entirely untouched by tenant role configuration, and that gap is easy to miss.'

if ($findings -gt 0) { exit 1 }
exit 0
```

## Lab

**Objective:** Convert standing privilege to eligible assignments and demonstrate that the activation conditions rather than eligibility provide the control.

### Steps

1. Confirm the tenant holds Entra ID P2 and record what would be unavailable without it.
2. List standing active role assignments and identify the highest-privilege one.
3. Convert it to an eligible assignment and confirm the user no longer holds the role.
4. Activate the role with no conditions configured and time how long it takes.
5. Add a requirement for MFA on activation and repeat, noting it is separate from sign-in MFA.
6. Add a justification requirement and confirm the text appears in the audit log.
7. Add approval for one role and attempt activation as the eligible user.
8. Set a maximum duration long enough that the user stays privileged all day, and explain why that defeats the purpose.
9. Verify break-glass accounts are excluded from every enabled conditional access policy.
10. Check whether Azure resource role assignments are covered, and record the finding.

### Validation

The user demonstrably holds no privilege between activations.,MFA on activation is shown to be a separate challenge from sign-in MFA.,The justification text is retrievable from the audit log.,Azure resource roles are confirmed to be a separate scope from directory roles.

## Operational automation

## Automating privileged access assurance

**Report standing active assignments as the primary metric.** Every one is privilege PIM has not converted, and the eligible count alone looks good while standing privilege persists underneath it.

**Alert on activation maximum durations longer than a working task.** A long duration makes eligibility nominal — people activate once in the morning and remain privileged, which is the previous model with extra steps.

**Verify break-glass exclusions on every conditional access policy change.** A new policy without the exclusion is exactly how organisations lock themselves out, and it is added one policy at a time.

**Check Azure resource roles separately from directory roles.** They are different scopes, and a subscription Owner assignment is untouched by tenant role configuration.

## Troubleshooting

### Scenario 1: Just-in-time activation cannot be configured

**Likely cause:** The tenant lacks Entra ID P2, which PIM requires

**Resolution:** Confirm licensing before designing around it; on E3 the capability does not exist and no configuration will produce it

### Scenario 2: PIM is deployed and privilege still appears permanent

**Likely cause:** Assignments are active rather than eligible, so the roles are held continuously exactly as before

**Resolution:** Report standing active assignments explicitly; eligible counts look healthy while standing privilege persists

### Scenario 3: Users activate once and remain privileged all day

**Likely cause:** The maximum activation duration is set long enough to cover a working day

**Resolution:** Set durations to the length of a task rather than a shift; a long duration makes eligibility nominal

### Scenario 4: Every administrator was locked out of the tenant

**Likely cause:** A conditional access or PIM misconfiguration applied to all accounts with no working break-glass exclusion

**Resolution:** Maintain at least two break-glass accounts with permanently active Global Administrator, excluded from the controls they exist to survive, and test them

### Scenario 5: A subscription Owner retained standing privilege despite PIM

**Likely cause:** PIM for Entra directory roles and PIM for Azure resource roles are separate scopes

**Resolution:** Configure both; tenant role coverage says nothing about resource role assignments

### Scenario 6: Approval requirements were removed after complaints

**Likely cause:** A single approver created a bottleneck, particularly during leave

**Resolution:** Configure multiple approvers and apply approval only to the highest roles, since it is the strongest control and the most friction

## Interview questions

### 1. What does PIM actually change?

It converts privileged access from a property someone has into a state they enter deliberately, briefly and with a record. The model is eligible versus active: an active assignment is standing privilege held continuously, which is exactly the situation that existed before, while an eligible assignment means the person can activate the role when needed, subject to conditions, for a bounded period — and between activations they are an ordinary user. The security consequence is the important part: a compromised account holding only eligible assignments holds no privilege at that moment. The attacker also has to satisfy whatever activation requires, which might be MFA, justification or approval, and that converts a credential compromise from an immediate escalation into a substantially harder problem. It does require Entra ID P2, so on an E3 tenant none of this exists.

### 2. Is eligibility enough on its own?

No — eligibility alone changes very little, and the conditions are where the control actually lives. Require MFA on activation, and note that it matters specifically because it is separate from sign-in MFA, so a stolen session token cannot simply be replayed to activate. Require justification, which produces a searchable record of why privilege was used. Require approval on the highest roles, which introduces a second person — that is the strongest control and generates the most friction, which is why it belongs on Global Administrator rather than on everything. Set a maximum duration that is long enough for a task and not for a working day, because a long duration makes eligibility purely nominal: people activate once in the morning and stay privileged, which is the old model with extra clicks.

### 3. What does PIM not fix?

Accumulation. Eligibility grows exactly the way standing privilege did — someone eligible for a role they used once two years ago is still eligible, and nothing in PIM removes it. So recurring access reviews are what close the loop, and specifically reviews where the reviewer must affirmatively confirm continued need rather than reviews that default to approve, which are theatre. The other thing it does not automatically cover is scope: PIM for Entra directory roles and PIM for Azure resource roles are separate, so a beautifully configured tenant can sit alongside subscription Owner assignments that are entirely standing. That gap is easy to miss because the tenant-level reporting looks complete.

### 4. How do break-glass accounts fit?

They are the deliberate exception, and they are non-negotiable. At least two accounts with permanently active Global Administrator, excluded from PIM and from conditional access, credentials stored offline, and monitored so any use raises an alert. The failure they prevent is real and has happened to a great many organisations: a conditional access or PIM misconfiguration applies to every administrator, everyone is locked out of the tenant, and there is no path back in — you are dependent on vendor support to recover. The subtlety worth stating is that they must be excluded from the controls they exist to survive, which means every new conditional access policy needs the exclusion added. That gets missed one policy at a time, so I would verify it on every policy change rather than at deployment. And they need testing, because otherwise nobody knows whether they work until the day everything depends on it.

## Certification alignment

- Microsoft Identity and Access Administrator (SC-300) — privileged identity management
- Microsoft Cybersecurity Architect Expert (SC-100) — privileged access strategy
- Azure Solutions Architect Expert (AZ-305) — identity and governance design
- ISACA CISA — privileged access controls and review

## References

- Microsoft Learn: Privileged Identity Management for Entra roles
- Microsoft Learn: PIM for Azure resource roles
- Microsoft: manage emergency access accounts in Entra ID
- Microsoft Learn: Entra ID access reviews

## Suggested video search

Entra Privileged Identity Management eligible active assignment activation MFA justification approval access review break glass Azure resource roles

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
