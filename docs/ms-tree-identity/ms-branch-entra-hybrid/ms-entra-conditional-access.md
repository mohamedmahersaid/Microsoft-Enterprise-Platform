---
id: 'ms-entra-conditional-access'
title: 'Conditional Access and Zero Trust Sign-in'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Windows Server & Hybrid Identity'
branch: 'Entra ID & Hybrid Identity'
---

# Conditional Access and Zero Trust Sign-in

**Level:** Advanced
**Tree:** [Windows Server & Hybrid Identity](../README.md)
**Branch:** [Entra ID & Hybrid Identity](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Conditional Access and Zero Trust Sign-in

Conditional Access (CA) is the policy engine at the heart of Microsoft Zero Trust: every token issuance is evaluated against signals (user, group, role, device compliance, location, sign-in and user risk, client app, application sensitivity) and results in grant, block, or grant-with-controls (MFA, compliant device, app protection policy, sign-in frequency, token protection).

Architect-grade design principles:

- **Start from a policy framework**, not ad-hoc rules. A proven baseline set: block legacy authentication; require MFA (preferably phishing-resistant: FIDO2, Windows Hello, certificate) for all users; require compliant or hybrid-joined devices for corporate apps; require MFA and phishing-resistant methods for admins; block or heavily restrict unsupported platforms; protect security registration with strict conditions; risk-based policies with Entra ID Protection (block high user risk, require password change on high sign-in risk where PHS enabled).
- **Always maintain break-glass accounts** - at least two cloud-only accounts excluded from all CA policies, with FIDO2 keys in a safe, monitored for any use.
- **Use report-only mode** before enforcement; study Insights workbooks for impact.
- **Named locations and network conditions** are weak signals; treat them as auxiliary, never the sole control (Zero Trust: never trust network position).

CA is enforced at token issuance, so token theft remains a gap; mitigate with token protection, sign-in frequency limits, Continuous Access Evaluation (CAE) for near-real-time revocation, and compliant-device requirements that make stolen refresh tokens harder to replay.

## Architecture and flow

```mermaid
flowchart TD
    U[User + Device] -->|Sign-in| EID[Entra ID]
    EID --> CAE{Conditional Access Evaluation}
    CAE -->|Signals| S1[User and group]
    CAE -->|Signals| S2[Device compliance - Intune]
    CAE -->|Signals| S3[Sign-in and user risk - ID Protection]
    CAE -->|Signals| S4[Location and client app]
    CAE -->|Block| B[Access denied]
    CAE -->|Grant + Controls| G[Require phishing-resistant MFA / compliant device]
    G --> T[Token issued with CAE]
    T --> APP[M365 / Azure / SaaS App]
```

## Commands

### Command 1

Connect Microsoft Graph PowerShell with permission to read CA policies.

```text
Connect-MgGraph -Scopes 'Policy.Read.All'
```

### Command 2

List all Conditional Access policies and whether they are enabled or report-only.

```text
Get-MgIdentityConditionalAccessPolicy | Select-Object DisplayName, State
```

### Command 3

Pull recent sign-ins blocked by Conditional Access for impact review.

```text
Get-MgAuditLogSignIn -Top 25 -Filter "conditionalAccessStatus eq 'failure'"
```

### Command 4

Review user MFA registration state before tightening policies.

```text
Get-MgReportAuthenticationMethodUserRegistrationDetail -Top 50
```

## Automation scripts

### Export-CaPoliciesToGit.ps1

```powershell
#Requires -Modules Microsoft.Graph.Identity.SignIns
[CmdletBinding()]
param(
    [Parameter(Mandatory)] [string]$ExportFolder,
    [switch]$FailOnDisabledBaseline
)
$ErrorActionPreference = "Stop"
Connect-MgGraph -Scopes "Policy.Read.All" -NoWelcome

New-Item -ItemType Directory -Path $ExportFolder -Force | Out-Null
$policies = Get-MgIdentityConditionalAccessPolicy -All
if (-not $policies) { throw "No Conditional Access policies returned - check permissions." }

$index = @()
foreach ($p in $policies) {
    $safeName = ($p.DisplayName -replace "[^A-Za-z0-9-]", "-").Trim("-")
    $file = Join-Path $ExportFolder ($safeName + ".json")
    $p | ConvertTo-Json -Depth 12 | Set-Content -Path $file -Encoding UTF8
    $index += [pscustomobject]@{ Name = $p.DisplayName; State = $p.State; Id = $p.Id; File = $file }
}
$index | Export-Csv -Path (Join-Path $ExportFolder "policy-index.csv") -NoTypeInformation
Write-Output ("Exported " + $policies.Count + " policies to " + $ExportFolder)

if ($FailOnDisabledBaseline) {
    $baselineNames = @("CA001-Block-Legacy-Auth", "CA002-Require-MFA-All-Users", "CA003-Admins-PhishingResistant")
    $missing = $baselineNames | Where-Object {
        $name = $_
        -not ($index | Where-Object { $_.Name -eq $name -and $_.State -eq "enabled" })
    }
    if ($missing) {
        Write-Error ("Baseline policies missing or not enabled: " + ($missing -join ", "))
    }
}
```

## Lab

**Objective:** Build a baseline CA policy set in a test tenant using report-only mode, then enforce and verify.

### Steps

1. Create two break-glass cloud-only accounts with FIDO2 keys and exclude them from every policy.
2. Create CA001 blocking legacy authentication for all users (report-only).
3. Create CA002 requiring MFA for all users on all cloud apps (report-only).
4. Create CA003 requiring phishing-resistant MFA for directory role holders.
5. Review the report-only Insights workbook for a week of simulated sign-ins, then switch to enabled.
6. Test with a legacy-auth client (IMAP basic) and a modern client with and without MFA.

### Validation

Sign-in logs show legacy auth attempts with conditionalAccessStatus failure after enforcement.,Admin sign-in without FIDO2/WHfB is blocked; with security key it succeeds.,Break-glass account signs in successfully with no CA policy applied (verified in sign-in log details).,Policy export script produces JSON for every policy and passes baseline check.

## Operational automation

## CA as code

- Manage policies through the **Microsoft Graph conditionalAccess API**; keep JSON definitions in Git and deploy via pipeline with a service principal holding Policy.ReadWrite.ConditionalAccess.
- Community frameworks (Conditional Access as Code, Maester tests) provide drift detection and Pester-based validation of the policy set.
- Alert on any modification of CA policies via Entra audit logs routed to Sentinel with an analytic rule.
- Automate break-glass monitoring: a Sentinel rule on any sign-in by those accounts pages the on-call immediately.

## Troubleshooting

### Scenario 1: Admin locked out after enabling a new policy.

**Likely cause:** Policy scoped to All Users with a control the admin cannot satisfy, and break-glass exclusions missing.

**Resolution:** Use a break-glass account to disable the policy; if none exists, use another Global Admin session or contact Microsoft support. Then implement excluded emergency accounts before re-enabling.

### Scenario 2: Users prompted for MFA far more often than expected.

**Likely cause:** Sign-in frequency control set too aggressively or token lifetimes clashing across policies; sometimes risky sign-ins are triggering risk policies.

**Resolution:** Review the specific sign-in log entry: applied policies and session controls show which policy forced reauthentication; relax sign-in frequency or address the risk source.

### Scenario 3: Policy seems ignored for some applications.

**Likely cause:** Client uses a first-party app ID not covered by the app assignment, or the flow is service-to-service without interactive token issuance.

**Resolution:** Scope policies to All cloud apps for baseline controls; use workload identity CA (requires P2/workload identities license) for service principals.

### Scenario 4: Report-only policy shows huge would-block numbers.

**Likely cause:** Legacy protocols still in active use (old Outlook, scanners, scripts using basic auth).

**Resolution:** Inventory sources from sign-in logs, migrate to modern auth or app passwords replacement (OAuth), then enforce in waves by group.

## Interview questions

### 1. How does Conditional Access fit the Zero Trust model?

Zero Trust replaces network-perimeter trust with explicit verification per access request. CA is the policy decision point at token issuance: it aggregates identity, device, risk, and context signals, applies least-privilege access decisions, and attaches session controls. Combined with Intune compliance (device health), Entra ID Protection (risk), and Defender for Cloud Apps (session control), it operationalizes verify explicitly, least privilege, and assume breach.

### 2. What are break-glass accounts and how do you secure them without CA?

Emergency cloud-only Global Admin accounts excluded from CA so a policy mistake, MFA outage, or federation failure cannot lock out the tenant. Compensating controls: extremely long random passwords or FIDO2 keys stored in physical safes, no standing use, alerting on any sign-in via Sentinel, periodic sign-in tests during change windows, and exclusion review in every CA change.

### 3. CA runs at token issuance - how do you handle stolen token replay?

Layered mitigations: Continuous Access Evaluation lets resource providers honor near-real-time revocation and location-change events; token protection binds refresh tokens to the device; requiring compliant/hybrid-joined devices means a replayed token from an unmanaged host fails device checks on refresh; short sign-in frequency for sensitive apps limits replay windows; and Defender/Sentinel detections for anomalous token use (impossible travel, AiTM patterns) drive automated revocation via revokeSignInSessions.

### 4. Why is blocking legacy authentication usually the first CA policy?

Legacy protocols (IMAP/POP/SMTP basic, older ActiveSync) cannot perform MFA, so they are the default path for password-spray attacks - the overwhelming majority of compromised sign-ins historically used legacy auth. Blocking it removes the bypass around every other MFA policy. Rollout requires inventorying legacy usage from sign-in logs first to avoid breaking service mailboxes and devices, then enforcing per-group.

## Certification alignment

- SC-300 - Plan and implement Conditional Access policies
- SC-100 - Design zero trust identity strategy
- MS-102 - Secure Microsoft 365 access with CA and Identity Protection

## References

- Microsoft Learn - Conditional Access overview and templates
- Microsoft Learn - Manage emergency access accounts
- Microsoft Learn - Continuous Access Evaluation

## Suggested video search

Entra Conditional Access design zero trust policy framework

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
