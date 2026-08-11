---
id: 'ms-graph-api-sdk'
title: 'Microsoft Graph API and Graph PowerShell SDK for Entra ID and Microsoft 365 Automation'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Estate Automation: PowerShell, Graph and Configuration'
branch: 'PowerShell and Microsoft Graph'
---

# Microsoft Graph API and Graph PowerShell SDK for Entra ID and Microsoft 365 Automation

**Level:** Advanced
**Tree:** [Microsoft Estate Automation: PowerShell, Graph and Configuration](../README.md)
**Branch:** [PowerShell and Microsoft Graph](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Microsoft Graph API and Graph PowerShell SDK

Microsoft Graph is the single API for the whole Microsoft 365 and Entra estate, and it matters now because **the modules it replaced are retired**. MSOnline and AzureAD are deprecated, and scripts built on them are on a countdown rather than merely being old-fashioned. Anyone maintaining Microsoft automation is doing a Graph migration whether they have scheduled it or not.

## One endpoint, one permission model

Every resource — users, groups, devices, mailboxes, Teams, sign-in logs, policies — is reachable at graph.microsoft.com under a versioned path. **v1.0** is generally available and stable; **beta** carries the newest capability and **no compatibility guarantee**, which makes it fine for exploration and a liability in a production runbook that nobody revisits.

Authentication is Entra ID OAuth, and the distinction that governs every design decision is **delegated versus application permissions**:

- **Delegated** acts as a signed-in user, and the effective permission is the **intersection** of what the app was granted and what that user can do. Consent may be user-level or admin-level.
- **Application** acts as the service with no user, always requires **admin consent**, and applies **tenant-wide** with no user-level ceiling.

That asymmetry is where over-permissioning happens. **User.Read.All** as a delegated permission lets the app read what the signed-in admin could read anyway; the same string as an application permission lets the app read **every user in the tenant, forever, with no interactive session**. Requesting the application variant because a delegated one was inconvenient is the most common way a Graph app becomes a standing risk.

## Least privilege has a real ceiling here

Graph permissions are coarse in places. There is no permission for *read only the users in this one department*; you get **User.Read.All** or nothing. Where the API cannot express the boundary, the boundary has to move: **administrative units** scope directory roles, and **application access policies** restrict which mailboxes an app may touch in Exchange. Without one of those, a mail-reading app can read every mailbox in the organisation, which is rarely what anyone intended.

## Practical mechanics that decide whether a script survives

**Paging.** Collections return in pages with an **@odata.nextLink**. A script that reads the first page silently processes 100 of 40,000 users and reports success. The SDK's **-All** switch handles it; raw REST calls must follow the link.

**Throttling.** Graph returns **429** with a **Retry-After** header, and honouring that header is the difference between a script that completes and one that is progressively throttled into failure.

**Consistency level.** Advanced queries — **$count**, **$search**, some **$filter** — require the **ConsistencyLevel: eventual** header, and omitting it produces an unhelpful error.

**Migrate on capability, not on syntax.** The Graph SDK is not a drop-in replacement: cmdlet names, output shapes and property names differ from AzureAD. A find-and-replace migration produces scripts that run and return the wrong thing.

## Credentials

Use a **certificate or a federated credential**, never a client secret with a long life. In Azure-hosted automation a **managed identity** removes the credential entirely — the strongest available position, because a secret that does not exist cannot leak.

## Architecture and flow

```mermaid
flowchart TD
    W["Why now"] --> W1["MSOnline and AzureAD modules are RETIRED"]
    W1 --> W2["Existing scripts are on a countdown, not merely dated"]
    G["One API for the estate"] --> G1["graph.microsoft.com - users, groups, devices, mail, Teams, logs, policies"]
    G --> V1["v1.0 - GA and stable"]
    G --> V2["beta - newest capability, NO compatibility guarantee"]
    V2 --> V3["Fine for exploration; a liability in an unrevisited runbook"]
    P{"Permission model - governs every design decision"} --> P1["DELEGATED - acts as signed-in user"]
    P1 --> P2["Effective = INTERSECTION of app grant and user rights"]
    P --> P3["APPLICATION - no user, admin consent, TENANT-WIDE"]
    P3 --> P4["No user-level ceiling"]
    P2 --> X["User.Read.All delegated = what the admin could read anyway"]
    P4 --> Y["User.Read.All application = EVERY user, forever, no session"]
    Y --> Z["Choosing application because delegated was inconvenient = standing risk"]
    C["Least privilege has a ceiling"] --> C1["No permission for 'only this department'"]
    C1 --> C2["Move the boundary instead:"]
    C2 --> C3["Administrative units scope directory roles"]
    C2 --> C4["Application access policy restricts which MAILBOXES"]
    M["Mechanics that decide survival"] --> M1["PAGING - nextLink; first page = 100 of 40,000 and reports success"]
    M --> M2["THROTTLING - 429 with Retry-After; honour it or be throttled to failure"]
    M --> M3["ConsistencyLevel: eventual for count, search, some filter"]
    M --> M4["Migrate on CAPABILITY - names, shapes, properties all differ from AzureAD"]
    K["Credentials"] --> K1["Certificate or federated credential, never a long-lived secret"]
    K1 --> K2["Managed identity in Azure-hosted automation = no credential at all"]
```

## Commands

### Command 1

Connect with delegated scopes — effective access is the intersection of these and the signed-in user rights

```text
Connect-MgGraph -Scopes "User.Read.All","Group.Read.All" -NoWelcome
```

### Command 2

Connect non-interactively with a certificate rather than a client secret, which is the supported automation path

```text
Connect-MgGraph -ClientId <appId> -TenantId <tenantId> -CertificateThumbprint <thumbprint>
```

### Command 3

Show which identity and which scopes are actually in effect before troubleshooting any permission error

```text
Get-MgContext | Select-Object ClientId,TenantId,AuthType,Scopes
```

### Command 4

Retrieve every user with -All so paging is handled — omitting it silently returns only the first page

```text
Get-MgUser -All -Property Id,DisplayName,UserPrincipalName,AccountEnabled,SignInActivity
```

### Command 5

Run an advanced query, which requires the eventual consistency header or fails with an unhelpful error

```text
Get-MgUser -Filter "accountEnabled eq false" -CountVariable c -ConsistencyLevel eventual -All
```

### Command 6

Call a raw Graph endpoint for anything the SDK does not surface as a cmdlet

```text
Invoke-MgGraphRequest -Method GET -Uri "https://graph.microsoft.com/v1.0/auditLogs/signIns?$top=50"
```

### Command 7

Map a REST endpoint to the corresponding SDK cmdlet, which is how a Graph migration is actually done

```text
Find-MgGraphCommand -Uri "/users/{id}/memberOf" -Method GET
```

### Command 8

Discover which permission a task needs before requesting one that is broader than required

```text
Find-MgGraphPermission "mail" -PermissionType Application
```

### Command 9

Restrict an application with mailbox permissions to a defined group, because Graph itself cannot express that boundary

```text
New-ApplicationAccessPolicy -AppId <appId> -PolicyScopeGroupId svc-mail-scope@contoso.com -AccessRight RestrictAccess
```

## Automation scripts

### Audit-GraphAppPermissions.ps1

```powershell
# Finds the Graph applications that can read or write the whole tenant.
# Application permissions have no user-level ceiling, so an over-granted app is
# standing tenant-wide access with no interactive session behind it - which is
# both the most common Graph mistake and the least visible one.
[CmdletBinding()]
param(
    [string]$OutFile = 'graph-app-permissions.csv',
    [string[]]$HighRisk = @(
        'Directory.ReadWrite.All','User.ReadWrite.All','Group.ReadWrite.All',
        'Mail.Read','Mail.ReadWrite','Files.ReadWrite.All','Sites.FullControl.All',
        'RoleManagement.ReadWrite.Directory','Application.ReadWrite.All'
    )
)
$ErrorActionPreference = 'Stop'

if (-not (Get-MgContext)) {
    Write-Error 'Not connected. Run: Connect-MgGraph -Scopes "Application.Read.All","Directory.Read.All"'
    exit 1
}

$graphAppId = '00000003-0000-0000-c000-000000000000'
$graphSp = Get-MgServicePrincipal -Filter "appId eq '$graphAppId'" -ErrorAction Stop
$roleMap = @{}
$graphSp.AppRoles | ForEach-Object { $roleMap[$_.Id] = $_.Value }

$rows = New-Object System.Collections.Generic.List[object]
$sps = Get-MgServicePrincipal -All

foreach ($sp in $sps) {
    $grants = Get-MgServicePrincipalAppRoleAssignment -ServicePrincipalId $sp.Id -ErrorAction SilentlyContinue |
        Where-Object { $_.ResourceId -eq $graphSp.Id }
    foreach ($g in $grants) {
        $perm = $roleMap[$g.AppRoleId]
        if (-not $perm) { continue }
        $rows.Add([pscustomobject]@{
            Application = $sp.DisplayName
            AppId       = $sp.AppId
            Permission  = $perm
            Type        = 'Application (tenant-wide, no user ceiling)'
            HighRisk    = ($HighRisk -contains $perm)
            Created     = $sp.AdditionalProperties.createdDateTime
        })
    }
}

if ($rows.Count -eq 0) { Write-Host 'No Graph application permissions granted.'; return }

$rows | Sort-Object -Property HighRisk -Descending | Export-Csv -Path $OutFile -NoTypeInformation
Write-Host ("Application permission grants: {0} -> {1}" -f $rows.Count, $OutFile)

$risky = @($rows | Where-Object { $_.HighRisk })
if ($risky.Count) {
    Write-Host ''
    Write-Warning ("{0} HIGH-RISK tenant-wide grant(s):" -f $risky.Count)
    $risky | Select-Object Application, Permission | Format-Table -AutoSize
    Write-Host 'For each of these, ask two questions:'
    Write-Host '  1. Could this be DELEGATED instead? Delegated is capped by the user rights.'
    Write-Host '  2. If it must be application, is the scope narrowed outside Graph -'
    Write-Host '     administrative units for directory roles, application access policy for mailboxes?'
    Write-Host '     Graph itself cannot express "only this subset", so the boundary must move.'
    exit 1
}

Write-Host 'No high-risk application permissions found.'
```

## Lab

**Objective:** Prove the delegated versus application permission asymmetry with your own tenant, reproduce the silent paging failure, and narrow an application permission using a boundary Graph itself cannot express.

### Steps

1. Connect interactively with a delegated User.Read.All scope and read users; note whose rights bound the result.
2. Register an app, grant the application variant of the same permission with admin consent, and connect non-interactively with a certificate.
3. Read users again and confirm the app returns every user with no signed-in session involved.
4. Retrieve users without the -All switch on a directory with more than one page and count the results.
5. Repeat with -All and compare the counts, confirming the first call silently under-reported.
6. Run a query using $count or $search without the ConsistencyLevel header and observe the error, then add the header.
7. Trigger throttling with a tight loop and inspect the 429 response and its Retry-After header.
8. Grant an app Mail.Read, then apply an application access policy scoping it to one group and confirm other mailboxes are refused.
9. Run the permission audit script and review every application-permission grant in the tenant.

### Validation

The delegated result is bounded by the signed-in user rights while the application result is not, demonstrated with counts.,The call without -All returns fewer objects than the call with it, and the difference is stated.,The advanced query fails without ConsistencyLevel and succeeds with it.,A 429 response with Retry-After is captured.,After the application access policy, the app can read the scoped mailboxes and is refused the others.

## Operational automation

## Automating against Graph safely

**Default to delegated permissions and justify every application permission in writing.** Application permissions are tenant-wide with no user-level ceiling, so each one is standing access that survives every personnel change. The justification belongs next to the app registration, because the person who removes it later will not remember why it was granted.

**Use certificates, federated credentials or a managed identity — never a long-lived client secret.** In Azure-hosted automation a managed identity removes the credential entirely, which is the strongest position available.

**Pin the API version explicitly and treat beta as an exception with a review date.** A runbook on beta will break on a schedule Microsoft sets and you do not see.

**Handle paging and 429 in a shared helper, not per script.** Both failures are silent-ish — one under-reports, the other degrades — and both are exactly the kind of thing every script gets subtly wrong when each author solves it again.

**Audit application-permission grants on a schedule.** They accumulate, nobody reviews them, and a tenant-wide grant from a proof of concept three years ago looks identical to a current one.

## Troubleshooting

### Scenario 1: A script reports success but processed far fewer objects than the directory contains

**Likely cause:** Graph returns collections in pages and the script read only the first page, ignoring the nextLink

**Resolution:** Use the -All switch on SDK cmdlets, or follow @odata.nextLink until it is absent for raw REST; treat any collection call without paging as a defect

### Scenario 2: A query using $count or $search fails with an unhelpful error

**Likely cause:** Advanced queries require the ConsistencyLevel eventual header, which is not sent by default

**Resolution:** Add -ConsistencyLevel eventual, and pair it with -CountVariable where you need the total

### Scenario 3: A long-running job slows down and then starts failing

**Likely cause:** Graph is throttling with 429 responses and the script is retrying immediately or not at all

**Resolution:** Honour the Retry-After header rather than using a fixed backoff, and batch requests where the API supports it to reduce call volume

### Scenario 4: An app can read every mailbox in the organisation when it was only meant to read one

**Likely cause:** Mail.Read as an application permission is tenant-wide, and Graph has no permission expressing a mailbox subset

**Resolution:** Apply an Exchange application access policy scoping the app to a mail-enabled security group — the boundary has to be enforced outside Graph because the API cannot express it

### Scenario 5: A migrated script runs without error but returns different data than the AzureAD version did

**Likely cause:** The Graph SDK is not a drop-in replacement — cmdlet names, output shapes and property names differ, so a find-and-replace migration produces working scripts with wrong results

**Resolution:** Migrate by capability using Find-MgGraphCommand to map endpoints, and validate output against the old script rather than assuming equivalence

### Scenario 6: Automation stopped working and the app registration looks unchanged

**Likely cause:** A client secret expired, which is the predictable failure mode of secret-based authentication

**Resolution:** Move to a certificate, federated credential or managed identity; if a secret must remain, alert on expiry well ahead of the date rather than discovering it at failure

## Interview questions

### 1. What is the difference between delegated and application permissions in Graph?

Delegated permissions act on behalf of a signed-in user, and the effective access is the intersection of what the application was granted and what that user is actually allowed to do — so the user rights form a ceiling. Application permissions act as the service itself with no user present, always require admin consent, and apply tenant-wide with no ceiling at all. That asymmetry is where over-permissioning happens: User.Read.All as a delegated permission lets the app read whatever the signed-in administrator could read anyway, whereas the same string as an application permission lets it read every user in the tenant, indefinitely, with no interactive session behind it. Teams frequently choose the application variant because the delegated flow was inconvenient for a scheduled job, and the result is standing tenant-wide access that survives every personnel change and that nobody reviews.

### 2. Why do Graph scripts silently under-report?

Paging. Collections come back one page at a time with an @odata.nextLink pointing at the next, and a script that reads the response and stops has processed the first hundred of forty thousand users while reporting complete success — there is no error, no warning, and the output looks entirely plausible. That makes it more dangerous than an outright failure, because a compliance report built on it is confidently wrong. The SDK handles it with the -All switch and raw REST calls have to follow the link until it is absent. I would treat any collection call without explicit paging as a defect in review, and put paging in a shared helper rather than leaving each author to rediscover it, which is also true of 429 throttling handling for the same reason.

### 3. How do you achieve least privilege when Graph permissions are coarse?

By moving the boundary outside Graph, because in several areas the API genuinely cannot express what you need. There is no permission for read only the users in this department — you get User.Read.All or nothing — and there is no permission for read only this mailbox. Where the API cannot draw the line, two mechanisms can: administrative units scope directory roles to a subset of the directory, and Exchange application access policies restrict which mailboxes an application may touch. Without one of those, an app granted Mail.Read can read every mailbox in the organisation, which is almost never what was intended and is rarely noticed because it works correctly for the intended mailbox too. The general principle is that when a permission model is coarser than your requirement, the requirement has to be enforced by a different control rather than assumed.

### 4. How would you approach migrating an estate off the AzureAD and MSOnline modules?

By capability rather than by syntax, because the Graph SDK is explicitly not a drop-in replacement — cmdlet names differ, output shapes differ, and property names differ, so a find-and-replace migration produces scripts that run cleanly and return the wrong thing, which is worse than scripts that fail. The workable method is to inventory what each script actually does, use Find-MgGraphCommand to map the REST endpoint to the corresponding SDK cmdlet, and validate the new output against the old rather than assuming equivalence. I would also treat the migration as the moment to fix the two things those old scripts almost always got wrong: authentication moves from a long-lived secret to a certificate, federated credential or managed identity, and permissions get re-examined rather than carried over — since the retired modules had a different permission model, a like-for-like carry-over usually grants more than the task needs.

## Certification alignment

- SC-300 — Microsoft Identity and Access Administrator
- MS-102 — Microsoft 365 Administrator
- AZ-204 — Developing Solutions for Microsoft Azure: Microsoft Graph integration
- AZ-800 — Administering Windows Server Hybrid Core Infrastructure

## References

- Microsoft Learn: Microsoft Graph overview, versioning and v1.0 versus beta
- Microsoft Learn: Microsoft Graph permissions reference — delegated versus application
- Microsoft Learn: Migrate from Azure AD PowerShell and MSOnline to Microsoft Graph PowerShell
- Microsoft Learn: Graph throttling guidance and paging with nextLink

## Suggested video search

Microsoft Graph PowerShell SDK migration AzureAD MSOnline deprecation delegated vs application permissions paging throttling

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
