---
id: 'ms-hci-arc-hybrid'
title: 'Azure Arc Hybrid Management for Windows Estates'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Intune/SCCM & Azure Stack HCI'
branch: 'Azure Stack HCI / Azure Local'
---

# Azure Arc Hybrid Management for Windows Estates

**Level:** Advanced
**Tree:** [Intune/SCCM & Azure Stack HCI](../README.md)
**Branch:** [Azure Stack HCI / Azure Local](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Azure Arc Hybrid Management for Windows Estates

Azure Arc projects non-Azure resources - on-premises servers, VMware/Hyper-V VMs, other clouds, Kubernetes clusters, SQL instances - into Azure Resource Manager as first-class resources. For a Windows-heavy enterprise this unifies governance: one portal, one RBAC model, one policy engine, one update and monitoring stack across everything.

**Arc-enabled servers**: the Connected Machine agent registers each machine as a resource with an identity (managed identity for the machine). That unlocks: Azure Policy guest configuration (audit/enforce OS settings - password policy, TLS versions, CIS baselines), Azure Update Manager (patch orchestration replacing WSUS at scale), Azure Monitor via Azure Monitor Agent and data collection rules, Defender for Cloud (server plans with Defender for Endpoint integration, vulnerability assessment), Change Tracking, and running VM extensions (custom script, dependency agent) on machines that are not Azure VMs. The machine's managed identity also lets on-prem scripts fetch Key Vault secrets without stored credentials - a quietly transformative security win.

**Arc-enabled SQL Server** adds instance inventory, best-practice assessment, automated backups view, and Defender for SQL. **Arc-enabled Kubernetes** brings GitOps (Flux) and policy to any CNCF cluster.

Architecture concerns: agent connectivity (outbound 443 to well-documented endpoints, proxy or Private Link via Arc gateway/Private Link scopes for restricted networks), onboarding at scale (service principal with the Arc onboarding role inside GPO/ConfigMgr/Ansible deployment scripts), resource organization (resource groups per region/environment, tags driving policy assignment), and licensing (some capabilities free, Update Manager/Defender/monitoring billed per server). Arc is the strategic control plane that makes on-prem estates governable identically to cloud - it is the backbone of Microsoft's adaptive cloud strategy.

## Architecture and flow

```mermaid
flowchart LR
    subgraph Anywhere[On-prem / Other Clouds / Edge]
      S1[Windows Servers + CM agent]
      S2[Linux Servers + CM agent]
      SQL[SQL Server instances]
      K8S[Kubernetes clusters]
    end
    S1 --> ARM[Azure Resource Manager via Arc]
    S2 --> ARM
    SQL --> ARM
    K8S --> ARM
    ARM --> POL[Azure Policy + Guest Config]
    ARM --> UPD[Azure Update Manager]
    ARM --> MON[Azure Monitor + DCRs]
    ARM --> DEF[Defender for Cloud]
    ARM --> KV[Key Vault via Managed Identity]
    ARM --> RBAC[Unified RBAC + Tags]
```

## Commands

### Command 1

Display Connected Machine agent status, resource ID, and connectivity on a server.

```text
azcmagent show
```

### Command 2

Onboard a machine to Arc non-interactively with a service principal.

```text
azcmagent connect --service-principal-id APPID --service-principal-secret SECRET --tenant-id TENANT --subscription-id SUB --resource-group rg-arc-prod --location westeurope
```

### Command 3

List Arc-enabled servers in a resource group.

```text
az connectedmachine list -g rg-arc-prod -o table
```

### Command 4

Show extensions (AMA, custom script) installed on an Arc machine.

```text
az connectedmachine extension list --machine-name SRV01 -g rg-arc-prod -o table
```

### Command 5

Validate network connectivity to all required Arc endpoints.

```text
azcmagent check
```

## Automation scripts

### Deploy-ArcOnboarding.ps1

```powershell
[CmdletBinding(SupportsShouldProcess)]
param(
    [Parameter(Mandatory)] [string]$ServicePrincipalId,
    [Parameter(Mandatory)] [string]$TenantId,
    [Parameter(Mandatory)] [string]$SubscriptionId,
    [Parameter(Mandatory)] [string]$ResourceGroup,
    [Parameter(Mandatory)] [string]$Location,
    [string]$ProxyUrl = "",
    [hashtable]$Tags = @{ environment = "prod"; owner = "infra-team" }
)
$ErrorActionPreference = "Stop"
$logFile = "C:\ProgramData\ArcOnboard\onboard.log"
New-Item -ItemType Directory -Path (Split-Path $logFile) -Force | Out-Null
function Log([string]$m) { ((Get-Date).ToString("s") + "  " + $m) | Tee-Object -FilePath $logFile -Append }

# Secret is read from an environment variable set by the deployment system, never hardcoded
$secret = $env:ARC_SP_SECRET
if (-not $secret) { throw "ARC_SP_SECRET environment variable not provided." }

$agent = "C:\Program Files\AzureConnectedMachineAgent\azcmagent.exe"
if (-not (Test-Path $agent)) {
    Log "Downloading Connected Machine agent"
    $msi = "C:\ProgramData\ArcOnboard\AzureConnectedMachineAgent.msi"
    Invoke-WebRequest -Uri "https://aka.ms/AzureConnectedMachineAgent" -OutFile $msi -UseBasicParsing
    $p = Start-Process msiexec.exe -ArgumentList "/i", $msi, "/qn", "/norestart" -Wait -PassThru
    if ($p.ExitCode -ne 0) { throw ("Agent MSI failed with exit code " + $p.ExitCode) }
    Log "Agent installed"
}

$existing = & $agent show 2>$null
if ($existing -match "Agent Status\s*:\s*Connected") {
    Log "Machine already connected - skipping"
    return
}

$tagArg = ($Tags.GetEnumerator() | ForEach-Object { $_.Key + "=" + $_.Value }) -join ","
$args = @("connect",
    "--service-principal-id", $ServicePrincipalId,
    "--service-principal-secret", $secret,
    "--tenant-id", $TenantId,
    "--subscription-id", $SubscriptionId,
    "--resource-group", $ResourceGroup,
    "--location", $Location,
    "--tags", $tagArg)
if ($ProxyUrl) { $args += @("--proxy-url", $ProxyUrl) }

if ($PSCmdlet.ShouldProcess($env:COMPUTERNAME, "Connect to Azure Arc")) {
    & $agent @args 2>&1 | Tee-Object -FilePath $logFile -Append
    if ($LASTEXITCODE -ne 0) { throw ("azcmagent connect failed with exit code " + $LASTEXITCODE) }
    Log "Onboarding successful"
}
```

## Lab

**Objective:** Onboard two lab servers to Azure Arc, enforce a guest configuration policy, and patch via Azure Update Manager.

### Steps

1. Create a resource group rg-arc-lab and a service principal with the Azure Connected Machine Onboarding role.
2. Run the onboarding script on two lab VMs (outside Azure or with the agent-eval override).
3. Assign a built-in guest configuration policy (audit machines without secure TLS) to the resource group.
4. Deploy Azure Monitor Agent via extension with a data collection rule for event logs.
5. Run an on-demand patch assessment and deployment from Azure Update Manager.
6. Use the machine managed identity to read a Key Vault secret from a local script.

### Validation

Both machines show Connected in the portal with correct tags.,Policy compliance view reports the machines' TLS state within an evaluation cycle.,Heartbeat and events arrive in the Log Analytics workspace.,Update Manager shows a successful patch run; Key Vault access works without stored credentials.

## Operational automation

## Arc at enterprise scale

- Onboarding: embed the script in GPO startup, ConfigMgr baseline, or Ansible role with the SP secret sourced from a vault at runtime; target thousands of machines idempotently.
- Governance as code: policy initiatives (CIS/Update/Monitoring DCR assignment) deployed by Bicep to management groups so every new Arc server inherits controls automatically.
- Auto-extension management: policy deploys AMA + dependency agents on connect; drift remediation tasks re-install removed extensions.
- Reporting: Azure Resource Graph queries across Arc + native VMs give a single estate inventory (OS versions, patch state, Defender coverage) for dashboards.

## Troubleshooting

### Scenario 1: azcmagent connect fails with connectivity errors.

**Likely cause:** Required endpoints blocked (login.microsoftonline.com, management.azure.com, guestconfiguration, his endpoints) or TLS-inspecting proxy breaking pinned connections.

**Resolution:** Run azcmagent check, allowlist the documented endpoint set or configure the Arc gateway; exclude Arc endpoints from TLS inspection.

### Scenario 2: Machine shows Disconnected though it is running.

**Likely cause:** Agent service stopped, proxy changed, or certificate/token refresh failing after long offline period.

**Resolution:** Restart himds service, azcmagent check for connectivity; if identity is expired beyond threshold, disconnect and reconnect the agent.

### Scenario 3: Guest configuration policies never evaluate.

**Likely cause:** Guest configuration extension missing or machine lacks a system-assigned identity association.

**Resolution:** Verify the extension installed (policy usually auto-deploys), check the arc agent extension logs under ProgramData, reassign the policy with remediation.

### Scenario 4: Azure VM accidentally onboarded to Arc.

**Likely cause:** Onboarding script ran inside an Azure VM without exclusion (unsupported double management).

**Resolution:** azcmagent disconnect on that VM and add IMDS-detection guard to the script (query 169.254.169.254 metadata and skip when in Azure).

## Interview questions

### 1. What concrete value does Arc bring over just running WSUS, SCOM, and GPO on-prem?

One control plane and identity model: RBAC-scoped operations on any server from the portal/CLI, tags and Resource Graph for live estate inventory, policy-driven configuration with compliance evidence for auditors, Update Manager replacing WSUS infrastructure, Defender for Cloud extending EDR/vulnerability management uniformly, and machine managed identities eliminating embedded credentials in on-prem scripts. Strategically it decouples governance modernization from workload migration - you get cloud operations discipline without moving a single VM.

### 2. How do you design Arc connectivity for a restricted/air-gapped-ish network?

Options in order of restriction: direct outbound 443 to the documented endpoint list (simplest); corporate proxy with the agent's proxy configuration and TLS-inspection exclusions (Arc uses certificate-sensitive channels); the Arc gateway to collapse required endpoints dramatically; or Azure Private Link with an Arc Private Link Scope so agent traffic rides ExpressRoute/VPN privately - required by many regulated customers. Truly disconnected environments cannot use Arc-enabled servers; that is Azure Local disconnected operations territory.

### 3. How does the Arc machine managed identity improve on-prem security posture?

Every Arc machine gets an Entra identity whose tokens are only obtainable from that machine's local IMDS-style endpoint by authorized local principals. Scripts exchange that for Key Vault secrets, storage access, or Graph calls - removing hardcoded service account passwords and stored credentials from on-prem automation, giving per-machine auditability in Entra sign-in logs, and enabling credential rotation to become irrelevant. It brings the cloud workload-identity model to legacy datacenters.

## Certification alignment

- AZ-800 - Manage Windows Servers in hybrid environments with Azure Arc
- AZ-801 - Implement Azure-based monitoring, update, and recovery for hybrid
- AZ-305 - Design governance for hybrid estates

## References

- Microsoft Learn - Azure Arc-enabled servers documentation
- Microsoft Learn - Azure Policy guest configuration
- Microsoft Learn - Azure Update Manager overview

## Suggested video search

Azure Arc enabled servers onboarding governance at scale

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
