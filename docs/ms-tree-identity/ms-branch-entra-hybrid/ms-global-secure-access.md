---
id: 'ms-global-secure-access'
title: 'Global Secure Access and Identity-Centric Network Access with Entra'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Windows Server & Hybrid Identity'
branch: 'Entra ID & Hybrid Identity'
---

# Global Secure Access and Identity-Centric Network Access with Entra

**Level:** Advanced
**Tree:** [Windows Server & Hybrid Identity](../README.md)
**Branch:** [Entra ID & Hybrid Identity](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Global Secure Access and Identity-Centric Access

Global Secure Access is Microsoft's security service edge: instead of routing users through a VPN concentrator or an on-premises proxy, traffic goes through Microsoft's edge where **identity, device state and conditional access apply to network traffic rather than only to application sign-in**.

That is the actual shift. Conditional access has always evaluated who and what at authentication; this extends the same evaluation to the connection.

## Three profiles, and they solve different problems

**Microsoft traffic** — Microsoft 365 and Entra traffic through the edge, which brings conditional access signals to those services and enables **compliant network** checks.

**Private access** — replaces VPN for internal applications. A connector inside the network makes an **outbound** connection, and users reach specific applications rather than being placed on the network. That distinction is the entire security argument.

**Internet access** — a secure web gateway: web filtering and inspection for general internet traffic, replacing an on-premises proxy.

They are independently deployable, and most organisations start with private access because the VPN replacement case is the clearest.

## Why replacing VPN is more than a modernisation

A traditional VPN places a device **on the network**. Once connected, reachability is a network question — segmentation, firewall rules — and a compromised device has broad lateral movement.

Private access publishes **individual applications**. A user reaching one application gains no reachability to anything else, and there is no network to move laterally on. Access is per application, evaluated per session, with conditional access applied.

The consequence people underestimate: **you must enumerate the applications**. That work — which applications exist, who needs them, which ports and protocols — is the actual project. Organisations that assume it is a client swap discover the inventory problem afterwards.

## Compliant network is the capability that is genuinely new

With traffic flowing through the edge, conditional access can require that a session **originated from your tenant's network** — not an IP range, which can be spoofed or reached from a compromised device, but a cryptographically attested path.

That closes the token-replay gap: a stolen token used from elsewhere fails the compliant network check even though the token itself is valid.

## What to plan for

**Connector placement and redundancy.** Connectors are the path to internal applications; a single connector is a single point of failure, and they should sit close to the applications they publish.

**Traffic forwarding conflicts.** Another VPN, another SSE product, or a local proxy will contend for the same traffic, and the symptom is inconsistent rather than total failure.

**Licensing** — Entra ID P1 or P2 depending on profile, with internet access generally requiring the higher tier.

**Break-glass network access**, because a misconfiguration that blocks the path to Entra is the same class of problem as a conditional access lockout, arriving through the network.

## Architecture and flow

```mermaid
flowchart TD
    G["Global Secure Access is Microsoft's security service edge"] --> G1["Not a VPN concentrator, not an on-prem proxy"]
    G1 --> G2["Traffic goes through Microsoft's edge"]
    G2 --> G3["Identity, device state and CA apply to NETWORK TRAFFIC"]
    G3 --> G4["Rather than only to application sign-in"]
    G4 --> G5["CA always evaluated who and what at authentication"]
    G5 --> G6["This extends the same evaluation to the CONNECTION"]
    P["Three independently deployable profiles"] --> P1["MICROSOFT TRAFFIC - M365 and Entra through the edge"]
    P1 --> P1a["Brings CA signals to those services"]
    P1 --> P1b["Enables COMPLIANT NETWORK checks"]
    P --> P2["PRIVATE ACCESS - replaces VPN for internal apps"]
    P2 --> P2a["A connector inside the network dials OUTBOUND"]
    P2 --> P2b["Users reach SPECIFIC APPLICATIONS"]
    P2b --> P2c["Not placed on the network - the entire security argument"]
    P --> P3["INTERNET ACCESS - secure web gateway"]
    P3 --> P3a["Filtering and inspection, replacing an on-prem proxy"]
    P --> P4["Most start with private access - clearest case"]
    V{"Why VPN replacement is more than modernisation"} --> V1["A VPN places a device ON THE NETWORK"]
    V1 --> V2["Reachability becomes a network question"]
    V2 --> V3["A compromised device has broad lateral movement"]
    V --> V4["Private access publishes INDIVIDUAL APPLICATIONS"]
    V4 --> V5["Reaching one grants no reachability to anything else"]
    V5 --> V6["There is no network to move laterally on"]
    V --> V7["UNDERESTIMATED: you must ENUMERATE the applications"]
    V7 --> V8["Which exist · who needs them · ports and protocols"]
    V8 --> V9["That inventory IS the project"]
    V9 --> V10["Teams assuming a client swap find this out afterwards"]
    C["COMPLIANT NETWORK is genuinely new"] --> C1["CA can require a session came from your tenant network"]
    C1 --> C2["Not an IP range - spoofable, reachable from a compromised device"]
    C2 --> C3["A cryptographically attested path"]
    C3 --> C4["Closes the TOKEN REPLAY gap"]
    C4 --> C5["A stolen token used elsewhere fails, though the token is valid"]
    W["Plan for"] --> W1["Connector placement and REDUNDANCY"]
    W1 --> W1a["A single connector is a single point of failure"]
    W1a --> W1b["Place them close to the applications they publish"]
    W --> W2["Traffic forwarding CONFLICTS"]
    W2 --> W2a["Another VPN, SSE product or local proxy contends"]
    W2a --> W2b["Symptom is INCONSISTENT, not total, failure"]
    W --> W3["Licensing - P1 or P2, internet access needs the higher tier"]
    W --> W4["BREAK-GLASS network access"]
    W4 --> W5["Blocking the path to Entra is a lockout arriving through the network"]
```

## Commands

### Command 1

List which traffic forwarding profiles are enabled, since the three solve different problems independently

```text
Get-MgBetaNetworkAccessForwardingProfile | Select-Object Name, State, TrafficForwardingType
```

### Command 2

Enumerate connector groups, which are the path to internal applications and therefore a availability concern

```text
Get-MgBetaNetworkAccessConnectorGroup | Select-Object Name, ConnectorGroupType, Region
```

### Command 3

Check individual connector health, since a single connector per application is a single point of failure

```text
Get-MgBetaNetworkAccessConnector | Select-Object DisplayName, Status, ExternalIp, LastModifiedDateTime
```

### Command 4

List published applications and their segments, which is the enumeration that constitutes the real project

```text
Get-MgBetaNetworkAccessApplication | Select-Object DisplayName, @{n='Segments';e={$_.OnPremisesPublishing.Segments.Count}}
```

### Command 5

Find policies using the compliant network condition, which is the capability that closes the token replay gap

```text
Get-MgIdentityConditionalAccessPolicy | Where-Object { $_.Conditions.Locations.IncludeLocations -contains "AllCompliantNetworks" } | Select-Object DisplayName, State
```

### Command 6

Compare IP-based named locations against compliant network, since an IP range can be reached from a compromised device

```text
Get-MgIdentityConditionalAccessNamedLocation | Select-Object DisplayName, @{n='Type';e={$_.AdditionalProperties['@odata.type']}}
```

### Command 7

Detect competing traffic forwarding on a client, which produces inconsistent rather than total failure

```text
Get-NetRoute -DestinationPrefix 0.0.0.0/0 | Select-Object InterfaceAlias, NextHop, RouteMetric; Get-VpnConnection | Select-Object Name, ConnectionStatus
```

## Automation scripts

### assess-private-access-readiness.py

```python
#!/usr/bin/env python3
"""Assesses readiness to replace a VPN with identity-centric private access, and forces the
work that teams treating this as a client swap discover afterwards.

The security argument is precise. A traditional VPN places a device ON THE NETWORK - once
connected, reachability becomes a network question and a compromised device has broad
lateral movement. Private access publishes INDIVIDUAL APPLICATIONS: a user reaching one
gains no reachability to anything else, because there is no network to move laterally on.

The consequence is that you must enumerate the applications - which exist, who needs them,
which ports and protocols. That inventory is the actual project, and it is the part that is
consistently underestimated.

Input CSV:
    application,protocol,ports,users,connector_group,connectors,discovered_by
    finance-erp,tcp,443;8443,220,dc-north,2,inventory
    legacy-share,tcp,445,40,dc-north,1,flow-logs

Usage:
    python3 assess-private-access-readiness.py apps.csv --vpn-users 1400
"""
import argparse
import csv
import sys
from collections import defaultdict

RISKY_PORTS = {"445": "SMB", "3389": "RDP", "5985": "WinRM", "5986": "WinRM over TLS",
               "1433": "SQL Server", "22": "SSH"}


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("csvfile")
    ap.add_argument("--vpn-users", type=int, required=True,
                    help="how many people currently use the VPN")
    args = ap.parse_args()

    try:
        with open(args.csvfile, newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no applications listed", file=sys.stderr)
        return 1

    by_group = defaultdict(list)
    covered_users = 0
    single_connector, risky, undiscovered = [], [], []

    for r in rows:
        app = (r.get("application") or "?").strip()
        grp = (r.get("connector_group") or "").strip() or "(none)"
        by_group[grp].append(app)
        try:
            covered_users = max(covered_users, int(r.get("users") or 0))
            conns = int(r.get("connectors") or 0)
        except ValueError:
            conns = 0
        if conns < 2:
            single_connector.append((app, grp, conns))
        for p in (r.get("ports") or "").split(";"):
            p = p.strip()
            if p in RISKY_PORTS:
                risky.append((app, p, RISKY_PORTS[p]))
        if (r.get("discovered_by") or "").strip().lower() in ("", "assumed", "unknown"):
            undiscovered.append(app)

    total_users = sum(int(r.get("users") or 0) for r in rows)

    print("APPLICATION INVENTORY")
    print("  applications enumerated : %d" % len(rows))
    print("  connector groups        : %d" % len([g for g in by_group if g != "(none)"]))
    print("  user-application pairs  : %d" % total_users)
    print("  current VPN users       : %d" % args.vpn_users)

    exit_code = 0

    if len(rows) < 10 and args.vpn_users > 100:
        print("\n  ONLY %d APPLICATION(S) ENUMERATED for %d VPN users." % (len(rows), args.vpn_users))
        print("  A VPN grants network reachability, so people have been reaching things nobody")
        print("  ever catalogued. This inventory is the actual project - teams that treat the")
        print("  migration as a client swap discover the missing applications after cutover,")
        print("  one angry user at a time.")
        exit_code = 1

    if undiscovered:
        print("\nASSUMED RATHER THAN DISCOVERED (%d)" % len(undiscovered))
        for a in undiscovered[:12]:
            print("  %s" % a)
        print("  Derive the list from flow data rather than from asking. People know the")
        print("  applications they think about, not the ones their tools reach.")
        exit_code = 1

    if single_connector:
        print("\nSINGLE OR NO CONNECTOR (%d)" % len(single_connector))
        for app, grp, n in single_connector[:12]:
            print("  %-24s group=%-12s connectors=%d" % (app[:24], grp, n))
        print("  Connectors are the only path to these applications. One connector is a single")
        print("  point of failure, and they should sit close to the applications they publish.")
        exit_code = 1

    if risky:
        print("\nPUBLISHING SENSITIVE PROTOCOLS (%d)" % len(risky))
        for app, port, name in risky[:12]:
            print("  %-24s port %-6s %s" % (app[:24], port, name))
        print("  These are worth publishing deliberately rather than by default. The benefit")
        print("  of per-application access is that reaching one grants no reachability to")
        print("  anything else - publishing broad administrative protocols erodes that.")

    print("\nALSO CONFIRM BEFORE CUTOVER")
    print("  - Traffic forwarding conflicts. Another VPN, another SSE product or a local")
    print("    proxy will contend for the same traffic, and the symptom is INCONSISTENT")
    print("    rather than total failure - which is far harder to diagnose.")
    print("  - Licensing: Entra ID P1 or P2 depending on profile, with internet access")
    print("    generally requiring the higher tier.")
    print("  - Break-glass network access. A misconfiguration blocking the path to Entra is")
    print("    the same class of problem as a conditional access lockout, arriving through")
    print("    the network instead.")
    print("\n  And once traffic flows through the edge, use the COMPLIANT NETWORK condition")
    print("  rather than IP-based named locations. An IP range can be spoofed or reached from")
    print("  a compromised device; compliant network is a cryptographically attested path, and")
    print("  it closes the token replay gap - a stolen token used from elsewhere fails even")
    print("  though the token itself is entirely valid.")
    return exit_code


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Publish an internal application through private access and demonstrate that it grants application reachability rather than network reachability.

### Steps

1. Confirm the tenant licensing supports the profiles you intend to deploy.
2. Deploy a connector inside the network and confirm it establishes an outbound connection.
3. Publish one internal application with its specific ports.
4. Connect a client and confirm the application is reachable.
5. Attempt to reach a different internal host not published, and record the result.
6. Compare that against what the same client could reach over the traditional VPN.
7. Enable the Microsoft traffic profile and confirm traffic flows through the edge.
8. Create a conditional access policy requiring compliant network and test from inside and outside.
9. Attempt to use a valid token from a network outside the compliant path.
10. Introduce a competing VPN client and record how the failure presents.

### Validation

The published application is reachable and unpublished hosts are not, demonstrating per-application access.,The VPN comparison shows materially broader reachability.,A valid token fails the compliant network condition when used from outside the attested path.,The competing traffic forwarder produces inconsistent rather than total failure.

## Operational automation

## Automating secure access assurance

**Monitor connector health and count per published application.** Connectors are the only path to internal applications, so a single one is a single point of failure that presents as an application outage.

**Derive the application inventory from flow data rather than from surveys.** People know the applications they think about, not the ones their tooling reaches, and the inventory is the actual migration project.

**Prefer the compliant network condition over IP-based named locations in policy.** An IP range can be reached from a compromised device; the attested path closes the token replay gap.

**Detect competing traffic forwarders on clients.** Another VPN or SSE agent contends for the same traffic and produces inconsistent failures, which are much harder to diagnose than total ones.

## Troubleshooting

### Scenario 1: A VPN replacement project stalled after cutover with users unable to reach systems

**Likely cause:** The application inventory was incomplete, because a VPN grants network reachability and people reach things nobody catalogued

**Resolution:** Derive the inventory from flow data before cutover; this enumeration is the real project rather than the client deployment

### Scenario 2: Access to an internal application failed intermittently

**Likely cause:** Only one connector publishes it, or connectors are placed far from the application

**Resolution:** Deploy at least two connectors per group and site them close to the applications they publish

### Scenario 3: Connectivity behaves inconsistently on some clients

**Likely cause:** Another VPN client, SSE product or local proxy is contending for the same traffic

**Resolution:** Detect competing traffic forwarders; the inconsistency rather than total failure is the diagnostic signature

### Scenario 4: A stolen token was used successfully from an external network

**Likely cause:** Conditional access used IP-based named locations, which can be reached from a compromised device

**Resolution:** Use the compliant network condition, which is a cryptographically attested path rather than an address range

### Scenario 5: A profile could not be enabled

**Likely cause:** The tenant lacks the licence tier that profile requires, with internet access generally needing the higher tier

**Resolution:** Confirm licensing per profile before design, since the three profiles have different requirements

### Scenario 6: A configuration change blocked administrative access entirely

**Likely cause:** The network path to Entra was blocked, which is a lockout arriving through the network rather than through policy

**Resolution:** Plan break-glass network access explicitly; it is the same class of failure as a conditional access lockout

## Interview questions

### 1. What does Global Secure Access change?

It applies identity, device state and conditional access to network traffic rather than only to application sign-in. Conditional access has always evaluated who and what at the point of authentication; routing traffic through Microsoft edge extends that same evaluation to the connection itself. There are three independently deployable profiles solving different problems: Microsoft traffic, which brings conditional access signals to Microsoft 365 and enables compliant network checks; private access, which replaces VPN for internal applications; and internet access, which is a secure web gateway replacing an on-premises proxy. Most organisations start with private access because the VPN replacement case is the clearest and has the strongest security argument behind it.

### 2. Why is private access more than a VPN modernisation?

Because of what it grants. A traditional VPN places a device on the network — once connected, reachability becomes a network question governed by segmentation and firewall rules, and a compromised device has broad lateral movement available to it. Private access publishes individual applications: a user reaching one application gains no reachability to anything else, because there is no network to move laterally on. Access is per application, evaluated per session, with conditional access applied. The consequence people underestimate is that you have to enumerate the applications — which exist, who needs them, which ports and protocols — and that inventory is the actual project. A VPN grants reachability to things nobody ever catalogued, so teams that treat this as a client swap discover the missing applications after cutover, one user at a time.

### 3. What is compliant network and why does it matter?

It lets conditional access require that a session originated from your tenant network, as a cryptographically attested path rather than as an IP range. That distinction is the point. IP-based named locations have always been weak, because an address range can be spoofed and, more practically, can be reached from a compromised device sitting inside it — so the condition confirms location without confirming much about trust. Compliant network closes the token replay gap specifically: an attacker with a stolen token that is entirely valid still fails the check when using it from anywhere else. That is a genuinely new capability rather than a repackaging, and it is the strongest reason to enable the Microsoft traffic profile even in an organisation not replacing its VPN.

### 4. What would you plan for that people miss?

Four things. Connector placement and redundancy — connectors are the only path to internal applications, so a single connector is a single point of failure and they should sit close to the applications they publish rather than centrally. Traffic forwarding conflicts, where another VPN client, another SSE product or a local proxy contends for the same traffic; the symptom is inconsistent rather than total failure, which is considerably harder to diagnose than something that simply does not work. Licensing per profile, since the requirements differ and internet access generally needs the higher tier. And break-glass network access, because a misconfiguration that blocks the path to Entra is exactly the same class of problem as a conditional access lockout — it just arrives through the network instead of through policy, and organisations that planned carefully for one often did not plan for the other.

## Certification alignment

- Microsoft Identity and Access Administrator (SC-300) — conditional access and network access
- Microsoft Cybersecurity Architect Expert (SC-100) — zero trust network access
- Azure Network Engineer Associate (AZ-700) — hybrid connectivity
- Microsoft Security Operations Analyst (SC-200) — access telemetry

## References

- Microsoft Learn: Global Secure Access overview and traffic profiles
- Microsoft Learn: Entra Private Access and application segments
- Microsoft Learn: compliant network check in conditional access
- Microsoft: Global Secure Access licensing requirements

## Suggested video search

Global Secure Access Entra private access internet access Microsoft traffic profile connector compliant network conditional access token replay VPN replacement

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
