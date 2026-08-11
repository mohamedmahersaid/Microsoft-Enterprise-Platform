# Microsoft Ecosystem catalog

Windows Server, Active Directory, Entra ID hybrid identity, Exchange Online/M365, SQL Server, Intune/SCCM and Azure Stack HCI for enterprise architects.

## Windows Server & Hybrid Identity

Core directory services on-premises and their extension into Entra ID for hybrid identity.

### Active Directory Domain Services

- **Intermediate:** [AD DS Forest and Domain Design](docs/ms-tree-identity/ms-branch-active-directory/ms-ad-forest-design.md)
- **Advanced:** [Group Policy (GPO), Kerberos and LAPS Hardening for Windows Active Directory](docs/ms-tree-identity/ms-branch-active-directory/ms-ad-gpo-security.md)
- **Intermediate:** [Active Directory Integrated DNS Zones and DHCP Service Design](docs/ms-tree-identity/ms-branch-active-directory/ms-ad-dns-dhcp.md)

### Entra ID & Hybrid Identity

- **Intermediate:** [Entra Connect Sync and Cloud Sync](docs/ms-tree-identity/ms-branch-entra-hybrid/ms-entra-connect-sync.md)
- **Advanced:** [Conditional Access and Zero Trust Sign-in](docs/ms-tree-identity/ms-branch-entra-hybrid/ms-entra-conditional-access.md)
- **Advanced:** [Entra Privileged Identity Management and Just-in-Time Role Activation](docs/ms-tree-identity/ms-branch-entra-hybrid/ms-pim-jit.md)
- **Advanced:** [Global Secure Access and Identity-Centric Network Access with Entra](docs/ms-tree-identity/ms-branch-entra-hybrid/ms-global-secure-access.md)

## Exchange/M365 & SQL Server

Messaging platform architecture in Exchange Online and mission-critical data platform on SQL Server.

### Exchange Online & Hybrid

- **Advanced:** [Exchange Hybrid and Mail Flow Architecture](docs/ms-tree-m365-sql/ms-branch-exchange/ms-exo-hybrid-mailflow.md)
- **Enterprise:** [M365 Tenant Governance and Compliance](docs/ms-tree-m365-sql/ms-branch-exchange/ms-m365-tenant-governance.md)

### SQL Server Platform

- **Expert:** [SQL Server Always On Availability Groups](docs/ms-tree-m365-sql/ms-branch-sqlserver/ms-sql-alwayson-ag.md)
- **Advanced:** [SQL Server Performance Tuning Methodology](docs/ms-tree-m365-sql/ms-branch-sqlserver/ms-sql-performance-tuning.md)
- **Advanced:** [SQL Server Security Transparent Data Encryption and Always Encrypted](docs/ms-tree-m365-sql/ms-branch-sqlserver/ms-sql-security-tde.md)
- **Advanced:** [Migration to Azure SQL Database and SQL Managed Instance Assessment](docs/ms-tree-m365-sql/ms-branch-sqlserver/ms-azure-sql-migration.md)

## Intune/SCCM & Azure Stack HCI

Modern endpoint management with Intune and ConfigMgr co-management, and hyperconverged infrastructure with Azure Stack HCI / Azure Local.

### Intune Modern Management

- **Intermediate:** [Windows Autopilot and Intune Zero-Touch Device Provisioning](docs/ms-tree-endpoint-hci/ms-branch-intune/ms-intune-autopilot.md)
- **Advanced:** [ConfigMgr and Intune Co-management for Windows Workload Transition](docs/ms-tree-endpoint-hci/ms-branch-intune/ms-sccm-comanagement.md)

### Azure Stack HCI / Azure Local

- **Enterprise:** [Azure Stack HCI and Hyper-V Failover Cluster Architecture](docs/ms-tree-endpoint-hci/ms-branch-hci/ms-hci-architecture.md)
- **Advanced:** [Azure Arc Hybrid Management for Windows Estates](docs/ms-tree-endpoint-hci/ms-branch-hci/ms-hci-arc-hybrid.md)

## Microsoft Estate Automation: PowerShell, Graph and Configuration

The automation tier the forest had no coverage of at all: remoting and estate inventory, the Graph API that replaced the per-service modules, desired-state configuration for Windows drift, and patch orchestration across WSUS, Update Manager and Autopatch.

### PowerShell and Microsoft Graph

- **Advanced:** [PowerShell Remoting, Sessions and Windows Server Estate Inventory Reporting](docs/ms-tree-automation/ms-branch-powershell-graph/ms-powershell-remoting-estate.md)
- **Advanced:** [Microsoft Graph API and Graph PowerShell SDK for Entra ID and Microsoft 365 Automation](docs/ms-tree-automation/ms-branch-powershell-graph/ms-graph-api-sdk.md)

### Desired State and Patch Orchestration

- **Advanced:** [PowerShell DSC and Azure Machine Configuration for Windows Server Drift](docs/ms-tree-automation/ms-branch-desiredstate/ms-dsc-machine-config.md)
- **Advanced:** [WSUS, Azure Update Manager and Windows Autopatch Patch Orchestration](docs/ms-tree-automation/ms-branch-desiredstate/ms-patch-orchestration.md)

## Microsoft Estate Modernisation and End-of-Support

The migration paths every Microsoft estate eventually walks and the forest had no coverage of: directory modernisation to Entra, ConfigMgr to Intune, file servers to SharePoint and OneDrive, and decommissioning the last on-premises Exchange server.

### Identity and Device Modernisation

- **Enterprise:** [Active Directory Domain Services to Entra ID Cloud-Only Identity Modernisation](docs/ms-tree-modernisation/ms-branch-identity-modernisation/ms-ad-to-entra-modernisation.md)
- **Advanced:** [Configuration Manager to Intune Modern Management Migration](docs/ms-tree-modernisation/ms-branch-identity-modernisation/ms-sccm-to-intune-migration.md)

### Workload Modernisation and Decommissioning

- **Advanced:** [Windows File Server to SharePoint Online and OneDrive Migration](docs/ms-tree-modernisation/ms-branch-workload-modernisation/ms-fileserver-sharepoint-migration.md)
- **Advanced:** [On-Premises Exchange Server Decommissioning and Extended Security Updates](docs/ms-tree-modernisation/ms-branch-workload-modernisation/ms-exchange-decommission-esu.md)
- **Advanced:** [Microsoft Estate As-Built Documentation Configuration Baseline and Handover Records](docs/ms-tree-modernisation/ms-branch-workload-modernisation/ms-estate-documentation.md)

## Microsoft Defender, Sentinel and Purview Governance

The Microsoft security and information-governance stack as an estate concern rather than a generic security topic: XDR correlation and identity attack detection, Sentinel as a SIEM with a cost model, and Purview labelling, DLP, retention and eDiscovery.

### Defender XDR and Sentinel Operations

- **Advanced:** [Microsoft Defender XDR and Defender for Identity Active Directory Attack Detection](docs/ms-tree-security-governance/ms-branch-defender-sentinel/ms-defender-xdr-identity.md)
- **Advanced:** [Microsoft Sentinel Analytics Rules and KQL Threat Hunting](docs/ms-tree-security-governance/ms-branch-defender-sentinel/ms-sentinel-kql-hunting.md)

### Microsoft Purview Information Protection and Compliance

- **Enterprise:** [Microsoft Purview Insider Risk Communication Compliance and Compliance Manager](docs/ms-tree-security-governance/ms-branch-purview/ms-purview-insider-risk.md)

## Microsoft 365 Workplace and Commercial Models

Two estate concerns the forest had no coverage of: governing Teams and moving a tenant during a merger, and the licensing and agreement models that constrain Microsoft architecture more often than any technical limit does.

### Teams Governance and Tenant Moves

- **Advanced:** [Microsoft Teams Governance, Lifecycle and Guest Access Policy](docs/ms-tree-workplace-commercial/ms-branch-m365-workplace/ms-teams-governance.md)
- **Enterprise:** [Microsoft 365 Tenant-to-Tenant Migration for Mergers and Divestitures](docs/ms-tree-workplace-commercial/ms-branch-m365-workplace/ms-tenant-to-tenant-migration.md)
- **Advanced:** [Microsoft Teams Phone Voice Routing and Meeting Room Devices](docs/ms-tree-workplace-commercial/ms-branch-m365-workplace/ms-teams-phone.md)

### Agreements, Licence Models and Support

- **Advanced:** [Microsoft Enterprise Agreement CSP and MCA Licensing Agreements and True-Up](docs/ms-tree-workplace-commercial/ms-branch-commercial-licensing/ms-licensing-ea-csp-mca.md)
- **Advanced:** [Windows Server and SQL Server CAL Models Software Assurance and Hybrid Benefit](docs/ms-tree-workplace-commercial/ms-branch-commercial-licensing/ms-licensing-cal-sa.md)
- **Beginner:** [Microsoft 365 E3 E5 Licensing Orientation and Add-On Selection](docs/ms-tree-workplace-commercial/ms-branch-commercial-licensing/ms-licensing-orientation.md)

## Windows Server Platform Foundations

What a Windows Server role actually is, how the platform is composed from roles and features, and how a web workload is hosted on it. The forest taught the modern management planes without ever covering the platform they manage.

### Roles, Features and Web Workload Hosting

- **Beginner:** [Windows Server Roles Features and Server Manager Deployment Fundamentals](docs/ms-tree-winserver-foundations/ms-branch-winserver-platform/ms-winserver-roles-features.md)
- **Intermediate:** [IIS Web Server Application Pools and Windows Web Workload Hosting](docs/ms-tree-winserver-foundations/ms-branch-winserver-platform/ms-iis-web-hosting.md)
- **Advanced:** [Windows Server In-Place Upgrade and Migration Path Planning](docs/ms-tree-winserver-foundations/ms-branch-winserver-platform/ms-winserver-upgrade.md)
- **Advanced:** [Remote Desktop Services Session Hosts and Azure Virtual Desktop](docs/ms-tree-winserver-foundations/ms-branch-winserver-platform/ms-rds-avd.md)

## Power Platform, Dataverse and Low-Code Governance

The low-code platform is enabled by default in every Microsoft 365 tenant, so the question is never whether to adopt it but whether what is already being built there is governed, supportable and inside the data boundary.

### Application Platform and Conversational Agents

- **Advanced:** [Power Apps Dataverse and Low-Code Application Platform Governance](docs/ms-tree-power-platform/ms-branch-powerplatform/ms-powerapps-dataverse.md)
- **Advanced:** [Copilot Studio Low-Code Agents and Conversational Automation](docs/ms-tree-power-platform/ms-branch-powerplatform/ms-copilot-studio.md)

## AI-Assisted Security Operations and Directory Recovery

Two capabilities exercised under pressure: AI assistance in a security operations workflow, judged on whether it actually reduces analyst time, and the forest recovery procedure for when Active Directory itself can no longer be trusted.

### AI in the SOC and Forest Recovery

- **Advanced:** [Microsoft Security Copilot and AI-Assisted Security Operations](docs/ms-tree-ai-secops-recovery/ms-branch-secops-recovery/ms-security-copilot.md)
- **Enterprise:** [Active Directory Forest Recovery and Domain Controller Rebuild](docs/ms-tree-ai-secops-recovery/ms-branch-secops-recovery/ms-ad-forest-recovery.md)

## SQL Recovery Models, Azure Backup and Site Recovery

Three protection capabilities in the Microsoft estate, treated as platform mechanics rather than as backup strategy: what a SQL recovery model actually forfeits, what a Recovery Services vault does and does not cover, and why a replication relationship is not a recovery plan.

### Recovery Models, Vaults and Replication

- **Advanced:** [SQL Server Backup Restore Recovery Models and Point-in-Time Restore](docs/ms-tree-data-protection/ms-branch-data-protection/ms-sql-recovery-models.md)
- **Advanced:** [Azure Backup for Microsoft Workloads Recovery Services Vault and Retention](docs/ms-tree-data-protection/ms-branch-data-protection/ms-azure-backup-workloads.md)
- **Advanced:** [Azure Site Recovery Replication Failover Plans and Recovery Testing](docs/ms-tree-data-protection/ms-branch-data-protection/ms-site-recovery.md)

## Unified Analytics, OneLake and Semantic Models

The Microsoft analytics estate as an architecture problem rather than a product tour: what OneLake actually changes about data movement, and why the semantic model - not the warehouse - is where analytics performance and cost are decided.

### Fabric and the Semantic Layer

- **Advanced:** [Microsoft Fabric Unified Analytics OneLake and Data Governance](docs/ms-tree-data-analytics/ms-branch-fabric-analytics/ms-fabric-onelake.md)
- **Advanced:** [Power BI Semantic Models Direct Lake Mode and Capacity Planning](docs/ms-tree-data-analytics/ms-branch-fabric-analytics/ms-powerbi-direct-lake.md)
