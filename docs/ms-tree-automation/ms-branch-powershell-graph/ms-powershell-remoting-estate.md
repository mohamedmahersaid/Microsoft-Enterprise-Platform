---
id: 'ms-powershell-remoting-estate'
title: 'PowerShell Remoting, Sessions and Windows Server Estate Inventory Reporting'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Estate Automation: PowerShell, Graph and Configuration'
branch: 'PowerShell and Microsoft Graph'
---

# PowerShell Remoting, Sessions and Windows Server Estate Inventory Reporting

**Level:** Advanced
**Tree:** [Microsoft Estate Automation: PowerShell, Graph and Configuration](../README.md)
**Branch:** [PowerShell and Microsoft Graph](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# PowerShell Remoting, Sessions and Windows Server Estate Inventory Reporting

Every Windows estate reaches a size where the question stops being *how do I configure this server* and becomes *what is actually out there*. PowerShell remoting is the mechanism, and the difference between a script that works on three machines and one that works on three thousand is entirely in how sessions, errors and output are handled.

## The transport, and why it matters which one

**WinRM** is the classic transport, running over HTTP on 5985 or HTTPS on 5986. It is Kerberos-authenticated inside a domain, which is why remoting to a domain-joined server usually works with no configuration and remoting to a workgroup machine usually does not — the latter needs an explicit TrustedHosts entry or HTTPS with a certificate.

**PowerShell over SSH** is the cross-platform alternative, and it is the right choice for a mixed Windows and Linux estate because it uses one credential model and one firewall rule.

The distinction that causes the most confusion is the **second hop**. A remote session cannot use your credentials to authenticate onward to a third machine, because Kerberos does not delegate by default. Reading a file share from inside a remote session fails with an access denied that looks like a permissions bug and is not. The fixes are **CredSSP** (which forwards the credential and is genuinely risky, because the target holds a reusable copy), **resource-based constrained delegation** (safer and per-resource), or restructuring so the second hop never happens.

## Sessions are the difference between minutes and hours

A naive inventory script opens a connection per command per server. **New-PSSession** creates a persistent session reused across many commands, and **Invoke-Command** with an array of ComputerNames **fans out in parallel** with a default throttle of 32.

At estate scale three properties decide whether the script is usable:

- **ErrorAction and per-host error capture.** One unreachable server must not terminate the run, and you need to know *which* hosts failed rather than that some did.
- **Objects, not text.** Remoting returns deserialised objects, so downstream filtering, grouping and export work without parsing.
- **Throttle and timeout.** The default throttle is often too high for a WAN link and too low for a datacentre.

## What deserialisation actually costs you

Objects returned from a remote session are **deserialised copies**, not live objects. They carry properties and lose methods. Calling a method on a returned object throws, and the error is unhelpful. If you need behaviour, run it remotely and return the result; if you need data, return the data.

## Just Enough Administration is the control that makes this safe

**JEA** constrains a remoting endpoint to a defined set of commands under a virtual account, so a helpdesk operator can restart a specific service without holding administrator rights on the box. That converts remoting from a privileged-access risk into a delegation mechanism, and it is the single most valuable thing to add once remoting is working.

## Architecture and flow

```mermaid
flowchart TD
    T["Transport"] --> T1["WinRM - HTTP 5985 / HTTPS 5986"]
    T1 --> T2["Kerberos inside a domain: usually just works"]
    T1 --> T3["Workgroup: needs TrustedHosts or HTTPS + certificate"]
    T --> T4["PowerShell over SSH - right choice for mixed Windows + Linux"]
    H{"The SECOND HOP"} --> H1["Remote session cannot authenticate onward to a third machine"]
    H1 --> H2["Kerberos does not delegate by default"]
    H2 --> H3["File share access inside a session fails: looks like permissions, is not"]
    H3 --> F1["CredSSP - forwards credential; target holds a REUSABLE copy = risky"]
    H3 --> F2["Resource-based constrained delegation - safer, per-resource"]
    H3 --> F3["Restructure so the second hop never happens"]
    S["Sessions at scale"] --> S1["New-PSSession - persistent, reused across commands"]
    S --> S2["Invoke-Command with -ComputerName array - fans out, throttle 32"]
    S --> S3["Per-host error capture: WHICH hosts failed, not that some did"]
    S --> S4["Objects not text - filter, group, export without parsing"]
    D["Deserialisation cost"] --> D1["Returned objects are COPIES: properties kept, METHODS LOST"]
    D1 --> D2["Need behaviour? run it remotely. Need data? return data."]
    J["JEA - Just Enough Administration"] --> J1["Endpoint constrained to defined commands, virtual account"]
    J1 --> J2["Helpdesk restarts a service without admin rights on the box"]
    J2 --> J3["Turns remoting from a privileged-access risk into DELEGATION"]
```

## Commands

### Command 1

Enable WinRM and the default session configuration on a target server

```text
Enable-PSRemoting -Force -SkipNetworkProfileCheck
```

### Command 2

Confirm the remoting endpoint answers before blaming the script — this isolates transport from logic

```text
Test-WSMan -ComputerName srv-app-01 -Authentication Default
```

### Command 3

Open persistent sessions across an estate, capturing unreachable hosts in a variable rather than losing them

```text
$s = New-PSSession -ComputerName (Get-Content servers.txt) -ThrottleLimit 64 -ErrorAction SilentlyContinue -ErrorVariable failed
```

### Command 4

Fan a query across every open session and return objects rather than text

```text
Invoke-Command -Session $s -ScriptBlock { Get-CimInstance Win32_OperatingSystem | Select-Object CSName,Caption,Version,LastBootUpTime }
```

### Command 5

Demonstrate that PSComputerName is attached automatically, which is what makes per-host attribution possible

```text
Invoke-Command -Session $s -ScriptBlock { Get-Service } | Group-Object PSComputerName | Select-Object Name,Count
```

### Command 6

Register a JEA endpoint so delegated operators run a fixed command set under a virtual account

```text
Register-PSSessionConfiguration -Name JEA-Helpdesk -Path .\JEA-Helpdesk.pssc -Force
```

### Command 7

Audit which session configurations exist and who may connect to each

```text
Get-PSSessionConfiguration | Select-Object Name,Permission
```

### Command 8

Close sessions explicitly — leaked sessions hold memory on every target in the estate

```text
Get-PSSession | Remove-PSSession
```

## Automation scripts

### Get-EstateInventory.ps1

```powershell
# Estate inventory that survives contact with a real estate: unreachable hosts
# are RECORDED rather than fatal, output is objects, and the summary states
# coverage - because an inventory that silently covers 80% of the estate is
# worse than one that admits it.
[CmdletBinding()]
param(
    [Parameter(Mandatory)][string]$ComputerListPath,
    [string]$OutFile = 'estate-inventory.csv',
    [int]$ThrottleLimit = 64,
    [pscredential]$Credential
)
$ErrorActionPreference = 'Stop'

if (-not (Test-Path $ComputerListPath)) {
    Write-Error "Computer list not found: $ComputerListPath"; exit 1
}
$computers = Get-Content $ComputerListPath | Where-Object { $_ -and -not $_.StartsWith('#') }
if (-not $computers) { Write-Error 'Computer list is empty.'; exit 1 }

Write-Host ("Targets: {0}" -f $computers.Count)

$sessionArgs = @{
    ComputerName  = $computers
    ThrottleLimit = $ThrottleLimit
    ErrorAction   = 'SilentlyContinue'
    ErrorVariable = 'sessionErrors'
}
if ($Credential) { $sessionArgs.Credential = $Credential }

$sessions = New-PSSession @sessionArgs
$unreachable = @($sessionErrors | ForEach-Object { $_.TargetObject } | Where-Object { $_ })

Write-Host ("Connected  : {0}" -f @($sessions).Count)
Write-Host ("Unreachable: {0}" -f $unreachable.Count)

if (-not $sessions) { Write-Error 'No sessions established - check WinRM and firewall.'; exit 1 }

try {
    $data = Invoke-Command -Session $sessions -ScriptBlock {
        $os   = Get-CimInstance Win32_OperatingSystem
        $cs   = Get-CimInstance Win32_ComputerSystem
        $disk = Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3"
        [pscustomobject]@{
            Name        = $env:COMPUTERNAME
            OS          = $os.Caption
            Build       = $os.BuildNumber
            LastBoot    = $os.LastBootUpTime
            UptimeDays  = [math]::Round(((Get-Date) - $os.LastBootUpTime).TotalDays, 1)
            Manufacturer= $cs.Manufacturer
            Model       = $cs.Model
            CPUs        = $cs.NumberOfLogicalProcessors
            MemoryGB    = [math]::Round($cs.TotalPhysicalMemory / 1GB, 1)
            LowDisk     = [bool](@($disk | Where-Object { $_.Size -gt 0 -and ($_.FreeSpace / $_.Size) -lt 0.10 }).Count)
            PendingReboot = (Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending')
        }
    }

    $data | Select-Object * -ExcludeProperty RunspaceId, PSShowComputerName |
        Export-Csv -Path $OutFile -NoTypeInformation

    $pct = [math]::Round((@($data).Count / $computers.Count) * 100, 1)
    Write-Host ''
    Write-Host ("Inventoried {0}/{1} hosts ({2}%) -> {3}" -f @($data).Count, $computers.Count, $pct, $OutFile)

    $stale = @($data | Where-Object { $_.UptimeDays -gt 90 })
    if ($stale) { Write-Warning ("{0} host(s) up more than 90 days - patch compliance is unlikely." -f $stale.Count) }
    $reboot = @($data | Where-Object { $_.PendingReboot })
    if ($reboot) { Write-Warning ("{0} host(s) have a pending reboot." -f $reboot.Count) }

    if ($unreachable.Count) {
        Write-Host ''
        Write-Host 'UNREACHABLE (these are the ones that matter - an unknown host is not a compliant host):'
        $unreachable | Select-Object -First 20 | ForEach-Object { Write-Host "  - $_" }
        $unreachable | Set-Content 'estate-unreachable.txt'
        exit 1
    }
}
finally {
    $sessions | Remove-PSSession -ErrorAction SilentlyContinue
}
```

## Lab

**Objective:** Build an estate inventory that fans out across multiple hosts, reproduce the second-hop failure deliberately, and constrain a remoting endpoint with JEA so a non-admin can perform exactly one privileged action.

### Steps

1. Enable remoting on two or more Windows servers and confirm the endpoint answers with Test-WSMan before running any script.
2. Open persistent sessions to all of them and run a single Invoke-Command that returns an object per host.
3. Confirm PSComputerName is attached to each returned object without you adding it.
4. Include an unreachable hostname in the list and confirm the run completes while recording which host failed.
5. From inside a remote session, attempt to read a file share on a third machine and observe the access denied.
6. Explain the failure as the second hop rather than as a permissions problem, then resolve it with resource-based constrained delegation.
7. Attempt to call a method on an object returned from a session and observe that it fails because the object is deserialised.
8. Create a JEA session configuration exposing only Restart-Service for one named service, register it, and connect as a non-administrator.
9. Confirm the JEA user can restart that service and cannot run anything else.

### Validation

The inventory returns one object per reachable host with automatic per-host attribution, and unreachable hosts are listed rather than silently dropped.,The second-hop failure is reproduced and then resolved by delegation rather than by granting broader rights.,Calling a method on a returned object fails, demonstrating deserialisation.,The JEA user restarts the permitted service and is refused every other command, while holding no administrator rights on the target.

## Operational automation

## Automating estate-wide operations

**Report coverage alongside every result.** An inventory that reached 80 percent of the estate and does not say so is worse than no inventory, because the missing 20 percent is exactly where unmanaged hosts live. Emit reached, unreachable and percentage on every run.

**Prefer JEA endpoints to broad administrative remoting.** Once remoting works, the security question becomes who can run what, and a constrained endpoint under a virtual account answers it far better than an RBAC group holding local administrator.

**Avoid CredSSP; solve the second hop structurally.** Resource-based constrained delegation is per-resource and does not hand a reusable credential to the target. Where neither is available, restructure so the remote session returns data and the calling host does the onward work.

**Schedule the inventory and diff it.** A point-in-time inventory answers what exists; a diff answers what changed, which is the question that precedes most incidents.

## Troubleshooting

### Scenario 1: Remoting works to domain servers but fails to a workgroup machine

**Likely cause:** Kerberos is unavailable outside the domain, so the client cannot authenticate the target

**Resolution:** Add the host to TrustedHosts for NTLM, or configure HTTPS on 5986 with a certificate the client trusts — the second is the correct answer for anything persistent

### Scenario 2: A script fails with access denied when reading a network share from inside a remote session

**Likely cause:** The second hop: credentials are not delegated onward from the remote session by default

**Resolution:** Configure resource-based constrained delegation for the specific resource, or restructure so the remote session returns data and the onward access happens locally; avoid CredSSP, which leaves a reusable credential on the target

### Scenario 3: Calling a method on an object returned from Invoke-Command throws

**Likely cause:** Remoting returns deserialised property bags, not live objects — methods do not survive serialisation

**Resolution:** Perform the behaviour inside the remote scriptblock and return the result, and treat returned objects strictly as data

### Scenario 4: One unreachable server aborts the entire estate run

**Likely cause:** Default error action is terminating for session creation, so the first failure stops everything

**Resolution:** Use -ErrorAction SilentlyContinue with -ErrorVariable to capture unreachable hosts, then report them explicitly as a separate outcome rather than as noise

### Scenario 5: A large fan-out is far slower than expected or exhausts memory on the client

**Likely cause:** ThrottleLimit is unsuited to the link, or sessions are never removed and accumulate

**Resolution:** Tune ThrottleLimit to the network path rather than accepting the default of 32, and always Remove-PSSession in a finally block

### Scenario 6: A helpdesk team needs to restart a service and was granted local administrator

**Likely cause:** Remoting was treated as all-or-nothing rather than as a delegation surface

**Resolution:** Build a JEA session configuration exposing only the required commands under a virtual account, and remove the administrative grant

## Interview questions

### 1. What is the second hop and why does it surprise people?

It is the rule that credentials used to establish a remote session are not delegated onward from that session to a third machine, because Kerberos does not delegate by default. It surprises people because the symptom is an access denied when reading a file share from inside a session, which reads as a permissions problem on the share — so the investigation goes to the wrong place entirely and often ends with someone over-granting rights that were never the issue. There are three resolutions and they are not equal. CredSSP forwards the credential and is genuinely risky, because the target then holds a reusable copy that an attacker on that host can take. Resource-based constrained delegation is per-resource and much safer. And frequently the best answer is structural: have the remote session return data and do the onward access from the calling host, so the second hop never occurs.

### 2. What changes when a remoting script goes from three servers to three thousand?

Three things that were invisible at small scale become the whole problem. Error handling: with three servers you notice a failure, with three thousand a terminating error on the first unreachable host stops everything, so session creation needs SilentlyContinue with an ErrorVariable and unreachable hosts have to be reported as a distinct outcome rather than lost. Session reuse: opening a connection per command per host is fine for three and unusable for three thousand, so persistent sessions and a tuned ThrottleLimit matter, as does removing sessions in a finally block since leaked sessions consume memory on every target. And coverage reporting: an inventory that reached 80 percent of the estate and does not say so is worse than none, because the unreached 20 percent is precisely where unmanaged and non-compliant hosts live.

### 3. Why do objects returned from a remote session behave differently?

Because they are deserialised copies rather than live objects. Serialisation preserves properties and discards methods, so an object that looked like a full service or process object locally comes back as a property bag with the same shape and none of the behaviour — and calling a method on it throws an error that does not obviously explain why. The practical rule is to decide what you actually need: if you need behaviour, run it inside the remote scriptblock and return the result; if you need data, return the data and treat it strictly as data. The upside is worth stating too, because it is the main reason remoting is pleasant to work with: what comes back is still structured objects with PSComputerName attached automatically, so grouping, filtering and exporting per host all work without parsing any text.

### 4. What is JEA and why is it the natural next step after remoting works?

Just Enough Administration constrains a remoting endpoint to a defined set of commands executed under a virtual account, so a connecting user runs exactly those commands and holds no standing privilege on the target. It matters because the moment remoting works, the real question stops being connectivity and becomes authorisation: the common outcome otherwise is that a helpdesk team needing to restart one service is granted local administrator, which is a large standing privilege for a tiny need. JEA converts remoting from a privileged-access risk into a delegation mechanism — the operator gets the one capability, the audit log attributes it to them, and nobody holds admin rights that an attacker could reuse. It is also cheap to add incrementally, one endpoint per genuine delegation need, rather than requiring an estate-wide redesign.

## Certification alignment

- AZ-800 — Administering Windows Server Hybrid Core Infrastructure
- AZ-801 — Configuring Windows Server Hybrid Advanced Services
- MS-102 — Microsoft 365 Administrator
- SC-300 — Microsoft Identity and Access Administrator

## References

- Microsoft Learn: about_Remote_Requirements and PowerShell remoting over WinRM
- Microsoft Learn: Just Enough Administration (JEA) session configurations
- Microsoft Learn: about_Remote_Troubleshooting — the second hop problem
- Microsoft Learn: PowerShell remoting over SSH

## Suggested video search

PowerShell remoting WinRM PSSession Invoke-Command second hop CredSSP JEA Just Enough Administration tutorial

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
