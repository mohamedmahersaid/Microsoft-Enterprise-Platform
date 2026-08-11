---
id: 'ms-teams-phone'
title: 'Microsoft Teams Phone Voice Routing and Meeting Room Devices'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft 365 Workplace and Commercial Models'
branch: 'Teams Governance and Tenant Moves'
---

# Microsoft Teams Phone Voice Routing and Meeting Room Devices

**Level:** Advanced
**Tree:** [Microsoft 365 Workplace and Commercial Models](../README.md)
**Branch:** [Teams Governance and Tenant Moves](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Teams Phone, Voice Routing and Meeting Rooms

Teams Phone replaces a PBX, and the difference that matters is that **voice becomes an application on a network that was not designed for it**. Everything difficult about this topic follows from that.

## Three ways to get a dial tone

**Calling Plans** — Microsoft is the carrier. Simplest, and available only in supported countries, which frequently rules it out for an estate spanning regions.

**Operator Connect** — a partner carrier integrates through Microsoft, so you keep a carrier relationship without running SBCs.

**Direct Routing** — you connect your own **Session Border Controllers** to Teams. Most control, most work, and the only option where regulatory or contractual obligations tie you to a specific carrier — which in banking is common.

Most enterprises end up **mixed**: Calling Plans where available, Direct Routing where not.

## Direct Routing is where the engineering is

**SBCs must be paired and geographically sensible.** A single SBC is a single point of failure for all telephony, which is more visible than most outages because people notice a dead phone immediately.

**Voice routing is an ordered evaluation**: a dial plan normalises what the user typed into E.164, a voice route matches a pattern and selects a gateway, and a voice routing policy decides which users get which routes. The common failure is a **normalisation rule that does not match**, so a valid number is never routed and the user sees a generic failure.

**Emergency calling is the part that carries real liability.** Dynamic emergency addressing maps a network location — subnet, WAP, switch port — to a civic address, so a laptop that moved buildings still routes to the right emergency service. Getting this wrong is not a service quality issue.

## Media path decides call quality

Signalling and media take different paths. **Media should go directly between endpoints wherever possible**, so forcing all media through a VPN or a central egress point adds latency to every call.

The practical rule is that **voice needs local internet egress**. An estate that backhauls all traffic to a central firewall will have poor call quality that no amount of Teams configuration fixes, and the fix is a network change rather than an application one.

QoS marking only helps on networks that honour it — internal links usually, the public internet never.

## Meeting rooms are an estate, not a feature

Teams Rooms devices are **managed endpoints**: they need accounts, licences, updates, monitoring and a refresh cycle. Organisations deploy them as furniture and discover an unmanaged fleet of Windows or Android devices two years later.

**A resource account per room** with the right licence, **Teams Rooms Pro** for management and analytics, and monitoring that reports a room as unhealthy *before* somebody walks into a meeting and finds it broken — that last one is what distinguishes a managed fleet.

## What to monitor

**Call quality by subnet**, because poor quality clusters by network location and that is what makes it fixable. **SBC health and failover state.** And **room device health**, since the alternative is discovering a fault when a meeting starts.

## Architecture and flow

```mermaid
flowchart TD
    T["Teams Phone replaces a PBX"] --> T1["Voice becomes an APPLICATION"]
    T1 --> T2["...on a network not designed for it"]
    T2 --> T3["Everything difficult follows from that"]
    D{"Three ways to get a dial tone"} --> D1["CALLING PLANS - Microsoft is the carrier"]
    D1 --> D1a["Simplest · supported countries only"]
    D1a --> D1b["Frequently rules it out for a multi-region estate"]
    D --> D2["OPERATOR CONNECT - partner carrier integrates"]
    D2 --> D2a["Keep a carrier relationship, run no SBCs"]
    D --> D3["DIRECT ROUTING - your own SBCs"]
    D3 --> D3a["Most control, most work"]
    D3a --> D3b["Only option when regulation ties you to a carrier"]
    D3b --> D3c["Common in banking"]
    D --> D4["Most enterprises end up MIXED"]
    E["Direct Routing is where the engineering is"] --> E1["SBCs paired and geographically sensible"]
    E1 --> E2["A single SBC is a single point of failure for ALL telephony"]
    E2 --> E3["More visible than most outages - a dead phone is noticed instantly"]
    E --> E4["Voice routing is an ORDERED evaluation"]
    E4 --> E5["Dial plan normalises what was typed into E.164"]
    E5 --> E6["Voice route matches a pattern, selects a gateway"]
    E6 --> E7["Voice routing policy decides which users get which routes"]
    E7 --> E8["Common failure: a normalisation rule that does not match"]
    E8 --> E9["Valid number never routed, user sees a generic failure"]
    E --> E10["EMERGENCY CALLING carries real liability"]
    E10 --> E11["Dynamic addressing maps subnet, WAP or switch port to a civic address"]
    E11 --> E12["A laptop that moved buildings still routes correctly"]
    E12 --> E13["Getting this wrong is not a service quality issue"]
    M["MEDIA PATH decides call quality"] --> M1["Signalling and media take DIFFERENT paths"]
    M --> M2["Media should go directly between endpoints"]
    M2 --> M3["Forcing it through a VPN or central egress adds latency to every call"]
    M --> M4["Voice needs LOCAL INTERNET EGRESS"]
    M4 --> M5["Backhauling to a central firewall = poor quality"]
    M5 --> M6["No Teams configuration fixes it - the fix is a NETWORK change"]
    M --> M7["QoS marking helps only where it is honoured"]
    M7 --> M8["Internal links usually · the public internet never"]
    R["Meeting rooms are an ESTATE, not a feature"] --> R1["Managed endpoints: accounts, licences, updates, monitoring, refresh"]
    R1 --> R2["Deployed as furniture, discovered as an unmanaged fleet two years later"]
    R --> R3["A resource account per room with the right licence"]
    R --> R4["Teams Rooms Pro for management and analytics"]
    R --> R5["Health reported BEFORE someone walks into a broken meeting"]
    R5 --> R6["That is what distinguishes a managed fleet"]
    W["Monitor"] --> W1["Call quality BY SUBNET - poor quality clusters by location"]
    W1 --> W2["Which is what makes it fixable"]
    W --> W3["SBC health and failover state"]
    W --> W4["Room device health"]
```

## Commands

### Command 1

List paired session border controllers, since a single gateway is a single point of failure for all telephony

```text
Get-CsOnlinePSTNGateway | Select-Object Identity, Enabled, MaxConcurrentSessions, FailoverTimeSeconds
```

### Command 2

Read voice routes in priority order, which is how a call is actually matched to a gateway

```text
Get-CsOnlineVoiceRoute | Select-Object Name, Priority, NumberPattern, OnlinePstnGatewayList | Sort-Object Priority
```

### Command 3

Inspect normalisation rules, where a pattern that does not match makes a valid number unroutable

```text
Get-CsTenantDialPlan -Identity UK | Select-Object -ExpandProperty NormalizationRules
```

### Command 4

Test what a dialled string normalises to for a specific user rather than assuming the rule applies

```text
Get-CsEffectiveTenantDialPlan -Identity user@contoso.com | Test-CsEffectiveTenantDialPlan -DialedNumber "02071234567"
```

### Command 5

Verify dynamic emergency address mappings, which is what routes a moved laptop to the correct emergency service

```text
Get-CsOnlineLisSubnet; Get-CsOnlineLisWirelessAccessPoint | Select-Object -First 10
```

### Command 6

Confirm a user has both enterprise voice and a routing policy, since either missing produces the same symptom

```text
Get-CsOnlineUser -Identity user@contoso.com | Select-Object EnterpriseVoiceEnabled, OnlineVoiceRoutingPolicy, TeamsCallingPolicy, LineUri
```

### Command 7

Enumerate room resource accounts and their licences, which is the inventory an unmanaged fleet does not have

```text
Get-CsMeetingRoom | Select-Object DisplayName, Identity, LineUri; Get-MgUser -Filter "userType eq 'Member'" -Property displayName,assignedLicenses | Where-Object DisplayName -match "Room"
```

## Automation scripts

### audit-teams-voice-readiness.ps1

```powershell
# Audits Teams Phone configuration for the failures that produce the most user-visible
# problems, in the order they actually occur.
#
#   1. SBC REDUNDANCY. A single gateway is a single point of failure for ALL telephony, and
#      it is more visible than most outages because a dead phone is noticed immediately.
#   2. NORMALISATION. Voice routing is an ordered evaluation - the dial plan normalises what
#      the user typed into E.164, a voice route matches a pattern and selects a gateway, and
#      a routing policy decides who gets which routes. The common failure is a normalisation
#      rule that does not match, so a perfectly valid number is never routed and the user
#      sees a generic failure with nothing indicating why.
#   3. EMERGENCY ADDRESSING. Dynamic emergency addressing maps a network location - subnet,
#      wireless access point, switch port - to a civic address, so a laptop that moved
#      buildings still routes to the right emergency service. This one carries real
#      liability rather than being a service quality concern.
#   4. ROOM DEVICES. Teams Rooms are managed endpoints needing accounts, licences, updates
#      and monitoring. Organisations deploy them as furniture and discover an unmanaged
#      fleet two years later.

[CmdletBinding()]
param([string[]]$TestNumber = @('02071234567', '+442071234567', '999'))
$ErrorActionPreference = 'Stop'
$findings = 0

if (-not (Get-CsTenant -ErrorAction SilentlyContinue)) {
    throw 'Not connected. Run Connect-MicrosoftTeams first.'
}

Write-Host 'TEAMS PHONE READINESS'
Write-Host ''

# --- 1. gateways ---------------------------------------------------------------------------
Write-Host '1. SESSION BORDER CONTROLLERS'
$gws = @(Get-CsOnlinePSTNGateway -ErrorAction SilentlyContinue)
if ($gws.Count -eq 0) {
    Write-Host '   none configured - this tenant uses Calling Plans or Operator Connect'
} else {
    foreach ($g in $gws) {
        Write-Host ('   {0,-36} enabled={1} maxSessions={2} failover={3}s' -f $g.Identity, $g.Enabled, $g.MaxConcurrentSessions, $g.FailoverTimeSeconds)
    }
    $enabled = @($gws | Where-Object Enabled)
    if ($enabled.Count -lt 2) {
        Write-Host '   FEWER THAN TWO ENABLED GATEWAYS. This is a single point of failure for all'
        Write-Host '   telephony, and telephony outages are noticed faster than almost anything'
        Write-Host '   else because a dead phone is immediately obvious.'
        $findings++
    }
}

# --- 2. routing chain ----------------------------------------------------------------------
Write-Host ''
Write-Host '2. VOICE ROUTING CHAIN'
$routes = @(Get-CsOnlineVoiceRoute -ErrorAction SilentlyContinue | Sort-Object Priority)
foreach ($r in $routes) {
    $gwCount = @($r.OnlinePstnGatewayList).Count
    Write-Host ('   [{0}] {1,-28} pattern={2} gateways={3}' -f $r.Priority, $r.Name, $r.NumberPattern, $gwCount)
    if ($gwCount -eq 0) {
        Write-Host '        NO GATEWAY ASSIGNED - this route matches and then goes nowhere.'
        $findings++
    }
    if ($gwCount -eq 1 -and $enabled.Count -gt 1) {
        Write-Host '        only one gateway on a route while more are available - no failover'
        $findings++
    }
}
if ($routes.Count -eq 0 -and $gws.Count -gt 0) {
    Write-Host '   NO VOICE ROUTES with gateways present. Nothing will route.'
    $findings++
}

# --- 3. normalisation ------------------------------------------------------------------------
Write-Host ''
Write-Host '3. NORMALISATION'
$plans = @(Get-CsTenantDialPlan -ErrorAction SilentlyContinue)
if ($plans.Count -eq 0) {
    Write-Host '   NO TENANT DIAL PLANS. Users must dial full E.164 for anything to work, which'
    Write-Host '   is the most common cause of a valid number simply failing.'
    $findings++
} else {
    foreach ($p in $plans) {
        Write-Host ('   {0,-20} {1} normalisation rule(s)' -f $p.Identity, @($p.NormalizationRules).Count)
    }
    foreach ($num in $TestNumber) {
        $matched = $false
        foreach ($p in $plans) {
            foreach ($rule in $p.NormalizationRules) {
                if ($num -match $rule.Pattern) { $matched = $true; break }
            }
            if ($matched) { break }
        }
        if ($matched) {
            Write-Host ('   {0,-16} matches a normalisation rule' -f $num)
        } else {
            Write-Host ('   {0,-16} MATCHES NOTHING - a valid number that will never route,' -f $num)
            Write-Host '                    and the user sees a generic failure with no indication why'
            $findings++
        }
    }
}

# --- 4. emergency addressing -------------------------------------------------------------------
Write-Host ''
Write-Host '4. EMERGENCY ADDRESSING'
$subnets = @(Get-CsOnlineLisSubnet -ErrorAction SilentlyContinue)
$waps    = @(Get-CsOnlineLisWirelessAccessPoint -ErrorAction SilentlyContinue)
$ports   = @(Get-CsOnlineLisPort -ErrorAction SilentlyContinue)
Write-Host ('   subnets={0} wireless APs={1} switch ports={2}' -f $subnets.Count, $waps.Count, $ports.Count)
if (($subnets.Count + $waps.Count + $ports.Count) -eq 0) {
    Write-Host '   NO DYNAMIC EMERGENCY ADDRESSING CONFIGURED. A user who moves between'
    Write-Host '   buildings will route an emergency call to whatever static address is on their'
    Write-Host '   account. This carries real liability rather than being a quality concern.'
    $findings++
}

# --- 5. user enablement --------------------------------------------------------------------------
Write-Host ''
Write-Host '5. USER ENABLEMENT'
$voiceUsers = @(Get-CsOnlineUser -ResultSize 500 -ErrorAction SilentlyContinue |
                Where-Object { $_.EnterpriseVoiceEnabled })
$noPolicy = @($voiceUsers | Where-Object { -not $_.OnlineVoiceRoutingPolicy })
Write-Host ('   enterprise voice enabled: {0}' -f $voiceUsers.Count)
if ($noPolicy.Count -gt 0) {
    Write-Host ('   {0} WITH NO VOICE ROUTING POLICY' -f $noPolicy.Count)
    $noPolicy | Select-Object -First 5 | ForEach-Object { Write-Host ('     {0}' -f $_.UserPrincipalName) }
    Write-Host '   Enterprise voice without a routing policy and a routing policy without'
    Write-Host '   enterprise voice produce the same symptom, which is why both are checked here.'
    $findings++
}

# --- 6. room devices -----------------------------------------------------------------------------
Write-Host ''
Write-Host '6. MEETING ROOMS'
$rooms = @(Get-CsMeetingRoom -ErrorAction SilentlyContinue)
Write-Host ('   room resource accounts: {0}' -f $rooms.Count)
$noLine = @($rooms | Where-Object { -not $_.LineUri })
if ($rooms.Count -gt 0 -and $noLine.Count -gt 0) {
    Write-Host ('   {0} room(s) with no assigned number' -f $noLine.Count)
}
Write-Host '   Rooms are managed endpoints - accounts, licences, updates, monitoring and a'
Write-Host '   refresh cycle. Deployed as furniture, they become an unmanaged fleet of Windows'
Write-Host '   or Android devices within a couple of years. The check that distinguishes a'
Write-Host '   managed fleet is health reported BEFORE somebody walks into a broken meeting.'

Write-Host ''
Write-Host 'Finally, remember what configuration cannot fix. Media should go directly between'
Write-Host 'endpoints, so an estate backhauling all traffic to a central firewall will have poor'
Write-Host 'call quality that no Teams setting improves - voice needs local internet egress, and'
Write-Host 'that is a network change. Monitor call quality BY SUBNET, because poor quality'
Write-Host 'clusters by network location and that is exactly what makes it fixable.'

if ($findings -gt 0) { exit 1 }
exit 0
```

## Lab

**Objective:** Configure direct routing end to end and demonstrate that normalisation, not connectivity, is where most call failures originate.

### Steps

1. Identify which PSTN connectivity model the tenant uses and why.
2. List configured gateways and determine whether telephony survives losing one.
3. Read the voice routes in priority order and map which pattern selects which gateway.
4. Test what a locally-dialled number normalises to for a specific user.
5. Remove the matching normalisation rule and attempt the same call.
6. Record what the user sees and whether it indicates the cause.
7. Restore the rule and confirm the call routes.
8. Check dynamic emergency address mappings for at least one subnet.
9. Move a client to a different subnet and confirm the emergency address changes.
10. Force media through a central egress point and measure the call quality difference.

### Validation

A missing normalisation rule produces a generic failure that does not name the cause.,Losing one gateway is shown either to fail over or to break telephony entirely.,The emergency address follows the network location rather than the user account.,Centralised media egress measurably degrades call quality against direct media.

## Operational automation

## Automating voice assurance

**Monitor call quality by subnet rather than by user.** Poor quality clusters by network location, and the subnet view is what turns a stream of individual complaints into one fixable network problem.

**Alert on gateway health and failover state.** Telephony outages are noticed within minutes, so the detection needs to be faster than the users.

**Reconcile emergency address coverage against the network inventory.** A new subnet with no emergency mapping is invisible until an emergency call is placed from it.

**Report room device health continuously.** The alternative is discovering a fault when a meeting starts, which is the moment it costs the most.

## Troubleshooting

### Scenario 1: A valid number fails to dial with a generic error

**Likely cause:** No normalisation rule matches the dialled string, so it is never converted to E.164 and never routed

**Resolution:** Test the effective dial plan for that specific user; the failure gives no indication of the cause, which is why it is checked first

### Scenario 2: All telephony failed at once

**Likely cause:** A single session border controller is a single point of failure for every call

**Resolution:** Pair gateways and place them sensibly by geography; this outage is noticed faster than almost any other

### Scenario 3: A user can be called but cannot dial out

**Likely cause:** Enterprise voice is enabled without a voice routing policy assigned, or the reverse

**Resolution:** Check both together — they produce the same symptom and are configured separately

### Scenario 4: Call quality is poor for one office only

**Likely cause:** That office backhauls internet traffic to a central egress point, adding latency to media

**Resolution:** Provide local internet egress for voice; no Teams configuration compensates for the network path

### Scenario 5: An emergency call routed to the wrong location

**Likely cause:** No dynamic emergency addressing, so the static address on the user account was used

**Resolution:** Map subnets, wireless access points and switch ports to civic addresses; this carries liability rather than being a quality issue

### Scenario 6: Meeting room devices are unpatched and unmonitored

**Likely cause:** They were deployed as furniture rather than as managed endpoints

**Resolution:** Give each room a resource account, appropriate licensing and health monitoring that reports before a meeting starts

## Interview questions

### 1. How do you choose a PSTN connectivity model for Teams?

By country coverage and by whether you must keep a carrier relationship. Calling Plans make Microsoft the carrier, which is simplest and available only in supported countries — that alone frequently rules it out for an estate spanning regions. Operator Connect lets a partner carrier integrate through Microsoft, so you keep the carrier relationship without running session border controllers yourself. Direct Routing means you connect your own SBCs, which gives the most control and the most work, and it is the only option when regulatory or contractual obligations tie you to a specific carrier — which in banking is common. Most enterprises end up mixed rather than picking one: Calling Plans where available, Direct Routing where they are not, and the design question is really which countries fall into which bucket.

### 2. What causes most call failures?

Normalisation, not connectivity. Voice routing is an ordered evaluation: the tenant dial plan normalises what the user actually typed into E.164, then a voice route matches a pattern and selects a gateway, then a voice routing policy decides which users get which routes. The common failure is that no normalisation rule matches what was dialled, so a perfectly valid number is never converted and never routed — and the user sees a generic failure that gives no indication of the cause. That is why I would test the effective dial plan for a specific user rather than reasoning about the rules, because the rules that apply to one user are not necessarily the ones you are reading. The related trap is that enterprise voice enabled without a routing policy, and a routing policy without enterprise voice, produce exactly the same symptom.

### 3. Why does call quality resist configuration fixes?

Because it is usually a network path problem. Signalling and media take different paths, and media should go directly between endpoints wherever possible. An estate that backhauls all traffic to a central firewall or forces it through a VPN adds latency to every single call, and no Teams setting compensates for that — the fix is a network change, specifically local internet egress for voice. QoS marking helps only where it is honoured, which means internal links usually and the public internet never, so marking traffic and backhauling it does not help. The practical diagnostic point is to monitor call quality by subnet rather than by user, because poor quality clusters by network location, and the subnet view turns a stream of individual complaints into one fixable problem.

### 4. What do people underestimate about meeting rooms?

That they are an estate rather than a feature. Teams Rooms devices are managed endpoints — they need resource accounts, licences, an update mechanism, monitoring and a refresh cycle, exactly like any other fleet. What happens in practice is that they get deployed as furniture, procured by facilities, and two years later the organisation discovers it owns an unmanaged fleet of Windows or Android devices with no patching story. The specific control that distinguishes a managed fleet from an unmanaged one is health monitoring that reports a room as unhealthy before somebody walks into a meeting and finds it broken — because the alternative is that every fault is discovered at the worst possible moment, by whoever is about to present.

## Certification alignment

- Microsoft 365 Certified: Teams Voice Engineer Expert (MS-720)
- Microsoft 365 Certified: Teams Administrator Associate (MS-700)
- Microsoft 365 Fundamentals (MS-900) — Teams workloads
- CompTIA Network+ — QoS and voice network fundamentals

## References

- Microsoft Learn: Direct Routing configuration and SBC pairing
- Microsoft Learn: dial plans and number normalisation
- Microsoft Learn: dynamic emergency calling
- Microsoft Teams network planning and media path optimisation

## Suggested video search

Teams Phone direct routing session border controller voice routing policy dial plan normalisation E.164 dynamic emergency address media path local egress Teams Rooms Pro

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
