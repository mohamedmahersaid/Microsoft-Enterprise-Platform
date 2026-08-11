---
id: 'ms-fileserver-sharepoint-migration'
title: 'Windows File Server to SharePoint Online and OneDrive Migration'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Estate Modernisation and End-of-Support'
branch: 'Workload Modernisation and Decommissioning'
---

# Windows File Server to SharePoint Online and OneDrive Migration

**Level:** Advanced
**Tree:** [Microsoft Estate Modernisation and End-of-Support](../README.md)
**Branch:** [Workload Modernisation and Decommissioning](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Windows File Server to SharePoint Online and OneDrive Migration

This is the migration most often planned as a data move and most often derailed by everything that is not data. The bytes are the easy part; **permissions, path lengths, unowned content and the applications that read from a UNC path** are what determine whether it lands.

## Choose the destination by access pattern, not by volume

**OneDrive** is individual work — a user's own files, synchronised to their devices, with sharing by exception.

**SharePoint document libraries** are team and departmental content, where the sharing model is the point and structure is shared.

**Azure Files** is the destination for anything that genuinely needs an **SMB path** — an application with a hardcoded UNC, a scanner writing to a share, a batch job. Moving that class of content into SharePoint breaks it, and this is the single most common scoping mistake.

The triage question is therefore not *how big is this share* but *what reads from it*. A 50 GB share that three applications write to is far harder than a 5 TB share of documents nobody but people open.

## The constraints that actually bite

**Path length.** SharePoint enforces a URL length limit, and deep file-server hierarchies routinely exceed it once the site and library path is prepended. Discovery has to measure the resulting path, not the source path.

**Unsupported characters and names.** Certain characters and reserved names fail, and they cluster in old content nobody has opened in years.

**Permissions.** NTFS ACLs are per-folder and inheritance-based and do not map cleanly to SharePoint's site, library and item permissions. Attempting a faithful ACL translation produces unmaintainable per-item permissions; the correct move is almost always to **redesign around groups at library level** and accept that some granularity is deliberately lost.

**Open files and churn.** A live share changes during migration, which is why the pattern is a bulk pass followed by delta passes and a final cutover with the source made read-only.

## The content nobody owns

Every file server has a large share whose owner left years ago. Migrating it moves the problem; deleting it is refused; and the default outcome is that it is migrated untouched and becomes SharePoint's problem instead. The workable approach is to **use last-accessed data to propose an archive tier**, require a named owner for anything migrating to an active library, and treat unowned content as a decision rather than a data set.

## What improves and what regresses

Genuinely better: access from anywhere without VPN, versioning by default, co-authoring, and sensitivity labelling with DLP that a file server cannot do.

Honestly worse or different: no drive letter unless mapped through sync, sync client behaviour on very large libraries, and performance characteristics for applications that expected local-network file semantics. Saying that up front is what keeps the programme credible when the first complaint arrives.

## Architecture and flow

```mermaid
flowchart TD
    P["Planned as a data move; derailed by everything that is not data"] --> P1["Permissions · path lengths · unowned content · UNC-bound apps"]
    D{"Destination by ACCESS PATTERN, not volume"} --> D1["OneDrive - individual work, sharing by exception"]
    D --> D2["SharePoint libraries - team content, sharing IS the point"]
    D --> D3["Azure Files - anything needing a real SMB path"]
    D3 --> D4["Hardcoded UNC · scanner writing to a share · batch job"]
    D4 --> D5["Putting these in SharePoint BREAKS them - commonest scoping mistake"]
    Q["Triage question"] --> Q1["Not 'how big is this share'"]
    Q --> Q2["But 'WHAT READS FROM IT'"]
    Q2 --> Q3["50GB with 3 apps writing >> 5TB of documents"]
    C["Constraints that bite"] --> C1["PATH LENGTH - measure the RESULTING url, not the source path"]
    C --> C2["Unsupported characters - cluster in old unopened content"]
    C --> C3["PERMISSIONS - NTFS ACLs do not map to site/library/item"]
    C3 --> C4["Faithful translation = unmaintainable per-item permissions"]
    C4 --> C5["Redesign around GROUPS at library level; accept lost granularity"]
    C --> C6["Open files and churn -> bulk pass, deltas, source read-only at cutover"]
    U["Content nobody owns"] --> U1["Owner left years ago"]
    U1 --> U2["Default outcome: migrated untouched, now SharePoint's problem"]
    U2 --> U3["Use last-accessed to propose archive; require a named owner for active libraries"]
    R{"Be straight about the trade"} --> R1["BETTER: no VPN · versioning · co-authoring · labels + DLP"]
    R --> R2["WORSE/DIFFERENT: no drive letter · sync on huge libraries · app file semantics"]
```

## Commands

### Command 1

Baseline volume and file count, which sizes the transfer but not the difficulty

```text
Get-ChildItem \\fileserver\share -Recurse -File | Measure-Object -Property Length -Sum
```

### Command 2

Find paths that will exceed the SharePoint URL limit once the destination prefix is added

```text
Get-ChildItem \\fileserver\share -Recurse -File | Where-Object { $_.FullName.Length -gt 200 } | Select-Object FullName,@{n='Len';e={$_.FullName.Length}}
```

### Command 3

Quantify content untouched for years — this is the archive candidate set, and it is usually most of the share

```text
Get-ChildItem \\fileserver\share -Recurse -File | Where-Object { $_.LastAccessTime -lt (Get-Date).AddYears(-3) } | Measure-Object
```

### Command 4

Profile who actually has access before attempting any permission design

```text
Get-Acl \\fileserver\share\dept | Select-Object -ExpandProperty Access | Group-Object IdentityReference | Sort-Object Count -Descending
```

### Command 5

Identify which machines hold files open — servers appearing here are applications, not users, and change the destination decision

```text
Get-SmbOpenFile | Group-Object ClientComputerName | Sort-Object Count -Descending | Select-Object -First 20
```

### Command 6

Enumerate shares including hidden and administrative ones that discovery by folder walk would miss

```text
Get-SmbShare | Select-Object Name,Path,Description
```

### Command 7

Review destination sites and quota before moving content into them

```text
Connect-SPOService -Url https://contoso-admin.sharepoint.com; Get-SPOSite -Limit All | Select-Object Url,StorageQuota,StorageUsageCurrent
```

### Command 8

Queue a migration task using the SharePoint Migration API for bulk transfer with delta support

```text
Add-SPOMigrationTask -FileContainerUri <source> -TargetWebUrl <target> -TargetDocumentLibraryPath "Shared Documents"
```

## Automation scripts

### Test-FileShareMigrationReadiness.ps1

```powershell
# Reports the four things that actually decide whether a file share migration
# lands, none of which is the byte count: resulting path length, blocked names,
# application consumers holding files open, and content with no recent access.
[CmdletBinding()]
param(
    [Parameter(Mandatory)][string]$SharePath,
    [string]$TargetPrefix = 'https://contoso.sharepoint.com/sites/dept/Shared Documents',
    [int]$UrlLimit = 400,
    [int]$StaleYears = 3,
    [string]$OutFile = 'migration-readiness.csv'
)
$ErrorActionPreference = 'Stop'

if (-not (Test-Path $SharePath)) { Write-Error "Share not reachable: $SharePath"; exit 1 }

Write-Host "Scanning $SharePath ..."
$files = Get-ChildItem -Path $SharePath -Recurse -File -ErrorAction SilentlyContinue
if (-not $files) { Write-Warning 'No files found.'; return }

$totalGB = [math]::Round((($files | Measure-Object Length -Sum).Sum / 1GB), 2)
Write-Host ("Files: {0}   Size: {1} GB" -f $files.Count, $totalGB)

$prefixLen = $TargetPrefix.Length
$rootLen   = $SharePath.TrimEnd('\').Length
$blockedChars = '["*:<>?/\\|]'
$reserved = @('CON','PRN','AUX','NUL','COM1','LPT1','_vti_','desktop.ini')

$issues = New-Object System.Collections.Generic.List[object]
$staleCount = 0

foreach ($f in $files) {
    $relative = $f.FullName.Substring($rootLen)
    $resulting = $prefixLen + $relative.Length

    if ($resulting -gt $UrlLimit) {
        $issues.Add([pscustomobject]@{ Issue='PATH TOO LONG'; Detail="$resulting chars"; Path=$f.FullName })
    }
    if ($f.Name -match $blockedChars) {
        $issues.Add([pscustomobject]@{ Issue='BLOCKED CHARACTER'; Detail=$f.Name; Path=$f.FullName })
    }
    foreach ($r in $reserved) {
        if ($f.Name -like "*$r*") {
            $issues.Add([pscustomobject]@{ Issue='RESERVED NAME'; Detail=$r; Path=$f.FullName }); break
        }
    }
    if ($f.LastAccessTime -lt (Get-Date).AddYears(-$StaleYears)) { $staleCount++ }
}

# Applications, not people, are what change the destination decision.
$openByServer = @()
try {
    $openByServer = Get-SmbOpenFile -ErrorAction Stop |
        Group-Object ClientComputerName |
        Where-Object { $_.Name -notmatch '^\\d+\\.' } |
        Sort-Object Count -Descending
}
catch { Write-Warning 'Get-SmbOpenFile unavailable - run on the file server itself.' }

$issues | Export-Csv -Path $OutFile -NoTypeInformation

Write-Host ''
Write-Host 'READINESS FINDINGS'
$issues | Group-Object Issue | ForEach-Object { Write-Host ("  {0,6}  {1}" -f $_.Count, $_.Name) }
Write-Host ("  {0,6}  files not accessed in {1}+ years" -f $staleCount, $StaleYears)

if ($staleCount -gt ($files.Count * 0.5)) {
    Write-Host ''
    Write-Host ('More than half this share has not been opened in {0} years.' -f $StaleYears)
    Write-Host 'Propose an archive tier before migrating - moving it relocates the problem'
    Write-Host 'and makes it SharePoint capacity rather than file server capacity.'
}

if ($openByServer) {
    Write-Host ''
    Write-Host 'MACHINES HOLDING FILES OPEN:'
    $openByServer | Select-Object -First 10 | ForEach-Object { Write-Host ("  {0,4}  {1}" -f $_.Count, $_.Name) }
    Write-Host 'Any SERVER in that list is an application dependency, not a user.'
    Write-Host 'Applications needing a UNC path belong on Azure Files, not SharePoint -'
    Write-Host 'this is the single most common scoping mistake in this migration.'
}

if ($issues.Count) { exit 1 }
Write-Host ''
Write-Host 'No blocking path or naming issues found.'
```

## Lab

**Objective:** Assess a real share against the constraints that actually block migration, and demonstrate that permission fidelity and application dependencies force different destinations.

### Steps

1. Run the readiness assessment against a file share and record path-length, character and stale-content findings.
2. Identify which machines hold files open and classify each as a user device or an application server.
3. Pick one application dependency and confirm it requires a UNC path.
4. Migrate a folder of ordinary documents to a SharePoint library and confirm access, versioning and co-authoring.
5. Attempt to point the UNC-dependent application at the SharePoint library and observe the failure.
6. Provision an Azure Files share, repoint the application at it, and confirm it works.
7. Take a folder with complex nested NTFS ACLs and attempt a faithful permission translation into SharePoint.
8. Redesign the same folder around two groups at library level and compare maintainability.
9. Run a delta pass after changing files at source, then set the source read-only and complete a cutover.

### Validation

The readiness report names specific files that would fail, not just a count.,The application dependency fails against SharePoint and succeeds against Azure Files, demonstrating the destination rule.,The faithful ACL translation produces per-item permissions you can describe as unmaintainable, and the group-based redesign does not.,The delta pass moves only changed files, and the read-only cutover completes with no further source changes.

## Operational automation

## Automating the migration

**Run readiness assessment as a gate, not a report.** Path length, blocked characters and application consumers are all machine-detectable, and every one of them is cheaper to find before a wave than during it.

**Classify destination by what reads the content, automatically.** A scheduled job that lists machines holding files open separates application dependencies from user content without anyone interviewing a department.

**Propose archive from last-accessed data rather than asking owners.** Asking produces keep everything; presenting a measured list of content untouched for three years produces a decision.

**Require a named owner before any share migrates to an active library.** Unowned content migrated untouched simply relocates the problem into a platform where it now consumes licensed capacity.

## Troubleshooting

### Scenario 1: An application stopped working after its file share was migrated to SharePoint

**Likely cause:** The application requires an SMB UNC path, which SharePoint does not provide

**Resolution:** Move that content to Azure Files instead and repoint the application; classify destination by what reads the content rather than by content volume

### Scenario 2: Migration fails on a subset of files with path or name errors

**Likely cause:** The resulting SharePoint URL exceeds the length limit, or file names contain blocked characters or reserved names

**Resolution:** Measure the resulting path including the destination prefix during discovery, and remediate by shortening folder structure at source before the wave rather than during it

### Scenario 3: Permissions after migration are unmaintainable, with unique permissions on thousands of items

**Likely cause:** NTFS ACLs were translated faithfully rather than redesigned, and SharePoint inheritance breaks per item

**Resolution:** Redesign around groups at library level and accept deliberate loss of granularity; per-item permissions at scale are a known SharePoint performance and administration problem

### Scenario 4: Users report files missing after cutover

**Likely cause:** Content changed at source after the last delta pass because the share was never made read-only

**Resolution:** Make the source read-only before the final delta and cutover, and communicate the freeze window explicitly

### Scenario 5: SharePoint storage consumption is far higher than the source share

**Likely cause:** Versioning is enabled by default and the migration created versions, or archive-candidate content was migrated wholesale

**Resolution:** Set version limits on destination libraries appropriately and archive stale content before migrating rather than after

### Scenario 6: The OneDrive sync client struggles on a migrated library

**Likely cause:** The library exceeds practical sync thresholds for item count, or files are being synced that should be cloud-only

**Resolution:** Split oversized libraries, enable Files On-Demand, and set sync policy so bulk archival content is not replicated to every device

## Interview questions

### 1. How do you decide between OneDrive, SharePoint and Azure Files?

By access pattern, and specifically by what reads the content rather than how much of it there is. OneDrive is for individual work — a person own files with sharing as the exception. SharePoint document libraries are for team and departmental content where the sharing model is the point. Azure Files is for anything that genuinely needs an SMB path: an application with a hardcoded UNC, a scanner writing to a share, a batch job. That last category is the one that gets missed, and putting it into SharePoint breaks it — it is the single most common scoping mistake in this migration. The practical consequence is that difficulty does not track volume: a 50 GB share that three applications write to is far harder than a 5 TB share of documents that only people open, and a plan sequenced by share size will schedule the hard work in the wrong order.

### 2. Why not translate NTFS permissions faithfully?

Because the models are structurally different and a faithful translation produces something nobody can maintain. NTFS ACLs are per-folder with inheritance and are frequently granular down to individual users on individual directories, accumulated over years. SharePoint has site, library and item level permissions, and reproducing that granularity means breaking inheritance on thousands of items — which is both an administration problem, since nobody can answer who has access to what, and a known performance problem at scale. The right move is almost always to redesign around groups at library level and accept that some granularity is deliberately lost. That has to be said out loud during planning, because it is a real change and discovering it at cutover looks like a defect rather than a decision.

### 3. What do you do with the share nobody owns?

Treat it as a decision to be forced rather than a data set to be moved. Every file server has one — the owner left years ago, nobody will authorise deletion, and the default outcome is that it migrates untouched and becomes a SharePoint capacity problem instead of a file server capacity problem, which is not progress. What works is using last-accessed data to make the situation concrete: presenting a measured statement that seventy percent of this share has not been opened in three years produces a decision, whereas asking a department whether they still need their files reliably produces keep everything. Then require a named owner for anything migrating into an active library, and route the rest to an archive tier where it is cheap and out of the way.

### 4. What genuinely regresses in this migration?

Three things worth naming before the first complaint rather than after. There is no drive letter unless you map one through the sync client, and users who have a decade of muscle memory around a mapped drive experience that as a loss regardless of the benefits. The sync client has practical limits on very large libraries, so a share that worked fine as a network location can behave poorly as a synced library and needs splitting or Files On-Demand. And applications that expected local-network file semantics — locking behaviour, latency, partial reads — behave differently. Against that, the real gains are access without VPN, versioning by default, co-authoring, and sensitivity labelling with DLP that a file server simply cannot do. Stating both sides is what keeps the programme credible when someone reports the first regression.

## Certification alignment

- MS-102 — Microsoft 365 Administrator
- MS-700 — Managing Microsoft Teams: content and collaboration
- AZ-800 — Administering Windows Server Hybrid Core Infrastructure: file services
- SC-400 — Information Protection and Compliance Administrator

## References

- Microsoft Learn: SharePoint Migration Tool and the Migration API
- Microsoft Learn: SharePoint limits — URL path length and invalid characters
- Microsoft Learn: Azure Files and hybrid file services with Azure File Sync
- Microsoft Learn: SharePoint permission planning and inheritance

## Suggested video search

SharePoint Migration Tool file server to SharePoint Online OneDrive migration permissions path length Azure Files

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
