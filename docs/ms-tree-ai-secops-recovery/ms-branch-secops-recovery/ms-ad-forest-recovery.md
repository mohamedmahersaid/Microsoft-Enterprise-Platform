---
id: 'ms-ad-forest-recovery'
title: 'Active Directory Forest Recovery and Domain Controller Rebuild'
level: 'Enterprise'
forest: 'Microsoft Ecosystem'
tree: 'AI-Assisted Security Operations and Directory Recovery'
branch: 'AI in the SOC and Forest Recovery'
---

# Active Directory Forest Recovery and Domain Controller Rebuild

**Level:** Enterprise
**Tree:** [AI-Assisted Security Operations and Directory Recovery](../README.md)
**Branch:** [AI in the SOC and Forest Recovery](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Active Directory Forest Recovery

Forest recovery is the procedure for when **the directory itself can no longer be trusted** — not when a domain controller fails. It is the most consequential recovery procedure in a Windows estate and the least rehearsed, because rehearsing it properly is genuinely disruptive.

## When it applies

A single failed DC is replaced by building a new one and letting replication populate it. That is routine.

Forest recovery applies when the problem has **replicated**: a compromised Domain Admin account, a ransomware event that reached Tier 0, a bad schema change, a mass deletion propagated everywhere. Restoring one DC from backup does not help, because the surviving DCs will replicate the damage straight back into it.

**Every DC must be assumed compromised.** That single assumption is what makes the procedure what it is.

## The shape of the procedure

1. **Isolate.** Disconnect the recovery environment from the network. This is not optional — anything reachable can re-infect.
2. **Restore one DC per domain** from a backup taken before the event, into isolation.
3. **Seize FSMO roles** onto that DC; the previous holders are not coming back.
4. **Clean up metadata** for every other DC, removing them from the directory as though they never existed.
5. **Raise the RID pool** to prevent duplicate SIDs being issued against principals created after the backup.
6. **Reset the krbtgt account twice**, with replication in between, to invalidate every existing Kerberos ticket including golden tickets.
7. **Reset all privileged credentials** and trust passwords.
8. **Rebuild every remaining DC from scratch.** Do not restore them and do not let them replicate in.
9. **Reconnect and verify** replication and authentication before returning service.

**The krbtgt double reset is the step most often done once.** Once is insufficient — the account keeps the previous password for backward compatibility, so a single reset leaves existing tickets valid.

## What makes this hard in practice

**The backup must predate the compromise**, and dwell time is routinely months. A 30-day retention against a 90-day dwell means there is no clean backup, which is a retention decision made long before the incident.

**System state backup is not a file copy.** Copying the NTDS folder does not produce a restorable DC.

**Recovery tooling usually depends on the thing that is broken.** The backup console authenticates against AD. The password vault authenticates against AD. Documentation lives on a SharePoint that authenticates against AD. A forest recovery plan stored inside the forest is not a plan.

**The procedure is long.** Realistically days, not hours, and every dependent system is down throughout. This is why the recovery time objective for AD is the ceiling on the RTO of everything else, whether or not anyone has written that down.

## Making it survivable

**Store the plan and credentials outside the forest** — printed, or in an isolated vault with its own authentication.

**Rehearse in an isolated lab** restored from real production backups. Not the whole thing quarterly, but enough of it that the first execution is not the first attempt.

**Reduce what has to be recovered.** Tiered administration, no permanent Domain Admins, and privileged access workstations are what prevent a compromise reaching Tier 0 at all — and forest recovery is the argument that justifies their cost.

## Architecture and flow

```mermaid
flowchart TD
    W["Forest recovery: the DIRECTORY cannot be trusted"] --> W1["Not when a domain controller fails"]
    W1 --> W2["Most consequential recovery in a Windows estate"]
    W2 --> W3["Least rehearsed - rehearsing properly is disruptive"]
    A["When it applies"] --> A1["One failed DC: build new, let replication populate. Routine."]
    A --> A2["Forest recovery: the problem has REPLICATED"]
    A2 --> A2a["Compromised Domain Admin · ransomware in Tier 0"]
    A2 --> A2b["Bad schema change · mass deletion propagated"]
    A2b --> A3["Restoring one DC does not help"]
    A3 --> A4["Survivors replicate the damage straight back"]
    A4 --> A5["EVERY DC must be assumed compromised"]
    A5 --> A6["That assumption is what makes the procedure what it is"]
    P["The procedure"] --> P1["1 ISOLATE - disconnect from the network. Not optional."]
    P1 --> P2["2 RESTORE one DC per domain from a pre-event backup"]
    P2 --> P3["3 SEIZE FSMO - previous holders are not coming back"]
    P3 --> P4["4 METADATA CLEANUP for every other DC"]
    P4 --> P5["5 RAISE RID POOL - prevent duplicate SIDs"]
    P5 --> P6["6 RESET KRBTGT TWICE, with replication between"]
    P6 --> P6a["Invalidates every ticket including golden tickets"]
    P6a --> P6b["MOST OFTEN DONE ONCE - and once is insufficient"]
    P6b --> P6c["The account keeps the previous password for compatibility"]
    P6 --> P7["7 RESET privileged credentials and trust passwords"]
    P7 --> P8["8 REBUILD every remaining DC from scratch"]
    P8 --> P8a["Do NOT restore them; do NOT let them replicate in"]
    P8 --> P9["9 RECONNECT and verify replication and authentication"]
    H["What makes it hard"] --> H1["Backup must PREDATE the compromise"]
    H1 --> H2["Dwell time is routinely months"]
    H2 --> H3["30-day retention vs 90-day dwell = no clean backup"]
    H3 --> H4["A retention decision made long before the incident"]
    H --> H5["System state backup is NOT a file copy"]
    H5 --> H6["Copying NTDS does not produce a restorable DC"]
    H --> H7["Recovery tooling depends on the broken thing"]
    H7 --> H8["Backup console · password vault · documentation"]
    H8 --> H9["All authenticate against AD"]
    H9 --> H10["A plan stored inside the forest is not a plan"]
    H --> H11["DAYS, not hours - everything dependent is down"]
    H11 --> H12["AD RTO is the CEILING on the RTO of everything else"]
    S["Making it survivable"] --> S1["Plan and credentials OUTSIDE the forest - printed or isolated vault"]
    S --> S2["Rehearse in an isolated lab from real production backups"]
    S2 --> S3["Enough that the first execution is not the first attempt"]
    S --> S4["REDUCE what must be recovered"]
    S4 --> S5["Tiered admin · no permanent Domain Admins · PAWs"]
    S5 --> S6["Forest recovery is the argument that justifies their cost"]
```

## Commands

### Command 1

Take a system state backup, which is what produces a restorable domain controller — a file copy of NTDS does not

```text
wbadmin start systemstatebackup -backupTarget:E: -quiet
```

### Command 2

Find replication failures, since replication is what propagates damage across every DC

```text
repadmin /showrepl * /csv | ConvertFrom-Csv | Where-Object { $_."Number of Failures" -gt 0 }
```

### Command 3

Identify current FSMO role holders before a recovery, because they will need seizing onto the restored DC

```text
netdom query fsmo
```

### Command 4

Seize an FSMO role onto the restored controller, since the previous holder is not returning

```text
ntdsutil "roles" "connections" "connect to server RESTOREDDC" "quit" "seize schema master" "quit" "quit"
```

### Command 5

Begin metadata cleanup to remove every other domain controller from the directory

```text
ntdsutil "metadata cleanup" "connections" "connect to server RESTOREDDC" "quit" "select operation target" "list domains" "quit" "quit" "quit"
```

### Command 6

Verify a restored controller is healthy and advertising before reconnecting anything to it

```text
dcdiag /test:dns /test:replications /test:advertising /v
```

### Command 7

Check when krbtgt was last reset — a single reset leaves existing Kerberos tickets valid

```text
Get-ADObject -Filter "name -like 'krbtgt*'" -Properties whenChanged, pwdLastSet | Select-Object Name, pwdLastSet, whenChanged
```

## Automation scripts

### check-forest-recovery-readiness.ps1

```powershell
# Checks whether a forest recovery is actually possible, rather than whether a plan exists.
#
# Forest recovery applies when the problem has REPLICATED - a compromised Domain Admin, a
# ransomware event that reached Tier 0, a mass deletion propagated everywhere. Restoring one
# DC does not help, because the survivors replicate the damage straight back. Every DC must
# be assumed compromised, and that single assumption is what makes the procedure what it is.
#
# The four things that decide whether it can succeed, none of which is the plan document:
#
#   1. A system state backup that PREDATES the compromise. Dwell time is routinely months,
#      so a 30-day retention against a 90-day dwell means there is no clean backup - and
#      that is a retention decision made long before the incident.
#   2. Backups that are system state, not a file copy of NTDS, which does not restore.
#   3. krbtgt reset history showing a DOUBLE reset. Once is insufficient: the account keeps
#      its previous password for backward compatibility, so a single reset leaves existing
#      tickets - including golden tickets - valid.
#   4. Recovery dependencies that live OUTSIDE the forest. The backup console, the password
#      vault and the documentation typically all authenticate against AD. A forest recovery
#      plan stored inside the forest is not a plan.

[CmdletBinding()]
param(
    [int]$AssumedDwellDays = 90,
    [string]$BackupTarget
)
$ErrorActionPreference = 'Stop'
Import-Module ActiveDirectory -ErrorAction Stop

$problems = New-Object System.Collections.Generic.List[string]

Write-Host 'FOREST RECOVERY READINESS'
Write-Host ''

# --- domain controllers and replication -----------------------------------------------
$dcs = Get-ADDomainController -Filter *
Write-Host ("Domain controllers: {0}" -f @($dcs).Count)
foreach ($dc in $dcs) { Write-Host ("  {0,-24} {1}" -f $dc.HostName, $dc.Site) }

$replFail = repadmin /showrepl * /csv 2>$null | ConvertFrom-Csv |
            Where-Object { [int]$_.'Number of Failures' -gt 0 }
if ($replFail) {
    Write-Host ''
    Write-Host ("  {0} replication failure(s) - damage propagates along these paths too" -f @($replFail).Count)
}

# --- krbtgt reset history --------------------------------------------------------------
Write-Host ''
Write-Host 'KRBTGT'
$krbtgt = Get-ADUser -Filter "sAMAccountName -eq 'krbtgt'" -Properties pwdLastSet, whenChanged
if ($krbtgt) {
    $last = [datetime]::FromFileTime($krbtgt.pwdLastSet)
    $age = (New-TimeSpan -Start $last -End (Get-Date)).Days
    Write-Host ("  password last set {0:yyyy-MM-dd} ({1} days ago)" -f $last, $age)
    if ($age -gt 180) {
        $problems.Add("krbtgt has not been reset in $age days")
    }
    Write-Host '  NOTE: this shows the LAST reset only. It cannot prove a double reset was'
    Write-Host '  performed. Once is insufficient - the account retains its previous password'
    Write-Host '  for backward compatibility, so a single reset leaves existing Kerberos'
    Write-Host '  tickets valid, golden tickets included. Two resets, with replication'
    Write-Host '  completed in between, is the requirement.'
}

# --- backups ---------------------------------------------------------------------------
Write-Host ''
Write-Host 'BACKUPS'
$oldestUsable = (Get-Date).AddDays(-$AssumedDwellDays)
$found = $false
foreach ($dc in $dcs) {
    try {
        $vs = Invoke-Command -ComputerName $dc.HostName -ScriptBlock {
            (Get-WBSummary -ErrorAction Stop)
        } -ErrorAction Stop
        $found = $true
        $ok = $vs.LastSuccessfulBackupTime -le $oldestUsable
        Write-Host ("  {0,-24} last successful {1:yyyy-MM-dd}" -f $dc.HostName, $vs.LastSuccessfulBackupTime)
        if (-not $ok) {
            $problems.Add(("{0}: no backup older than the {1}-day assumed dwell window" -f $dc.HostName, $AssumedDwellDays))
        }
    }
    catch {
        Write-Host ("  {0,-24} backup state unreadable" -f $dc.HostName)
    }
}
if (-not $found) {
    $problems.Add('No system state backup state could be read from any DC')
}
Write-Host ''
Write-Host ("  Retention must exceed assumed dwell time ({0} days). A backup taken after the" -f $AssumedDwellDays)
Write-Host '  compromise restores the compromise. Confirm these are SYSTEM STATE backups -'
Write-Host '  copying the NTDS folder does not produce a restorable domain controller.'

# --- out-of-forest dependencies ---------------------------------------------------------
Write-Host ''
Write-Host 'RECOVERY DEPENDENCIES - answer these manually, they cannot be scripted:'
Write-Host '  [ ] Is the recovery plan readable without authenticating to this forest?'
Write-Host '  [ ] Are break-glass credentials held outside it - printed, or in an isolated'
Write-Host '      vault with independent authentication?'
Write-Host '  [ ] Does the backup console authenticate against this forest?'
Write-Host '  [ ] Has the procedure been rehearsed in an ISOLATED lab from real production'
Write-Host '      backups, so the first execution is not the first attempt?'
Write-Host ''
Write-Host '  Recovery realistically takes DAYS, not hours, with every dependent system down'
Write-Host '  throughout. That makes the AD recovery time objective the ceiling on the RTO of'
Write-Host '  everything else in the estate, whether or not anyone has written that down.'

if ($problems.Count) {
    Write-Host ''
    Write-Host ("BLOCKING FINDINGS: {0}" -f $problems.Count)
    foreach ($p in $problems) { Write-Host "  - $p" }
    exit 1
}

Write-Host ''
Write-Host 'No blocking findings from the scriptable checks. The manual checklist above still'
Write-Host 'decides whether this is survivable.'
exit 0
```

## Lab

**Objective:** Rehearse a forest recovery in isolation from real production backups and demonstrate why the single krbtgt reset is insufficient.

### Steps

1. Take a system state backup of a domain controller and confirm it is not merely a file copy.
2. Build an isolated network with no route to production.
3. Restore one domain controller per domain into that isolation.
4. Seize every FSMO role onto the restored controller.
5. Perform metadata cleanup for the remaining controllers.
6. Raise the RID pool and explain what duplicate SIDs would otherwise cause.
7. Reset krbtgt once and confirm that a previously issued ticket still authenticates.
8. Reset krbtgt a second time after replication and confirm the ticket is now rejected.
9. Build a second domain controller from scratch rather than restoring it, and let it replicate from the restored one.
10. Verify replication and authentication before declaring the rehearsal complete, and record the elapsed time.

### Validation

A previously issued ticket survives the first krbtgt reset and fails after the second.,The rehearsal runs entirely without network reachability to production.,The additional controller is rebuilt rather than restored and replicates cleanly.,Total elapsed time is recorded and compared against the stated recovery time objective for AD.

## Operational automation

## Automating forest recovery readiness

**Verify system state backup age against assumed dwell time, not against a retention policy.** A retention window shorter than the dwell time means there is no clean backup, and that is a decision made months before the incident that discovers it.

**Track krbtgt reset history and alert on age.** No script can prove a double reset happened, so this is a prompt for a human check rather than an assurance — and the single reset is the step most often performed.

**Test recovery dependencies for circularity automatically where possible.** A backup console, password vault or documentation platform that authenticates against the forest is a dependency the recovery cannot use, and this is discoverable before an incident.

**Schedule isolated rehearsal and treat a missed one as a finding.** The value is not the rehearsal itself but ensuring the first execution is not the first attempt, and a plan that has never been run is an assumption.

## Troubleshooting

### Scenario 1: A restored domain controller reintroduced the original damage

**Likely cause:** Surviving controllers replicated the compromised state back into the restored one

**Resolution:** Isolate the recovery environment from the network before restoring, and rebuild every remaining controller from scratch rather than letting them replicate in

### Scenario 2: Attackers retained access after a recovery

**Likely cause:** krbtgt was reset only once, and the account retains its previous password for backward compatibility so existing tickets stayed valid

**Resolution:** Reset krbtgt twice with replication completed between the resets, which is what actually invalidates golden tickets

### Scenario 3: No usable backup existed at the time of the incident

**Likely cause:** Retention was shorter than the attacker dwell time, so every retained backup postdates the compromise

**Resolution:** Set retention against assumed dwell time rather than against operational convenience; this is a decision that has to be made long before it is tested

### Scenario 4: A restore from a copied NTDS folder would not produce a working controller

**Likely cause:** System state backup captures registry, SYSVOL and directory database consistently, and a file copy does not

**Resolution:** Use system state backup and verify a restore rather than assuming file-level backup covers a domain controller

### Scenario 5: The recovery team could not read the recovery plan

**Likely cause:** The plan lived on a platform that authenticates against the forest being recovered

**Resolution:** Store the plan and break-glass credentials outside the forest — printed or in an isolated vault with independent authentication

### Scenario 6: Duplicate SIDs appeared after recovery

**Likely cause:** The RID pool was not raised, so the restored controller issued identifiers already allocated to principals created after the backup

**Resolution:** Raise the RID pool as part of the restore sequence, before the directory begins issuing new principals

## Interview questions

### 1. When does forest recovery apply rather than restoring a DC?

When the problem has replicated. A single failed domain controller is routine — you build a new one and let replication populate it. Forest recovery is for when the directory itself can no longer be trusted: a compromised Domain Admin account, ransomware that reached Tier 0, a bad schema change, a mass deletion propagated everywhere. In those cases restoring one controller from backup actively does not help, because the surviving controllers will replicate the damage straight back into it. So the defining assumption of the procedure is that every domain controller is compromised, and everything else follows from that — the isolation, the rebuild-rather-than-restore of the remaining controllers, the metadata cleanup that removes them from the directory as though they never existed.

### 2. Why is krbtgt reset twice?

Because the account retains its previous password for backward compatibility, so a single reset leaves tickets issued under the old key still valid. That includes golden tickets, which is precisely what you are trying to invalidate. Two resets, with replication completed between them, pushes the old key out entirely. It is the step most often performed once, partly because a single reset feels like it should be sufficient and partly because doing it twice with replication in between takes longer and is easy to shortcut under pressure. The consequence of getting it wrong is severe and silent: the recovery appears to have succeeded and the attacker retains access. I would rehearse specifically this — issue a ticket, reset once, show it still authenticates, reset again, show it fails — because seeing that is more convincing than reading it.

### 3. What usually makes forest recovery fail?

Two things, and neither is the technical procedure. The first is backup age. Attacker dwell time is routinely months, so a thirty-day retention against a ninety-day dwell means every backup you hold postdates the compromise and restoring any of them restores the compromise. That is a retention decision made long before the incident that discovers it. The second is dependency circularity: the backup console authenticates against AD, the password vault authenticates against AD, and the documentation lives on a SharePoint that authenticates against AD. A forest recovery plan stored inside the forest is not a plan. So the plan and the break-glass credentials need to be outside — printed, or in an isolated vault with its own authentication — and that is checkable today rather than during an incident.

### 4. How would you make an estate more survivable?

Reduce what has to be recovered, then make the recovery rehearsed. Reducing it means tiered administration, no permanent Domain Admin membership, and privileged access workstations — the controls that prevent a compromise reaching Tier 0 in the first place. Those are usually a hard sell on their own, and forest recovery is the argument that justifies their cost: the alternative is a multi-day outage of everything that authenticates. On rehearsal, I would not attempt the whole procedure quarterly — it is genuinely disruptive and that is why nobody does it. I would rehearse in an isolated lab restored from real production backups, often enough that the first execution is not the first attempt. And I would make sure the elapsed time is recorded, because the AD recovery time objective is effectively the ceiling on the RTO of every other system in the estate, and most organisations have never written that down.

## Certification alignment

- Windows Server Hybrid Administrator (AZ-800/AZ-801) — AD DS backup and recovery
- Microsoft Certified: Identity and Access Administrator (SC-300)
- Microsoft Cybersecurity Architect Expert (SC-100) — recovery and resilience design
- ISACA CISA — business continuity and disaster recovery controls

## References

- Microsoft Learn: AD Forest Recovery guide
- Microsoft: Securing privileged access and the tiered administration model
- Microsoft Learn: Reset the krbtgt account password
- Microsoft: Active Directory system state backup and restore

## Suggested video search

Active Directory forest recovery krbtgt reset twice FSMO seize metadata cleanup RID pool system state backup isolated rehearsal

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
