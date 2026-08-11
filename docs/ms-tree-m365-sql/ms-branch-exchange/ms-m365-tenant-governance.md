---
id: 'ms-m365-tenant-governance'
title: 'M365 Tenant Governance and Compliance'
level: 'Enterprise'
forest: 'Microsoft Ecosystem'
tree: 'Exchange/M365 & SQL Server'
branch: 'Exchange Online & Hybrid'
---

# M365 Tenant Governance and Compliance

**Level:** Enterprise
**Tree:** [Exchange/M365 & SQL Server](../README.md)
**Branch:** [Exchange Online & Hybrid](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# M365 Tenant Governance and Compliance

A Microsoft 365 tenant without governance decays into sprawl: ungoverned Teams, orphaned SharePoint sites, guest accounts that never expire, and data leaving through unmanaged channels. Enterprise governance covers identity lifecycle, collaboration guardrails, and information protection.

**Collaboration governance.** Decide who can create Microsoft 365 Groups/Teams (commonly restricted to a security group plus an approval flow), enforce naming conventions and expiration policies for groups, and use sensitivity labels on containers to control privacy, external sharing, and unmanaged-device access per site/team. Entra ID Governance adds access reviews (quarterly attestation of group and guest membership) and entitlement management (access packages bundling apps, sites, and groups with approval workflows and time-boxed assignments).

**External collaboration.** Configure B2B collaboration settings deliberately: allow/deny domain lists, guest access reviews, and cross-tenant access policies for trusted-organization MFA/device claims.

**Information protection.** Microsoft Purview provides the classification backbone: sensitivity labels (encryption, watermarking, container controls) published to users and auto-applied by classifiers; DLP policies across Exchange, SharePoint, OneDrive, Teams, and endpoints; retention policies and labels driving keep/delete lifecycle; and eDiscovery/Audit for legal response. Records management handles regulatory retention with disposition review.

Architect posture: governance is a product, not a project. Establish a governance board, codify policies as configuration baselines (verified by scripts or tools like Maester/M365DSC), monitor drift, and report KPIs - orphaned groups count, guests without reviews, DLP incident trends, label coverage percentage.

## Architecture and flow

```mermaid
flowchart TD
    GOV[Governance Board] --> POL[Policy Baselines as Code - M365DSC]
    POL --> ID[Identity Lifecycle]
    POL --> COLLAB[Collaboration Guardrails]
    POL --> IP[Information Protection - Purview]
    ID --> AR[Access Reviews + Entitlement Mgmt]
    COLLAB --> NAME[Naming + Expiration Policies]
    COLLAB --> SENS[Container Sensitivity Labels]
    IP --> DLP[DLP Policies]
    IP --> RET[Retention + Records]
    AR --> KPI[Drift + KPI Reporting]
    DLP --> KPI
    NAME --> KPI
```

## Commands

### Command 1

Connect Graph PowerShell for tenant governance reporting.

```text
Connect-MgGraph -Scopes 'Directory.Read.All','Group.Read.All'
```

### Command 2

List all Microsoft 365 groups with their expiration dates.

```text
Get-MgGroup -Filter "groupTypes/any(c:c eq 'Unified')" -All -Property DisplayName,ExpirationDateTime
```

### Command 3

List Purview sensitivity labels and where they apply (Security & Compliance PowerShell).

```text
Get-Label | Format-Table DisplayName, ContentType
```

### Command 4

Review DLP policies, their mode (test/enforce), and covered workloads.

```text
Get-DlpCompliancePolicy | Format-Table Name, Mode, Workload
```

### Command 5

List retention policies applied across the tenant.

```text
Get-RetentionCompliancePolicy | Format-Table Name, Enabled
```

## Automation scripts

### Get-TenantGovernanceReport.ps1

```powershell
#Requires -Modules Microsoft.Graph.Groups, Microsoft.Graph.Users
[CmdletBinding()]
param(
    [string]$OutputCsv = "C:\Reports\tenant-governance.csv",
    [int]$GuestStaleDays = 90
)
$ErrorActionPreference = "Stop"
Connect-MgGraph -Scopes "Group.Read.All","User.Read.All","AuditLog.Read.All" -NoWelcome

$findings = New-Object System.Collections.Generic.List[object]

# Orphaned Microsoft 365 groups (no owners)
$groups = Get-MgGroup -Filter "groupTypes/any(c:c eq 'Unified')" -All -Property Id,DisplayName
foreach ($g in $groups) {
    $owners = Get-MgGroupOwner -GroupId $g.Id -All -ErrorAction SilentlyContinue
    if (-not $owners -or $owners.Count -eq 0) {
        $findings.Add([pscustomobject]@{ Type = "OrphanedGroup"; Object = $g.DisplayName; Detail = "No owners assigned" })
    }
}

# Stale guest accounts
$cutoff = (Get-Date).AddDays(-$GuestStaleDays)
$guests = Get-MgUser -Filter "userType eq 'Guest'" -All -Property Id,DisplayName,Mail,SignInActivity
foreach ($u in $guests) {
    $last = $u.SignInActivity.LastSignInDateTime
    if (-not $last -or ([datetime]$last -lt $cutoff)) {
        $findings.Add([pscustomobject]@{ Type = "StaleGuest"; Object = $u.Mail; Detail = ("Last sign-in: " + ($last ?? "never")) })
    }
}

New-Item -ItemType Directory -Path (Split-Path $OutputCsv) -Force | Out-Null
$findings | Export-Csv -Path $OutputCsv -NoTypeInformation
Write-Output ("Governance findings: " + $findings.Count + " -> " + $OutputCsv)
if (($findings | Where-Object Type -eq "OrphanedGroup").Count -gt 0) {
    Write-Warning "Orphaned groups detected - assign owners or trigger expiration."
}
```

## Lab

**Objective:** Stand up core governance in a demo tenant: restricted group creation, expiration, sensitivity labels, and one DLP policy in test mode.

### Steps

1. Restrict M365 group creation to a GovernanceApproved security group via Entra group settings.
2. Enable a 180-day group expiration policy scoped to all groups with owner renewal email.
3. Create sensitivity labels Public, Internal, Confidential with Confidential enforcing encryption and guest-blocking on containers; publish to all users.
4. Create a DLP policy in test-with-notifications detecting financial data across Exchange, SharePoint, OneDrive, Teams.
5. Configure a quarterly access review for all guests in Teams-connected groups.
6. Run the governance report script and review findings.

### Validation

A non-approved user cannot create a Team; an approved user can.,Labeling a site Confidential blocks guest invitation on it.,Sending a test credit-card-pattern email raises a DLP policy tip and an incident report.,Access review generates decisions for guest accounts; report script lists stale guests.

## Operational automation

## Governance as code

- **Microsoft365DSC** exports and enforces tenant configuration (labels, DLP, CA, EXO settings) as DSC code in Git with drift reports.
- Graph API scheduled jobs: orphaned-group remediation (auto-assign manager as owner), guest lifecycle (disable after N days inactive, delete after review).
- Entitlement management access packages automate joiner access with approvals and expirations instead of manual group adds.
- Stream Purview DLP incidents and audit logs to Sentinel for correlation with insider-risk signals.

## Troubleshooting

### Scenario 1: Sensitivity label with encryption breaks a line-of-business app reading files.

**Likely cause:** App cannot decrypt protected content because it lacks MIP SDK integration or delegated rights.

**Resolution:** Exempt the workflow via label policy scoping, onboard the app with the MIP SDK, or use a label without encryption for that repository with compensating DLP.

### Scenario 2: Group expiration deleted an active project team.

**Likely cause:** No active owner received/actioned renewal email; activity-based auto-renewal not triggered because members used only chat channels meetings outside counted signals.

**Resolution:** Restore the group within 30 days via Entra deleted groups; enforce owner minimums (two owners) with automation.

### Scenario 3: DLP policy generates massive false positives.

**Likely cause:** Broad sensitive-info types with low confidence thresholds in enforce mode.

**Resolution:** Return to test mode, tune confidence levels and instance counts, add trainable classifiers or EDM for precision, then re-enforce.

### Scenario 4: Guests retain access after project end.

**Likely cause:** No access reviews or entitlement expiration; guests invited ad hoc directly to sites.

**Resolution:** Enforce quarterly guest access reviews with auto-remove on no-response, and require access packages for external collaboration.

## Interview questions

### 1. How do sensitivity labels and DLP complement each other?

Labels classify and protect content: they travel with the file, apply encryption and rights, and set container-level guardrails. DLP inspects content and context at egress points and enforces actions (block, encrypt, notify) based on conditions including labels. Labels are the persistent classification layer; DLP is the enforcement layer at boundaries. Mature designs auto-label via classifiers, then write DLP conditions against labels rather than re-matching raw patterns everywhere.

### 2. Design a guest lifecycle that balances collaboration and risk.

Entry: guests arrive only through entitlement management access packages with sponsor approval and expiration, or B2B invites restricted by domain allowlist. During: cross-tenant access policies require MFA/compliant-device claims from trusted tenants; sensitivity labels block guests on Confidential containers. Review: quarterly access reviews with owner attestation, auto-removal on non-response. Exit: inactivity automation disables at 90 days, deletes at 180 with soft-delete recovery. Everything reported as KPIs to the governance board.

### 3. What is Microsoft365DSC and why use it at enterprise scale?

An open-source PowerShell DSC framework covering hundreds of M365 settings across EXO, SharePoint, Teams, Purview, Entra, and Intune. It exports current tenant state to code, applies desired state idempotently, and reports drift. Enterprises use it for change control (config PRs with review), tenant cloning (dev/test parity), DR documentation, and compliance evidence - the tenant configuration becomes auditable Git history instead of portal clicks.

### 4. How would you approach retention when legal and storage teams conflict?

Separate the concerns: retention policies satisfy legal/regulatory minimums (keep X years), deletion policies control cost and risk (dispose after X unless on hold). Build a data map with legal to assign retention schedules per workload/record type, implement adaptive-scope retention policies plus record labels with disposition review for regulated content, and use eDiscovery holds for litigation as targeted overlays rather than tenant-wide keep-everything, which explodes storage and discovery cost.

## Certification alignment

- MS-102 - Implement compliance and governance in Microsoft 365
- SC-401 - Administer information security including Purview DLP and labels
- SC-100 - Design security governance and data protection strategy

## References

- Microsoft Learn - Microsoft 365 collaboration governance
- Microsoft Learn - Microsoft Purview data loss prevention
- Microsoft365DSC project documentation (microsoft365dsc.com)

## Suggested video search

Microsoft 365 tenant governance Purview sensitivity labels DLP architecture

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
