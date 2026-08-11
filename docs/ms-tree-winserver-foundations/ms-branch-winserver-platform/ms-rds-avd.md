---
id: 'ms-rds-avd'
title: 'Remote Desktop Services Session Hosts and Azure Virtual Desktop'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Windows Server Platform Foundations'
branch: 'Roles, Features and Web Workload Hosting'
---

# Remote Desktop Services Session Hosts and Azure Virtual Desktop

**Level:** Advanced
**Tree:** [Windows Server Platform Foundations](../README.md)
**Branch:** [Roles, Features and Web Workload Hosting](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Session Hosts, RDS and Azure Virtual Desktop

Both deliver a Windows desktop or application over a network, and the architectural difference is **who runs the control plane**.

**RDS** requires you to run everything: connection broker, gateway, web access, licensing server, session hosts — each needing high availability, patching and monitoring.

**AVD** provides the control plane as a managed service. You run only the session hosts, and the brokering, gateway and diagnostics are Microsoft's problem.

That removes most of the operational surface, which is why new deployments choose AVD unless something specific prevents it.

## Pooled versus personal is the decision that determines cost

**Pooled** hosts serve many users on shared machines. Far cheaper, and it requires the user's state to live outside the machine, because they will land on a different host each session.

**Personal** assigns a dedicated machine per user. Simpler for the application, and it costs roughly like giving everyone a virtual PC — which for a large population is a completely different budget.

The rule that decides it: **anything requiring persistent local installation, a device driver or genuinely heavy local state wants personal**. Everything else should be pooled.

## Profile management is where pooled deployments succeed or fail

On a pooled host the user's profile must follow them. **FSLogix** attaches a profile container from an SMB share at sign-in, which is the mechanism that makes pooled work at all.

The storage behind it is the entire performance story. **Profile containers are latency-sensitive and IOPS-hungry at sign-in**, and a login storm — everyone arriving at 09:00 — is the worst case. Undersized storage presents as slow logins, which users report as *the whole system is slow*.

The storage must also be **close to the session hosts**; cross-region profile storage produces a deployment that works in testing with five users and fails at scale.

## Sizing is about users per host, not host size

The useful number is **users per host for this workload**, and it is workload-specific enough that published guidance is a starting point rather than an answer.

The binding constraint is usually **memory, then CPU**. A knowledge-worker profile might be six to eight users per core; a developer workload might be two.

**Measure with a real workload before committing.** The failure is sizing on averages and discovering the peak — logins, a monthly reporting run — exceeds the host.

## What people underestimate

**Image management.** Session hosts are rebuilt from a golden image, so the image build pipeline is the actual product. Estates that update images by hand end up with hosts that differ.

**Licensing.** RDS needs CALs; AVD entitlement comes through Windows and Microsoft 365 licensing, and multi-session Windows requires specific entitlements.

**Application delivery.** Installing everything into the image makes it enormous and slow to update; app attach and MSIX layering separate applications from the image at the cost of complexity.

**Scaling.** AVD scaling plans stop hosts outside working hours, which is one of the largest cost levers available and is frequently left unconfigured.

## Architecture and flow

```mermaid
flowchart TD
    B["Both deliver Windows over a network"] --> B1["The difference is WHO RUNS THE CONTROL PLANE"]
    R["RDS - you run everything"] --> R1["Broker · gateway · web access · licensing · session hosts"]
    R1 --> R2["Each needs HA, patching and monitoring"]
    A["AVD - control plane is managed"] --> A1["You run only the SESSION HOSTS"]
    A1 --> A2["Brokering, gateway and diagnostics are Microsoft's problem"]
    A2 --> A3["Removes most of the operational surface"]
    A3 --> A4["Why new deployments choose AVD unless something prevents it"]
    P{"Pooled versus personal decides COST"} --> P1["POOLED - many users on shared machines"]
    P1 --> P1a["Far cheaper"]
    P1a --> P1b["Requires user state to live OUTSIDE the machine"]
    P1b --> P1c["They land on a different host each session"]
    P --> P2["PERSONAL - a dedicated machine per user"]
    P2 --> P2a["Simpler for the application"]
    P2a --> P2b["Costs roughly like giving everyone a virtual PC"]
    P2b --> P2c["For a large population, a completely different budget"]
    P --> P3["RULE: persistent install, a driver, or heavy local state -> personal"]
    P3 --> P4["Everything else -> pooled"]
    F["PROFILE MANAGEMENT decides whether pooled works"] --> F1["The profile must follow the user"]
    F1 --> F2["FSLogix attaches a container from an SMB share at sign-in"]
    F2 --> F3["The mechanism that makes pooled work at all"]
    F --> F4["The storage behind it IS the performance story"]
    F4 --> F5["Latency-sensitive and IOPS-hungry at sign-in"]
    F5 --> F6["Login storm at 09:00 is the worst case"]
    F6 --> F7["Undersized storage = slow logins"]
    F7 --> F8["Users report it as 'the whole system is slow'"]
    F --> F9["Storage must be CLOSE to the session hosts"]
    F9 --> F10["Cross-region works with five test users, fails at scale"]
    S["Sizing is USERS PER HOST, not host size"] --> S1["Workload-specific enough that guidance is a starting point"]
    S --> S2["Binding constraint is usually MEMORY, then CPU"]
    S2 --> S3["Knowledge worker 6-8 per core · developer maybe 2"]
    S --> S4["MEASURE with a real workload before committing"]
    S4 --> S5["Failure: sizing on averages, discovering the peak"]
    U["Underestimated"] --> U1["IMAGE MANAGEMENT - the build pipeline is the product"]
    U1 --> U2["Hand-updated images produce hosts that differ"]
    U --> U3["LICENSING - RDS needs CALs; AVD comes through Windows and M365"]
    U --> U4["APP DELIVERY - everything in the image makes it huge"]
    U4 --> U5["App attach and MSIX separate apps, at the cost of complexity"]
    U --> U6["SCALING PLANS stop hosts outside working hours"]
    U6 --> U7["One of the largest cost levers, frequently unconfigured"]
```

## Commands

### Command 1

List host pools with their type and session limit, which is the pooled-versus-personal decision made concrete

```text
az desktopvirtualization hostpool list --query "[].{name:name,type:hostPoolType,loadBalancer:loadBalancerType,maxSession:maxSessionLimit}" --output table
```

### Command 2

Show session distribution and drain state across hosts, which is where uneven load becomes visible

```text
az desktopvirtualization sessionhost list --host-pool-name hp-prod --resource-group rg-avd --query "[].{name:name,status:status,sessions:sessions,drain:allowNewSession}" --output table
```

### Command 3

Read the FSLogix configuration, since the profile container is what makes pooled deployments viable

```text
Get-ItemProperty "HKLM:\SOFTWARE\FSLogix\Profiles" | Select-Object Enabled, VHDLocations, SizeInMBs
```

### Command 4

Find profile attach failures and delays, which present to users as slow or broken logins

```text
Get-WinEvent -LogName "Microsoft-FSLogix-Apps/Operational" -MaxEvents 30 | Where-Object LevelDisplayName -in Error,Warning | Select-Object TimeCreated, Message
```

### Command 5

Check the profile storage tier and region, since latency to the session hosts determines sign-in performance

```text
az storage account show --name stavdprofiles --resource-group rg-avd --query "{sku:sku.name,kind:kind,location:primaryLocation,largeFileShares:largeFileSharesState}"
```

### Command 6

Confirm a scaling plan exists, which stops hosts outside working hours and is one of the largest cost levers

```text
az desktopvirtualization scaling-plan list --query "[].{name:name,timeZone:timeZone,schedules:length(schedules)}" --output table
```

### Command 7

Measure memory, CPU and session count together, since memory is usually the binding constraint before CPU

```text
Get-Counter "\Memory\Available MBytes","\Processor(_Total)\% Processor Time","\Terminal Services\Active Sessions" -SampleInterval 5 -MaxSamples 12
```

## Automation scripts

### assess-session-host-sizing.py

```python
#!/usr/bin/env python3
"""Sizes session hosts from MEASURED per-user consumption and peak concurrency, not from
host specifications or published guidance.

The useful number is users per host for this workload, and it is workload-specific enough
that published figures are a starting point rather than an answer - a knowledge-worker
profile might be six to eight users per core while a developer workload is two. The binding
constraint is usually memory before CPU, which is why both are modelled here.

The failure this prevents: sizing on averages and discovering the peak. Logins are the
worst case - everyone arriving at 09:00 - and a monthly reporting run is the second worst.
Undersized profile storage presents as slow logins, which users report as 'the whole system
is slow' rather than as anything identifiable.

Input CSV:
    workload,users,peak_concurrency_pct,mem_per_user_gb,cpu_per_user_cores,profile_gb,persistent_install
    knowledge,900,68,1.6,0.14,12,no
    developer,120,80,6.0,0.6,45,yes

Usage:
    python3 assess-session-host-sizing.py workloads.csv --host-cores 16 --host-mem-gb 128
"""
import argparse
import csv
import math
import sys


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("csvfile")
    ap.add_argument("--host-cores", type=int, required=True)
    ap.add_argument("--host-mem-gb", type=float, required=True)
    ap.add_argument("--os-overhead-gb", type=float, default=8.0)
    args = ap.parse_args()

    try:
        with open(args.csvfile, newline="", encoding="utf-8") as fh:
            rows = list(csv.DictReader(fh))
    except OSError as exc:
        print("error: %s" % exc, file=sys.stderr)
        return 1
    if not rows:
        print("error: no workloads listed", file=sys.stderr)
        return 1

    usable_mem = args.host_mem_gb - args.os_overhead_gb
    if usable_mem <= 0:
        print("error: OS overhead exceeds host memory", file=sys.stderr)
        return 1

    total_hosts = 0
    total_profile_tb = 0.0

    for r in rows:
        name = (r.get("workload") or "?").strip()
        try:
            users = int(r.get("users") or 0)
            peak_pct = float(r.get("peak_concurrency_pct") or 0)
            mem_user = float(r.get("mem_per_user_gb") or 0)
            cpu_user = float(r.get("cpu_per_user_cores") or 0)
            profile_gb = float(r.get("profile_gb") or 0)
        except ValueError:
            print("error: non-numeric value for %r" % name, file=sys.stderr)
            return 1
        if users <= 0 or mem_user <= 0 or cpu_user <= 0:
            print("error: %r needs users, mem_per_user_gb and cpu_per_user_cores" % name,
                  file=sys.stderr)
            return 1

        persistent = (r.get("persistent_install") or "").strip().lower() in ("yes", "y", "true")
        concurrent = math.ceil(users * peak_pct / 100.0)

        by_mem = int(usable_mem // mem_user)
        by_cpu = int(args.host_cores / cpu_user)
        per_host = max(1, min(by_mem, by_cpu))
        binding = "memory" if by_mem <= by_cpu else "CPU"
        hosts = math.ceil(concurrent / per_host) if per_host else 0
        hosts_n1 = hosts + 1

        print("%s" % name)
        print("    users %d, peak concurrency %.0f%% = %d concurrent"
              % (users, peak_pct, concurrent))
        print("    users per host: %d by memory, %d by CPU -> %d (%s is binding)"
              % (by_mem, by_cpu, per_host, binding))
        print("    hosts required: %d, or %d with N+1" % (hosts, hosts_n1))

        if persistent:
            print("    PERSONAL host pool indicated - this workload needs persistent local")
            print("    installation, so state cannot live outside the machine. Cost is roughly")
            print("    a virtual PC per user, which for a large population is a completely")
            print("    different budget from pooled.")
            total_hosts += users
        else:
            total_hosts += hosts_n1

        profile_tb = users * profile_gb / 1024.0
        total_profile_tb += profile_tb
        print("    profile storage: %.1f TB for %d user(s)" % (profile_tb, users))
        print()

    print("TOTALS")
    print("  session hosts (with N+1) : %d" % total_hosts)
    print("  profile storage          : %.1f TB" % total_profile_tb)

    print("\nSIZE THE PROFILE STORAGE FOR THE LOGIN STORM, NOT THE CAPACITY")
    print("  Profile containers are latency-sensitive and IOPS-hungry specifically at")
    print("  sign-in, and everyone arriving at 09:00 is the worst case the system will ever")
    print("  see. Undersized storage presents as slow logins, which users report as 'the")
    print("  whole system is slow' rather than as anything that points at storage.")
    print("  The storage must also sit CLOSE to the session hosts - cross-region profile")
    print("  storage works perfectly in a five-user test and fails at scale.")

    print("\nBEFORE COMMITTING")
    print("  Measure per-user consumption with a REAL workload. These figures are only as")
    print("  good as the inputs, and the classic failure is sizing on averages and then")
    print("  discovering the peak - logins, or a monthly reporting run.")
    print("  Configure a scaling plan to stop hosts outside working hours. It is one of the")
    print("  largest cost levers available and it is frequently left unconfigured entirely.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Build a pooled host pool and demonstrate that profile storage rather than host specification determines the user experience.

### Steps

1. Create a pooled host pool and a personal host pool and compare what each requires.
2. Configure FSLogix to attach profile containers from an SMB share.
3. Sign in as a user, sign out, and confirm the session lands on a different host with state intact.
4. Measure the sign-in time with the profile share on a fast local tier.
5. Move the profile share to a slower tier and repeat the measurement.
6. Simulate a login storm with concurrent sign-ins and record the difference.
7. Move the profile storage to another region and measure again.
8. Measure per-user memory and CPU under a real workload rather than idle.
9. Calculate users per host from the measurement and identify the binding constraint.
10. Configure a scaling plan and calculate the cost saved outside working hours.

### Validation

User state follows the session across different hosts, demonstrating the profile container mechanism.,Sign-in time degrades measurably with slower and more distant profile storage.,The login storm shows worse degradation than steady-state use.,Users per host is derived from measurement, with memory or CPU identified as binding.

## Operational automation

## Automating desktop platform operations

**Build session host images through a pipeline rather than by hand.** The image is the actual product of a virtual desktop platform, and hand-updated images produce hosts that differ in ways nobody can reconstruct.

**Monitor sign-in duration as the primary user-experience metric.** It is what users actually feel, and it is the symptom of profile storage problems that report as generalised slowness.

**Alert on session distribution across hosts, not just host health.** Uneven distribution indicates a broker or drain-mode problem that host-level monitoring reports as healthy.

**Configure scaling plans and report hosts running outside working hours.** It is one of the largest available cost levers and it is frequently never configured at all.

## Troubleshooting

### Scenario 1: Users report the whole system is slow, particularly in the morning

**Likely cause:** Profile container storage cannot sustain the sign-in login storm, which is latency-sensitive and IOPS-hungry

**Resolution:** Size profile storage for the login peak rather than for capacity; the symptom points nowhere near storage

### Scenario 2: A deployment worked in testing and failed at scale

**Likely cause:** Profile storage sits in a different region from the session hosts, which is invisible with a handful of test users

**Resolution:** Place profile storage close to the session hosts; latency compounds with concurrency

### Scenario 3: A user loses settings between sessions on a pooled pool

**Likely cause:** The profile container is not attaching, so state does not follow the user to a different host

**Resolution:** Check the FSLogix operational log for attach failures; pooled deployments depend entirely on this mechanism

### Scenario 4: An application will not work on a pooled host

**Likely cause:** It requires persistent local installation, a device driver or genuinely heavy local state

**Resolution:** Place that workload on a personal pool and accept the cost, which is roughly a virtual PC per user

### Scenario 5: Hosts differ from each other in unpredictable ways

**Likely cause:** Images are updated by hand rather than built through a pipeline

**Resolution:** Treat the image build as the product; a hand-maintained image cannot be reconstructed or reasoned about

### Scenario 6: Costs are far higher than modelled

**Likely cause:** No scaling plan is configured, so hosts run continuously including overnight and at weekends

**Resolution:** Configure a scaling plan; this is one of the largest cost levers and it is commonly never set up

## Interview questions

### 1. RDS or Azure Virtual Desktop?

AVD for anything new unless something specific prevents it, and the reason is the control plane. RDS requires you to run everything — connection broker, gateway, web access, licensing server and the session hosts — and each of those needs its own high availability, patching and monitoring. AVD provides the brokering, gateway and diagnostics as a managed service, so you run only the session hosts. That removes most of the operational surface for the same user-facing outcome, and the operational surface is where the ongoing cost of these platforms actually lives. RDS remains reasonable where there is no connectivity to Azure at all, or where a specific regulatory constraint requires the control plane on-premises, but those are the exceptions rather than the starting position.

### 2. What decides pooled versus personal?

Whether user state can live outside the machine, and the cost difference is large enough that it is worth pushing hard on. Pooled hosts serve many users on shared machines and are far cheaper, but the user lands on a different host each session, so anything persistent must be externalised. Personal assigns a dedicated machine per user, which is much simpler for awkward applications and costs roughly like giving everybody a virtual PC — for a large population that is a completely different budget. The rule I would apply: anything requiring persistent local installation, a device driver, or genuinely heavy local state wants personal; everything else should be pooled. The mistake is defaulting to personal because it is easier to make work, and only noticing the cost at the invoice.

### 3. What determines the user experience on a pooled deployment?

Profile storage, more than host specification. On a pooled host the profile has to follow the user, and FSLogix attaches a profile container from an SMB share at sign-in — that mechanism is what makes pooled viable at all. The consequence is that profile containers are latency-sensitive and IOPS-hungry precisely at sign-in, so the worst case the system will ever face is everyone arriving at nine in the morning. Undersized storage presents as slow logins, and users report that as the whole system being slow, which points nowhere near storage. The related trap is placing the profile share in a different region from the session hosts: it works perfectly in a five-user pilot and fails at scale, because latency compounds with concurrency.

### 4. How would you size it?

On users per host, measured, rather than on host specification. The number is workload-specific enough that published guidance is a starting point and not an answer — a knowledge-worker profile might be six to eight users per core while a developer workload is two, and the binding constraint is usually memory before CPU. So I would measure per-user memory and CPU under a real workload rather than idle, calculate users per host from that, and identify which resource binds. The failure to avoid is sizing on averages and then discovering the peak: logins are the obvious one, and a monthly reporting run is the one that catches people. And separately from sizing, I would configure a scaling plan to stop hosts outside working hours — it is among the largest cost levers available on the platform and it is frequently never configured at all.

## Certification alignment

- Azure Virtual Desktop Specialty (AZ-140)
- Windows Server Hybrid Administrator (AZ-800) — remote desktop services
- Azure Solutions Architect Expert (AZ-305) — compute and storage design
- Microsoft 365 Endpoint Administrator (MD-102) — virtual endpoint delivery

## References

- Microsoft Learn: Azure Virtual Desktop architecture and host pools
- Microsoft Learn: FSLogix profile container configuration and storage options
- Microsoft Learn: Azure Virtual Desktop session host sizing guidelines
- Microsoft Learn: autoscale scaling plans for Azure Virtual Desktop

## Suggested video search

Azure Virtual Desktop host pool pooled personal FSLogix profile container SMB storage login storm session host sizing users per core scaling plan app attach MSIX

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
