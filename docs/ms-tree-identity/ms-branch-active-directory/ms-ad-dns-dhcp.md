---
id: 'ms-ad-dns-dhcp'
title: 'Active Directory Integrated DNS Zones and DHCP Service Design'
level: 'Intermediate'
forest: 'Microsoft Ecosystem'
tree: 'Windows Server & Hybrid Identity'
branch: 'Active Directory Domain Services'
---

# Active Directory Integrated DNS Zones and DHCP Service Design

**Level:** Intermediate
**Tree:** [Windows Server & Hybrid Identity](../README.md)
**Branch:** [Active Directory Domain Services](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# AD-Integrated DNS and DHCP Design

**Active Directory does not work without correct DNS.** Domain controllers publish their services as SRV records, and clients find a domain controller by querying DNS rather than by any other mechanism. That single dependency makes DNS design an Active Directory concern rather than a networking one.

## AD-integrated zones and what they change

An AD-integrated zone stores records in the directory rather than in a text file. Three consequences follow.

**Replication uses AD replication**, so zone data travels with everything else and needs no separate zone transfer configuration.

**Every DC running DNS is writable** — there is no primary and secondary distinction, so an update can be made anywhere and converges.

**Access control is directory ACLs**, which is what makes secure dynamic update possible.

**Secure dynamic update is the setting that matters.** With it, a record can only be updated by the object that owns it. Without it, any host can overwrite any record — including a domain controller's — which is a straightforward hijack.

## The client-side rule that causes most AD problems

**Domain members must point exclusively at DNS servers that host the AD zone.** Not primarily — exclusively.

Adding a public resolver as a secondary is the classic mistake. It appears to work because most queries succeed, and then intermittently a client queries the public resolver for an internal SRV record, gets NXDOMAIN, and fails to find a domain controller. The symptom is intermittent authentication or Group Policy failure that correlates with nothing.

External resolution belongs in **forwarders on the DNS servers**, not in the client's resolver list.

## Scavenging is off by default and should not be

Dynamic records accumulate. Without ageing and scavenging, stale records persist indefinitely and a reissued address resolves to the previous holder.

The caution is that scavenging is genuinely destructive when misconfigured — the intervals interact, and a no-refresh plus refresh interval shorter than the DHCP lease deletes records for live hosts.

## DHCP design decisions that matter

**Lease duration is a trade.** Short leases reclaim addresses quickly and increase traffic and DNS churn; long leases are quiet and exhaust a pool slowly after a reduction in devices.

**Failover** — load balance or hot standby — is what prevents a single DHCP server outage becoming an estate-wide loss of addressing as leases expire.

**Reservations belong to the network, options belong to the scope.** A device needing a stable address gets a reservation; a subnet needing a different gateway or DNS list gets scope options.

**DHCP name protection** stops a non-Windows device claiming a name a domain member owns, which is the DNS hijack case arriving through DHCP.

## What to monitor

**Scope utilisation** with an alert well before exhaustion, because exhaustion presents as new devices simply not working. **Failover relationship health**, since a broken relationship is silent until the partner fails. And **stale record counts**, which indicate whether scavenging is actually running.

## Architecture and flow

```mermaid
flowchart TD
    A["AD DOES NOT WORK WITHOUT CORRECT DNS"] --> A1["DCs publish services as SRV records"]
    A1 --> A2["Clients find a DC by querying DNS - no other mechanism"]
    A2 --> A3["So DNS design is an AD concern, not a networking one"]
    I["AD-INTEGRATED ZONES"] --> I1["Records in the directory, not a text file"]
    I1 --> I2["Replication uses AD replication - no zone transfers"]
    I1 --> I3["Every DC running DNS is WRITABLE"]
    I3 --> I3a["No primary/secondary - update anywhere, converges"]
    I1 --> I4["Access control is directory ACLs"]
    I4 --> I5["Which is what makes SECURE DYNAMIC UPDATE possible"]
    S{"Secure dynamic update is THE setting"} --> S1["With it: a record is updated only by its owner"]
    S --> S2["Without it: ANY host can overwrite ANY record"]
    S2 --> S3["Including a domain controller's - a straightforward hijack"]
    C["The client-side rule"] --> C1["Members point EXCLUSIVELY at DNS hosting the AD zone"]
    C1 --> C2["Not primarily. Exclusively."]
    C --> C3["Classic mistake: a public resolver as secondary"]
    C3 --> C4["Appears to work - most queries succeed"]
    C4 --> C5["Then a client asks the public resolver for an internal SRV"]
    C5 --> C6["NXDOMAIN, no domain controller found"]
    C6 --> C7["Intermittent auth or GPO failure correlating with nothing"]
    C --> C8["External resolution goes in FORWARDERS on the servers"]
    V["Scavenging is off by default and should not be"] --> V1["Dynamic records accumulate"]
    V1 --> V2["Stale records persist; a reissued address resolves to the old holder"]
    V --> V3["CAUTION: genuinely destructive when misconfigured"]
    V3 --> V4["no-refresh + refresh shorter than the DHCP lease"]
    V4 --> V5["...deletes records for LIVE hosts"]
    D["DHCP decisions that matter"] --> D1["LEASE DURATION is a trade"]
    D1 --> D1a["Short: reclaims fast, more traffic and DNS churn"]
    D1 --> D1b["Long: quiet, exhausts a pool slowly after devices reduce"]
    D --> D2["FAILOVER - load balance or hot standby"]
    D2 --> D2a["Prevents one outage becoming estate-wide as leases expire"]
    D --> D3["Reservations belong to the NETWORK, options to the SCOPE"]
    D --> D4["NAME PROTECTION stops a non-Windows device claiming a member name"]
    D4 --> D4a["The DNS hijack case arriving through DHCP"]
    M["Monitor"] --> M1["Scope utilisation, well before exhaustion"]
    M1 --> M1a["Exhaustion presents as new devices simply not working"]
    M --> M2["Failover relationship health - silent until the partner fails"]
    M --> M3["Stale record count - shows whether scavenging actually runs"]
```

## Commands

### Command 1

Confirm zones are AD-integrated and that dynamic update is set to secure only

```text
Get-DnsServerZone | Where-Object IsDsIntegrated | Select-Object ZoneName, DynamicUpdate, ReplicationScope
```

### Command 2

Verify the SRV records clients use to locate a domain controller, which is the dependency AD rests on

```text
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.$env:USERDNSDOMAIN
```

### Command 3

Check that members point exclusively at AD DNS, since a public resolver in the list causes intermittent failures

```text
Get-DnsClientServerAddress -AddressFamily IPv4 | Select-Object InterfaceAlias, ServerAddresses
```

### Command 4

Confirm external resolution is handled by forwarders on the server rather than by the client resolver list

```text
Get-DnsServerForwarder; Get-DnsServerRootHint | Measure-Object
```

### Command 5

Read scavenging configuration, and compare the intervals against the DHCP lease before enabling it

```text
Get-DnsServerScavenging; Get-DnsServerZoneAging -Name corp.example.com
```

### Command 6

Check failover relationship state, which is silent when broken until the partner actually fails

```text
Get-DhcpServerv4Failover | Select-Object Name, Mode, State, PartnerServer, LoadBalancePercent
```

### Command 7

Monitor scope utilisation, since exhaustion presents as new devices simply not working

```text
Get-DhcpServerv4ScopeStatistics | Select-Object ScopeId, Free, InUse, PercentageInUse | Sort-Object PercentageInUse -Descending
```

## Automation scripts

### audit-ad-dns-dhcp.ps1

```powershell
# Audits the DNS and DHCP configuration Active Directory depends on, leading with the two
# settings that cause the most difficult-to-diagnose problems.
#
#   CLIENT RESOLVER LIST. Domain members must point EXCLUSIVELY at DNS servers hosting the
#   AD zone - not primarily, exclusively. Adding a public resolver as a secondary appears to
#   work because most queries succeed, and then intermittently a client asks the public
#   resolver for an internal SRV record, gets NXDOMAIN, and cannot find a domain controller.
#   The symptom is intermittent authentication or Group Policy failure that correlates with
#   nothing. External resolution belongs in FORWARDERS on the servers.
#
#   SECURE DYNAMIC UPDATE. With it, a record can only be updated by the object that owns it.
#   Without it, any host can overwrite any record including a domain controller's, which is
#   a straightforward hijack.
#
# It also checks scavenging - which is off by default and should not be, but is genuinely
# destructive when the intervals are shorter than the DHCP lease - and DHCP failover, which
# is silent when broken until the partner actually fails.

[CmdletBinding()]
param(
    [string[]]$DnsServer = @($env:COMPUTERNAME),
    [string[]]$DhcpServer = @()
)
$ErrorActionPreference = 'Stop'
$findings = 0

Write-Host 'AD DNS AND DHCP AUDIT'
Write-Host ''

foreach ($srv in $DnsServer) {
    Write-Host ("DNS SERVER {0}" -f $srv)

    try { $zones = Get-DnsServerZone -ComputerName $srv -ErrorAction Stop | Where-Object { -not $_.IsReverseLookupZone } }
    catch { Write-Warning ("  unreachable: {0}" -f $_.Exception.Message); continue }

    foreach ($z in $zones) {
        Write-Host ('  {0,-32} integrated={1} update={2}' -f $z.ZoneName, $z.IsDsIntegrated, $z.DynamicUpdate)
        if ($z.IsDsIntegrated -and $z.DynamicUpdate -ne 'Secure') {
            Write-Host '      DYNAMIC UPDATE IS NOT SECURE-ONLY. Any host can overwrite any record'
            Write-Host '      in this zone, including a domain controller record. Set it to Secure.'
            $findings++
        }
        if (-not $z.IsDsIntegrated -and $z.ZoneType -eq 'Primary') {
            Write-Host '      NOT AD-INTEGRATED - no directory ACLs, so secure dynamic update is not'
            Write-Host '      available and replication needs separate zone transfer configuration.'
            $findings++
        }
    }

    # --- forwarders --------------------------------------------------------------------------
    $fwd = Get-DnsServerForwarder -ComputerName $srv -ErrorAction SilentlyContinue
    if ($fwd -and $fwd.IPAddress) {
        Write-Host ('  forwarders: {0}' -f ($fwd.IPAddress -join ', '))
    } else {
        Write-Host '  no forwarders configured - external resolution relies on root hints'
    }

    # --- scavenging --------------------------------------------------------------------------
    $scav = Get-DnsServerScavenging -ComputerName $srv -ErrorAction SilentlyContinue
    if ($scav) {
        Write-Host ('  scavenging: {0}  norefresh={1} refresh={2}' -f $scav.ScavengingState, $scav.NoRefreshInterval, $scav.RefreshInterval)
        if (-not $scav.ScavengingState) {
            Write-Host '      DISABLED. Dynamic records accumulate indefinitely, so a reissued'
            Write-Host '      address resolves to its previous holder.'
            $findings++
        }
    }
    Write-Host ''
}

# --- client resolver list ------------------------------------------------------------------------
Write-Host 'CLIENT RESOLVER CONFIGURATION (this host)'
$adDns = @()
foreach ($srv in $DnsServer) {
    try { $adDns += ([System.Net.Dns]::GetHostAddresses($srv) | Where-Object { $_.AddressFamily -eq 'InterNetwork' }).IPAddressToString }
    catch { }
}
$configured = Get-DnsClientServerAddress -AddressFamily IPv4 |
              Where-Object { $_.ServerAddresses.Count -gt 0 }
foreach ($c in $configured) {
    Write-Host ('  {0,-24} {1}' -f $c.InterfaceAlias, ($c.ServerAddresses -join ', '))
    $foreign = @($c.ServerAddresses | Where-Object { $adDns -notcontains $_ })
    if ($foreign.Count -gt 0) {
        Write-Host ('      NON-AD RESOLVER PRESENT: {0}' -f ($foreign -join ', '))
        Write-Host '      This appears to work because most queries succeed. Intermittently a'
        Write-Host '      client will query it for an internal SRV record, receive NXDOMAIN, and'
        Write-Host '      fail to locate a domain controller - producing authentication or Group'
        Write-Host '      Policy failures that correlate with nothing. Remove it and put external'
        Write-Host '      resolution in forwarders on the DNS servers instead.'
        $findings++
    }
}

# --- SRV record health ------------------------------------------------------------------------------
Write-Host ''
Write-Host 'DOMAIN CONTROLLER LOCATOR RECORDS'
$domain = $env:USERDNSDOMAIN
if ($domain) {
    foreach ($rec in @("_ldap._tcp.dc._msdcs.$domain", "_kerberos._tcp.dc._msdcs.$domain")) {
        try {
            $srv = Resolve-DnsName -Name $rec -Type SRV -ErrorAction Stop
            Write-Host ('  {0,-44} {1} record(s)' -f $rec, @($srv | Where-Object Type -eq 'SRV').Count)
        } catch {
            Write-Host ('  {0,-44} NOT RESOLVABLE' -f $rec)
            Write-Host '      Clients locate a domain controller through these records and through'
            Write-Host '      no other mechanism. Nothing about AD works if they cannot be resolved.'
            $findings++
        }
    }
}

# --- dhcp ---------------------------------------------------------------------------------------------
foreach ($srv in $DhcpServer) {
    Write-Host ''
    Write-Host ("DHCP SERVER {0}" -f $srv)
    try { $scopes = Get-DhcpServerv4ScopeStatistics -ComputerName $srv -ErrorAction Stop }
    catch { Write-Warning ("  unreachable: {0}" -f $_.Exception.Message); continue }

    foreach ($s in ($scopes | Sort-Object PercentageInUse -Descending)) {
        Write-Host ('  scope {0,-16} {1,5:N1}% in use  free={2}' -f $s.ScopeId, $s.PercentageInUse, $s.Free)
        if ($s.PercentageInUse -gt 85) {
            Write-Host '      APPROACHING EXHAUSTION. Exhaustion presents as new devices simply'
            Write-Host '      not working, with nothing in any log naming the cause.'
            $findings++
        }
    }

    $fo = Get-DhcpServerv4Failover -ComputerName $srv -ErrorAction SilentlyContinue
    if (-not $fo) {
        Write-Host '  NO FAILOVER RELATIONSHIP. A DHCP outage becomes an estate-wide loss of'
        Write-Host '  addressing as leases expire.'
        $findings++
    } else {
        foreach ($f in $fo) {
            Write-Host ('  failover {0,-18} mode={1} state={2} partner={3}' -f $f.Name, $f.Mode, $f.State, $f.PartnerServer)
            if ($f.State -ne 'Normal') {
                Write-Host '      NOT IN NORMAL STATE. A broken relationship is silent until the'
                Write-Host '      partner actually fails, which is the worst time to discover it.'
                $findings++
            }
        }
    }

    $np = Get-DhcpServerv4DnsSetting -ComputerName $srv -ErrorAction SilentlyContinue
    if ($np -and -not $np.NameProtection) {
        Write-Host '  NAME PROTECTION DISABLED. A non-Windows device can claim a name a domain'
        Write-Host '  member owns - the DNS hijack case arriving through DHCP.'
        $findings++
    }
}

Write-Host ''
if ($findings -gt 0) {
    Write-Host ("{0} finding(s)." -f $findings)
    Write-Host 'Before enabling scavenging, check the intervals against the DHCP lease: a'
    Write-Host 'no-refresh plus refresh interval shorter than the lease deletes records for'
    Write-Host 'live hosts, which is worse than the stale records it was meant to remove.'
    exit 1
}
Write-Host 'No findings.'
exit 0
```

## Lab

**Objective:** Demonstrate that AD depends on DNS specifically, and reproduce the intermittent failure a non-AD resolver causes.

### Steps

1. Confirm the AD zone is directory-integrated and read its dynamic update setting.
2. Resolve the domain controller locator SRV records and note what they return.
3. Remove the SRV records temporarily and attempt a domain operation, recording the failure.
4. Restore them and confirm the operation succeeds.
5. Add a public resolver as a secondary DNS server on a client.
6. Query an internal SRV record repeatedly and record how often it fails.
7. Remove the public resolver and configure it as a forwarder on the DNS server instead.
8. Set dynamic update to insecure and attempt to overwrite another host record.
9. Set it back to secure and repeat the attempt.
10. Compare the DHCP lease duration against the scavenging intervals and state whether enabling scavenging would be safe.

### Validation

Domain operations fail without the locator SRV records, demonstrating the dependency.,The public secondary resolver produces intermittent rather than consistent failures.,Insecure dynamic update permits overwriting another host record and secure update prevents it.,The scavenging interval versus lease duration comparison is calculated rather than assumed.

## Operational automation

## Automating DNS and DHCP assurance

**Verify client resolver lists across the estate rather than on a sample.** A single machine with a public secondary resolver produces intermittent failures that no log attributes correctly, and it is invisible unless enumerated.

**Assert secure dynamic update on every AD-integrated zone.** Without it any host can overwrite any record, and the configuration is set once and never revisited.

**Monitor DHCP failover state, not just service availability.** A broken relationship is entirely silent until the partner fails, which is precisely when it matters.

**Alert on scope utilisation well before exhaustion.** Exhaustion presents as new devices simply not working, with nothing in any log naming the cause.

## Troubleshooting

### Scenario 1: Intermittent authentication or Group Policy failures correlating with nothing

**Likely cause:** Clients have a non-AD resolver in their DNS list, so some queries for internal SRV records return NXDOMAIN

**Resolution:** Point members exclusively at AD DNS and move external resolution to forwarders on the servers

### Scenario 2: Clients cannot locate a domain controller

**Likely cause:** The locator SRV records are missing or unresolvable, and that is the only mechanism clients use

**Resolution:** Verify the SRV records resolve; nothing about AD functions without them regardless of network reachability

### Scenario 3: A host record was overwritten by a different machine

**Likely cause:** Dynamic update is not set to secure only, so any host can update any record

**Resolution:** Set secure-only dynamic update on AD-integrated zones; this is a straightforward hijack otherwise

### Scenario 4: A reissued address resolves to the previous device

**Likely cause:** Stale dynamic records persist because ageing and scavenging are disabled by default

**Resolution:** Enable scavenging, after checking that the combined intervals exceed the DHCP lease duration

### Scenario 5: Scavenging deleted records for live hosts

**Likely cause:** The no-refresh plus refresh interval is shorter than the DHCP lease, so records expire before clients renew

**Resolution:** Set the intervals against the lease duration; misconfigured scavenging is more damaging than the staleness it addresses

### Scenario 6: A DHCP server outage caused estate-wide addressing loss

**Likely cause:** No failover relationship existed, so leases simply expired with nothing to renew them

**Resolution:** Configure failover in load-balance or hot-standby mode and monitor the relationship state rather than service availability

## Interview questions

### 1. Why is DNS an Active Directory concern rather than a networking one?

Because Active Directory does not function without it in a very specific way: domain controllers publish their services as SRV records, and clients locate a domain controller by querying DNS and through no other mechanism. If those records cannot be resolved, nothing works — authentication, Group Policy, replication — regardless of whether the network path to the domain controller is perfectly fine. That makes the DNS design an AD design decision. The most consequential rule that follows is that domain members must point exclusively at DNS servers hosting the AD zone. Not primarily — exclusively. External resolution belongs in forwarders configured on those servers, not in the client resolver list.

### 2. What happens if a client has a public DNS server as a secondary?

It appears to work, which is exactly what makes it difficult. Most queries succeed because the AD server answers first, so nothing looks wrong for days. Then intermittently a client queries the public resolver for an internal SRV record, receives NXDOMAIN, and cannot find a domain controller — producing an authentication failure or a Group Policy application failure that correlates with nothing anyone can see. The reports are sporadic and machine-specific and the natural instinct is to look at the domain controller or the network. It is one of those configurations that is added for a good reason, resilience, and undermines the thing it was meant to protect. The fix is to remove it from clients entirely and configure it as a forwarder on the DNS server.

### 3. What does secure dynamic update actually protect against?

Any host overwriting any record. AD-integrated zones store records in the directory, which means access control is directory ACLs, and that is what makes secure dynamic update possible — a record can only be updated by the object that owns it. Without it, dynamic update is open: a workstation can register a record for a domain controller name and traffic follows. That is a straightforward hijack requiring no privilege at all beyond being on the network. It is a single setting per zone, it is set once at zone creation, and it is very rarely revisited, which is why I would audit it rather than assume it. The related control on the DHCP side is name protection, which stops a non-Windows device claiming a name a domain member owns — the same attack arriving through a different door.

### 4. What is the risk with DNS scavenging?

Both enabling it and not enabling it. It is off by default, and without it dynamic records accumulate indefinitely, so an address reissued to a new device still resolves to the previous holder — which produces connections going to the wrong machine and is genuinely confusing to diagnose. But scavenging is destructive when misconfigured: the no-refresh and refresh intervals interact, and if their combined duration is shorter than the DHCP lease, records for entirely live hosts get deleted because the client has not had an opportunity to refresh. That is considerably worse than the staleness it was meant to fix. So the check before enabling it is arithmetic rather than judgement — compare the combined interval against the lease duration, and make sure clients have refreshed at least once inside the window.

## Certification alignment

- Windows Server Hybrid Administrator (AZ-800) — DNS and DHCP in a hybrid environment
- Microsoft Certified: Windows Server Hybrid Core Infrastructure (AZ-801)
- CompTIA Network+ — DNS and DHCP services
- Microsoft Identity and Access Administrator (SC-300) — directory dependencies

## References

- Microsoft Learn: DNS requirements for Active Directory
- Microsoft Learn: aging and scavenging of DNS records
- Microsoft Learn: DHCP failover configuration
- Microsoft: DNS dynamic update security

## Suggested video search

Active Directory integrated DNS SRV records secure dynamic update scavenging aging DHCP failover load balance name protection scope options

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
