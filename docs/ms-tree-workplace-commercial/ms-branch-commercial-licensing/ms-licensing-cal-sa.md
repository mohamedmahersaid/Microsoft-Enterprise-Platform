---
id: 'ms-licensing-cal-sa'
title: 'Windows Server and SQL Server CAL Models Software Assurance and Hybrid Benefit'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft 365 Workplace and Commercial Models'
branch: 'Agreements, Licence Models and Support'
---

# Windows Server and SQL Server CAL Models Software Assurance and Hybrid Benefit

**Level:** Advanced
**Tree:** [Microsoft 365 Workplace and Commercial Models](../README.md)
**Branch:** [Agreements, Licence Models and Support](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# CAL Models, Software Assurance and Azure Hybrid Benefit

Server licensing is where Microsoft licensing stops being a procurement concern and becomes an architecture one, because **the licence model changes the right technical design**.

## Two ways to license a server workload

**Server plus Client Access Licence (CAL)** — you license the server, then license every user or device that accesses it. CALs come in **user** and **device** flavours and the choice is not cosmetic: a call centre with three shifts sharing forty terminals wants device CALs; a workforce with a laptop, a phone and a tablet each wants user CALs. Choosing wrong can triple the cost of the same estate.

**Core-based licensing** — you license the physical cores, with a minimum per processor and per server, and access is unlimited. This is how SQL Server Enterprise and Windows Server Datacenter are typically bought.

The decision point is **whether you can count the accessing population**. An internal application with a known user list is straightforwardly CAL-licensed. An internet-facing service cannot be, which is why external-facing SQL workloads land on core licensing regardless of size.

## Where this changes the design

**Virtualisation density.** Windows Server **Standard** licenses two virtual machines per licensed set of cores; **Datacenter** licenses unlimited VMs on that host. There is a crossover point — commonly around twelve to fourteen VMs per host — above which Datacenter is cheaper. That single fact drives host sizing, consolidation ratio and cluster design.

**High availability and DR.** Passive secondary replicas may be free **only with Software Assurance**, and only within defined limits. Without SA the standby is fully licensed, which can double the cost of a resilience design that looked free.

**Cluster licensing follows the host, not the guest.** In a cluster where VMs can move to any node, every node that could run a licensed VM must be licensed for it. Live migration is a licensing event, and anti-affinity rules can be a cost control.

## Software Assurance is a capability, not a support contract

SA is frequently treated as optional maintenance. It carries entitlements that are not obtainable any other way: **version upgrade rights**, **licence mobility** to service-provider infrastructure, **passive failover rights**, and — crucially — it is the prerequisite for **Azure Hybrid Benefit**.

Dropping SA to save cost frequently removes an entitlement the architecture already depends on, and the discovery happens at the next audit rather than at the decision.

## Azure Hybrid Benefit

AHB lets existing Windows Server and SQL Server licences with active SA be applied to Azure compute, paying only the base compute rate. For an estate with a substantial licensed footprint this is one of the largest single levers on Azure cost.

Two cautions. The on-premises licence **cannot be in use in both places at once** beyond a defined transition window, so a migration that runs old and new in parallel needs that period counted. And AHB must be **applied at deployment or afterwards explicitly** — it is not automatic, and machines deployed without it quietly pay the licence-included rate indefinitely.

## Architecture and flow

```mermaid
flowchart TD
    S["Server licensing is an ARCHITECTURE concern"] --> S1["The licence model changes the right technical design"]
    W["Two ways to license a server workload"] --> W1["SERVER + CAL - license server, then every user or device"]
    W1 --> W1a["USER CALs: laptop + phone + tablet per person"]
    W1 --> W1b["DEVICE CALs: 3 shifts sharing 40 terminals"]
    W1b --> W1c["Choosing wrong can TRIPLE the cost of the same estate"]
    W --> W2["CORE-BASED - license physical cores, unlimited access"]
    W2 --> W2a["Minimum per processor and per server"]
    W --> W3["Decision point: can you COUNT the accessing population?"]
    W3 --> W3a["Internal app with a known user list -> CAL"]
    W3 --> W3b["Internet-facing -> cannot count -> core licensing"]
    D["Where it changes the design"] --> D1["VIRTUALISATION DENSITY"]
    D1 --> D1a["Standard: 2 VMs per licensed core set"]
    D1 --> D1b["Datacenter: unlimited VMs on that host"]
    D1b --> D1c["Crossover commonly 12-14 VMs per host"]
    D1c --> D1d["Drives host sizing, consolidation ratio, cluster design"]
    D --> D2["HA and DR"]
    D2 --> D2a["Passive replicas free ONLY with Software Assurance"]
    D2a --> D2b["Without SA the standby is fully licensed"]
    D2b --> D2c["Can double the cost of a resilience design that looked free"]
    D --> D3["CLUSTER licensing follows the HOST, not the guest"]
    D3 --> D3a["Every node a VM could move to must be licensed"]
    D3a --> D3b["Live migration is a licensing event"]
    D3b --> D3c["Anti-affinity rules can be a COST CONTROL"]
    A["Software Assurance is a CAPABILITY, not maintenance"] --> A1["Version upgrade rights"]
    A --> A2["Licence mobility to service providers"]
    A --> A3["Passive failover rights"]
    A --> A4["Prerequisite for AZURE HYBRID BENEFIT"]
    A4 --> A5["Dropping SA removes entitlements the architecture depends on"]
    A5 --> A6["Discovered at the next AUDIT, not at the decision"]
    H["Azure Hybrid Benefit"] --> H1["Existing licences with active SA applied to Azure compute"]
    H1 --> H2["Pay only the base compute rate"]
    H2 --> H3["One of the largest single levers on Azure cost"]
    H --> H4["CAUTION: cannot be in use in both places at once"]
    H4 --> H5["Parallel-run migration needs the transition window counted"]
    H --> H6["CAUTION: must be applied explicitly, it is NOT automatic"]
    H6 --> H7["Machines deployed without it pay licence-included indefinitely"]
```

## Commands

### Command 1

Find machines paying the licence-included rate because hybrid benefit was never applied

```text
az vm list --query "[?licenseType==null].{name:name,rg:resourceGroup,size:hardwareProfile.vmSize}" --output table
```

### Command 2

Apply Azure Hybrid Benefit to a running machine, since it is not automatic and does not backfill

```text
az vm update --name vm-app01 --resource-group rg-prod --set licenseType=Windows_Server
```

### Command 3

Check SQL licence type on Azure SQL virtual machines separately from the Windows licence

```text
az sql vm list --query "[].{name:name,license:sqlServerLicenseType,sku:sqlImageSku}" --output table
```

### Command 4

Count cores and virtual machines per host to locate the Standard-versus-Datacenter crossover

```text
Get-VMHost | Select-Object Name, LogicalProcessorCount, @{n='VMs';e={(Get-VM -ComputerName $_.Name).Count}}
```

### Command 5

Enumerate cluster nodes, every one of which must be licensed for any VM that could move there

```text
Get-ClusterNode | ForEach-Object { [pscustomobject]@{Node=$_.Name; VMs=(Get-VM -ComputerName $_.Name).Count} }
```

### Command 6

Establish physical core counts, which is the licensable unit rather than virtual cores

```text
Get-VM | Get-VMProcessor | Select-Object VMName, Count; Get-WmiObject Win32_Processor | Select-Object NumberOfCores, NumberOfLogicalProcessors
```

### Command 7

Read SQL Server edition and core count, which together determine the licence position

```text
Invoke-Sqlcmd -Query "SELECT SERVERPROPERTY('Edition') AS edition, SERVERPROPERTY('ProductVersion') AS version, cpu_count, hyperthread_ratio FROM sys.dm_os_sys_info"
```

## Automation scripts

### model-server-licence-position.py

```python
#!/usr/bin/env python3
"""Models Windows Server Standard versus Datacenter per host, checks cluster licensing,
and finds Azure machines silently paying the licence-included rate.

Three things this exists to surface, all of which change the DESIGN rather than just the
invoice:

  1. Standard licenses two VMs per licensed core set; Datacenter licenses unlimited VMs on
     that host. The crossover - commonly 12-14 VMs - drives host sizing and consolidation
     ratio, so it belongs in the design conversation rather than in procurement.
  2. Cluster licensing follows the HOST, not the guest. Every node a licensed VM could move
     to must be licensed for it, which makes live migration a licensing event and
     anti-affinity rules a cost control.
  3. Azure Hybrid Benefit is not automatic and does not backfill. A machine deployed without
     it pays the licence-included rate indefinitely and nothing reports that as an error.

Input CSV:
    host,cores,vms,cluster,sa_active
    esx01,32,18,prod-cluster,yes
    esx02,32,4,prod-cluster,yes

Usage:
    python3 model-server-licence-position.py hosts.csv --std-cost 1069 --dc-cost 6155
"""
import argparse
import csv
import sys
from collections import defaultdict

CORE_PACK = 16  # licences are sold in packs; minimum 16 cores per server


def packs_for(cores):
    return max(1, -(-max(cores, CORE_PACK) // CORE_PACK))


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("csvfile")
    ap.add_argument("--std-cost", type=float, required=True, help="cost per Standard core pack")
    ap.add_argument("--dc-cost", type=float, required=True, help="cost per Datacenter core pack")
    args = ap.parse_args()

    if args.dc_cost <= args.std_cost:
        print("error: Datacenter pack should cost more than Standard", file=sys.stderr)
        return 1

    try:
        with open(args.csvfile, newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no hosts listed", file=sys.stderr)
        return 1

    clusters = defaultdict(list)
    total_std = total_dc = 0.0
    no_sa = []

    print("PER-HOST EDITION MODEL")
    for r in rows:
        try:
            cores = int(r["cores"])
            vms = int(r["vms"])
        except (KeyError, ValueError):
            print("error: bad cores/vms for %r" % r.get("host"), file=sys.stderr)
            return 1
        p = packs_for(cores)
        # Standard licenses 2 VMs per licensed core set - stack sets to cover more.
        sets_needed = -(-vms // 2) if vms else 1
        std = p * sets_needed * args.std_cost
        dc = p * args.dc_cost
        total_std += std
        total_dc += dc
        pick = "Datacenter" if dc <= std else "Standard"
        print("  %-10s %3d cores %3d VMs   std %10.0f   dc %10.0f   -> %s"
              % (r["host"][:10], cores, vms, std, dc, pick))
        clusters[r.get("cluster", "(none)")].append((r["host"], vms, cores))
        if (r.get("sa_active") or "").strip().lower() not in ("yes", "y", "true"):
            no_sa.append(r["host"])

    # crossover: Datacenter wins when p*dc <= p*ceil(vms/2)*std  ->  vms >= 2*dc/std
    crossover = 2 * args.dc_cost / args.std_cost
    print("\n  crossover at approximately %.1f VMs per host" % crossover)
    print("  This is a DESIGN input, not a procurement one - it drives host sizing and")
    print("  consolidation ratio directly.")

    print("\nCLUSTER LICENSING - follows the HOST, not the guest")
    exit_code = 0
    for cname, hosts in sorted(clusters.items()):
        if cname == "(none)":
            continue
        total_cores = sum(h[2] for h in hosts)
        loaded = [h for h in hosts if h[1] > 0]
        print("  %-16s %d node(s), %d cores total, %d node(s) currently running VMs"
              % (cname, len(hosts), total_cores, len(loaded)))
        if len(loaded) < len(hosts):
            print("      %d node(s) run nothing today but must still be licensed - any node a"
                  % (len(hosts) - len(loaded)))
            print("      licensed VM COULD move to must be licensed for it. Live migration is a")
            print("      licensing event, and anti-affinity rules can be a cost control.")
            exit_code = 1

    if no_sa:
        print("\nHOSTS WITHOUT ACTIVE SOFTWARE ASSURANCE (%d)" % len(no_sa))
        for h in no_sa:
            print("  %s" % h)
        print("  SA is a capability, not a support contract. Without it you lose passive")
        print("  failover rights - so the standby is fully licensed, which can double the cost")
        print("  of a resilience design that looked free - plus version upgrade rights, licence")
        print("  mobility, and eligibility for Azure Hybrid Benefit entirely.")
        exit_code = 1

    print("\nSeparately, check Azure for machines with no licenseType set. Hybrid Benefit is")
    print("not automatic and does not backfill - a machine deployed without it pays the")
    print("licence-included rate indefinitely and nothing reports that as an error:")
    print("  az vm list --query \"[?licenseType==null].name\" --output tsv")
    return exit_code


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Determine the correct Windows Server edition for a real host, prove cluster licensing follows the host, and find Azure machines silently paying the licence-included rate.

### Steps

1. Count physical cores and running virtual machines on a virtualisation host.
2. Calculate the Standard licence cost for that VM count and compare against Datacenter.
3. Identify the crossover VM count for your pricing and record it as a design input.
4. Enumerate all nodes in a cluster and note which currently run no virtual machines.
5. Explain why the idle nodes still require licensing.
6. Determine whether an anti-affinity rule could reduce the licensed node count.
7. Establish whether Software Assurance is active and list the entitlements that depend on it.
8. For a DR design with a passive secondary, determine whether it is free or fully licensed.
9. List Azure virtual machines with no licenseType set and calculate the overpayment.
10. Apply hybrid benefit to one machine and confirm the rate changes going forward but does not backfill.

### Validation

The Standard-versus-Datacenter crossover is calculated from real core counts and pricing.,Every cluster node is shown to require licensing regardless of current VM placement.,The passive secondary is correctly identified as free or licensed based on SA status.,At least one Azure machine paying the licence-included rate unnecessarily is found and corrected.

## Operational automation

## Automating licence position

**Scan Azure continuously for machines with no licenseType set.** Hybrid benefit is not automatic and does not backfill, so every day a machine runs without it is money spent that cannot be recovered — and nothing in the platform reports it as an error.

**Recompute the Standard-versus-Datacenter position when consolidation ratios change.** The crossover is a function of VM density, so a host that was correctly Standard becomes incorrectly Standard as workloads are added.

**Alert before Software Assurance lapses, not after.** SA carries passive failover rights, licence mobility and hybrid benefit eligibility; dropping it silently removes entitlements the architecture already depends on, and the discovery normally happens at audit.

**Track cluster membership as a licensing input.** Adding a node to a cluster is a licensing event because any node a licensed VM could move to must be licensed for it, and cluster expansion is rarely reviewed for cost.

## Troubleshooting

### Scenario 1: An audit found the estate under-licensed despite every server being licensed

**Likely cause:** Cluster licensing follows the host — every node a licensed VM could move to must be licensed, including nodes currently running nothing

**Resolution:** License every node in the cluster for the workloads that could land there, or use anti-affinity rules to constrain placement as a deliberate cost control

### Scenario 2: CAL costs were far higher than modelled

**Likely cause:** User CALs were purchased for a population better served by device CALs, or the reverse

**Resolution:** Match the CAL type to the access pattern — shift workers sharing terminals want device CALs, multi-device users want user CALs, and choosing wrong can triple the cost

### Scenario 3: Azure compute cost stayed high after migrating a licensed estate

**Likely cause:** Azure Hybrid Benefit was never applied; it is not automatic and machines deployed without it pay the licence-included rate indefinitely

**Resolution:** Scan for machines with no licenseType, apply the benefit, and note it does not backfill so the prior overpayment is unrecoverable

### Scenario 4: A DR standby turned out to be fully licensed

**Likely cause:** Passive failover rights require active Software Assurance and SA had lapsed or was never purchased

**Resolution:** Treat SA as a capability rather than optional maintenance; without it the standby is licensed and the resilience design costs roughly double what was modelled

### Scenario 5: A consolidation project made licensing more expensive rather than less

**Likely cause:** Increasing VM density on Standard-licensed hosts crossed the point where Datacenter is cheaper, and nothing recomputed it

**Resolution:** Recalculate the edition crossover whenever consolidation ratios change, since the correct edition is a function of VM count per host

### Scenario 6: A licence audit during a migration found double usage

**Likely cause:** The on-premises licence and its Azure Hybrid Benefit application ran in parallel beyond the permitted transition window

**Resolution:** Count the parallel-run period explicitly in the migration plan; the entitlement does not permit indefinite use in both places

## Interview questions

### 1. When would you choose core licensing over server plus CAL?

The decision point is whether you can count the accessing population. An internal application with a known user list is straightforwardly CAL-licensed and usually cheaper that way. An internet-facing service cannot be — you cannot enumerate the users — which is why external-facing SQL workloads land on core licensing essentially regardless of size. Within the CAL model there is a second choice that is not cosmetic: user versus device. A call centre running three shifts across forty terminals wants device CALs, because forty devices serve a hundred and twenty people. A workforce where each person has a laptop, a phone and a tablet wants user CALs for exactly the inverse reason. Getting that backwards can triple the cost of the same estate, and it is decided by an access pattern the architect knows and procurement usually does not.

### 2. How does licensing affect virtualisation design?

Directly, through the Standard-versus-Datacenter crossover. Windows Server Standard licenses two virtual machines per licensed set of cores, so covering more means stacking licence sets; Datacenter licenses unlimited VMs on that host. There is a crossover point — commonly around twelve to fourteen VMs per host depending on your pricing — above which Datacenter is simply cheaper. That is not a procurement detail, it is a design input: it drives host sizing and target consolidation ratio. The related trap is that it moves. A host correctly licensed as Standard at eight VMs becomes incorrectly licensed at sixteen, and nothing recomputes it because the licensing decision was made once at build. I would recalculate the position whenever consolidation ratios change materially.

### 3. Why does cluster licensing catch people out?

Because licensing follows the host rather than the guest. In a cluster where virtual machines can move to any node, every node that could run a licensed VM has to be licensed for it — including nodes that are running nothing today. Organisations license the nodes with workloads on them, pass their own internal check, and fail an audit. Two consequences worth stating in a design review: live migration is a licensing event, not just an operational one, so adding a node to a cluster changes the licence position. And anti-affinity rules become a genuine cost control — constraining which nodes a licensed workload may land on reduces the set that must be licensed, which is one of the few places where a placement rule has a direct commercial effect.

### 4. What is Software Assurance actually for?

It is a capability rather than a support contract, and treating it as optional maintenance is where the money is lost. SA carries entitlements that cannot be obtained any other way: version upgrade rights, licence mobility to service-provider infrastructure, passive failover rights, and eligibility for Azure Hybrid Benefit. That last one matters most in practice — for an estate with a substantial licensed footprint, hybrid benefit is one of the largest single levers on Azure cost, and it requires active SA. So dropping SA to save a line item frequently removes an entitlement the architecture already depends on. Passive failover is the sharpest example: without SA the standby in a DR design is fully licensed, which roughly doubles the cost of a resilience posture that was modelled as free. And the discovery normally happens at the next audit rather than at the decision, which is the worst possible sequencing.

## Certification alignment

- Microsoft Azure Fundamentals (AZ-900) — cost management and hybrid benefit
- Azure Solutions Architect Expert (AZ-305) — compute and licensing in design
- Microsoft Windows Server Hybrid Administrator (AZ-800) — licensing and activation
- Azure Database Administrator Associate (DP-300) — SQL Server licensing models

## References

- Microsoft Product Terms: Windows Server and SQL Server licensing
- Microsoft: Azure Hybrid Benefit documentation
- Microsoft Software Assurance benefits overview
- Microsoft licensing briefs: virtualisation and failover rights

## Suggested video search

Windows Server Datacenter Standard core licensing CAL user device SQL Server Software Assurance Azure Hybrid Benefit passive failover

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
