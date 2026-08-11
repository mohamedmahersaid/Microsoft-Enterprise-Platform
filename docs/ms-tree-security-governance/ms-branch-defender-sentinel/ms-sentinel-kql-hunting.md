---
id: 'ms-sentinel-kql-hunting'
title: 'Microsoft Sentinel Analytics Rules and KQL Threat Hunting'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Microsoft Defender, Sentinel and Purview Governance'
branch: 'Defender XDR and Sentinel Operations'
---

# Microsoft Sentinel Analytics Rules and KQL Threat Hunting

**Level:** Advanced
**Tree:** [Microsoft Defender, Sentinel and Purview Governance](../README.md)
**Branch:** [Defender XDR and Sentinel Operations](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Microsoft Sentinel Analytics Rules and KQL Threat Hunting

Sentinel is a SIEM whose defining characteristic, architecturally, is that **ingestion is the cost model**. Every design decision downstream — which logs to collect, how long to keep them, which detections are viable — follows from that, and treating it as a product to be switched on produces a bill that forces the wrong retrospective decisions.

## Ingestion is an architecture decision

Sentinel bills primarily on **data ingested and retained**. Connecting every available connector produces a very large invoice and, worse, a signal-to-noise problem that makes hunting harder rather than easier.

The useful discipline is to ingest against **detections you intend to write** and **investigations you expect to run**, not against availability. Three tiers help:

- **Analytics tier** — high-value security logs queried constantly: sign-ins, audit, Defender alerts, critical infrastructure.
- **Basic or auxiliary logs** — high-volume, low-query-frequency data such as firewall and proxy, cheaper to ingest with query limitations.
- **Archive** — retained for compliance and investigated rarely, with a restore step and cost.

Getting the tiering wrong in either direction is expensive: high-value data in archive makes detection impossible, and verbose telemetry in the analytics tier is simply money.

## Analytics rules and the alert-fatigue trap

A **scheduled analytics rule** is a KQL query on a timer producing alerts, with grouping into incidents, entity mapping and MITRE ATT&CK tagging. The single most consequential setting is **entity mapping** — without it, an alert is a row of text; with it, Sentinel builds the entity graph that makes an investigation navigable.

The standard failure is enabling large numbers of rule templates because they exist. Every rule needs a **stated expected volume and a named response**, and a rule nobody would act on should not be enabled — it is noise that trains analysts to dismiss the queue.

**Near-real-time rules** exist for the small set of detections where minutes matter, and carry limitations that make them unsuitable as a default.

## KQL is the skill, not the product

The difference between an effective and an ineffective Sentinel deployment is almost entirely **query capability**. The core pattern is filter early, project only needed columns, then summarise: **where** before **project** before **summarize**, because the query engine cost follows the data volume carried through each stage.

Hunting-specific operators are where the leverage is — **join** for cross-table correlation, **externaldata** for threat intelligence, **series_decompose_anomalies** for behavioural baselining, and **bin** for time bucketing. A team that can write these turns raw telemetry into detections; a team that cannot is operating a very expensive log archive.

## Where deployments go wrong

**Cost discovered after the fact**, then remediated by disconnecting sources — usually the wrong ones, because nobody measured which tables actually fed detections.

**Detection without response**, where analytics rules generate incidents into a queue with no playbook and no owner.

**Automation rules and playbooks skipped**, leaving analysts doing enrichment by hand that a Logic App could do on every incident.

## Architecture and flow

```mermaid
flowchart TD
    A["Sentinel's defining architectural fact"] --> A1["INGESTION IS THE COST MODEL"]
    A1 --> A2["Every downstream decision follows from it"]
    A2 --> A3["Switching everything on produces a bill AND a signal-to-noise problem"]
    T["Ingest against intent, not availability"] --> T1["ANALYTICS tier - sign-ins, audit, Defender alerts, critical infra"]
    T --> T2["BASIC / auxiliary - firewall, proxy: high volume, low query frequency"]
    T --> T3["ARCHIVE - compliance retention, restore step and cost"]
    T3 --> T4["Wrong in either direction is expensive:"]
    T4 --> T5["High-value data in archive = detection impossible"]
    T4 --> T6["Verbose telemetry in analytics tier = money"]
    R["Analytics rules"] --> R1["KQL on a timer -> alerts -> incidents"]
    R --> R2["ENTITY MAPPING is the most consequential setting"]
    R2 --> R3["Without it an alert is a row of text"]
    R2 --> R4["With it Sentinel builds the entity graph that makes investigation navigable"]
    R --> R5["Every rule needs expected VOLUME and a named RESPONSE"]
    R5 --> R6["A rule nobody would act on trains analysts to dismiss the queue"]
    K["KQL is the skill, not the product"] --> K1["where BEFORE project BEFORE summarize"]
    K1 --> K2["Engine cost follows data carried through each stage"]
    K --> K3["join · externaldata · series_decompose_anomalies · bin"]
    K3 --> K4["Team that writes these builds detections"]
    K3 --> K5["Team that cannot is operating an expensive log archive"]
    W["Where deployments go wrong"] --> W1["Cost found late, fixed by disconnecting the WRONG sources"]
    W1 --> W2["Because nobody measured which tables fed detections"]
    W --> W3["Detection without response - incidents into an unowned queue"]
    W --> W4["Automation rules skipped - analysts enriching by hand"]
```

## Commands

### Command 1

List analytics rules with enabled state — a long list of enabled templates is the alert-fatigue signature

```text
az sentinel alert-rule list --resource-group rg-sec --workspace-name law-sentinel --query "[].{name:displayName,enabled:enabled,severity:severity}" --output table
```

### Command 2

Confirm the workspace SKU and retention, which together drive the majority of the bill

```text
az monitor log-analytics workspace show --resource-group rg-sec --workspace-name law-sentinel --query "{sku:sku.name,retention:retentionInDays}"
```

### Command 3

Rank tables by ingestion volume — this is the measurement that must precede any cost decision

```text
az monitor log-analytics query --workspace <id> --analytics-query "Usage | where TimeGenerated > ago(30d) | summarize GB=sum(Quantity)/1000 by DataType | sort by GB desc" --output table
```

### Command 4

Find which rules actually produce volume, so tuning targets the noisiest rather than the newest

```text
az monitor log-analytics query --workspace <id> --analytics-query "SecurityAlert | where TimeGenerated > ago(30d) | summarize alerts=count() by ProviderName, AlertName | sort by alerts desc" --output table
```

### Command 5

Show incident disposition, where a large closed-as-false-positive count indicates rules that should be tuned or disabled

```text
az monitor log-analytics query --workspace <id> --analytics-query "SecurityIncident | where TimeGenerated > ago(30d) | summarize count() by Status, Severity" --output table
```

### Command 6

List open incidents with owners, exposing the unowned queue directly

```text
az sentinel incident list --resource-group rg-sec --workspace-name law-sentinel --query "[?properties.status!='Closed'].{title:properties.title,severity:properties.severity,owner:properties.owner.assignedTo}" --output table
```

### Command 7

Move a high-volume low-query table to the basic plan, which is the main lever for ingestion cost

```text
az monitor log-analytics workspace table update --resource-group rg-sec --workspace-name law-sentinel --name <TableName> --plan Basic
```

### Command 8

List automation rules, which perform assignment and enrichment that analysts otherwise do by hand

```text
az sentinel automation-rule list --resource-group rg-sec --workspace-name law-sentinel --output table
```

## Automation scripts

### sentinel-ingestion-review.kql

```kql
// Sentinel cost and value review. Run each block in Log Analytics.
// The point of the sequence: never reduce ingestion before knowing which tables
// actually FEED DETECTIONS, because the cheapest table to disconnect and the
// least useful table are rarely the same one.

// 1. What is this workspace actually costing, by table, over 30 days.
Usage
| where TimeGenerated > ago(30d)
| where IsBillable == true
| summarize BillableGB = round(sum(Quantity) / 1000, 2) by DataType
| extend EstMonthlyUSD = round(BillableGB * 2.30, 2)   // substitute your rate
| sort by BillableGB desc

// 2. Which tables are actually QUERIED. A table that is expensive and unqueried
//    is the candidate; a table that is expensive and heavily queried is load-bearing.
LAQueryLogs
| where TimeGenerated > ago(30d)
| extend Tables = extract_all(@"\b([A-Z][A-Za-z0-9_]+)\b", QueryText)
| mv-expand Tables to typeof(string)
| summarize Queries = count() by Table = Tables
| sort by Queries desc

// 3. Which analytics rules produce the noise. Tune the top of this list, not
//    whichever rule was most recently enabled.
SecurityAlert
| where TimeGenerated > ago(30d)
| summarize Alerts = count() by AlertName, ProviderName
| sort by Alerts desc
| take 20

// 4. Disposition. A high closed-as-false-positive share is a tuning backlog,
//    and it is also what trains analysts to dismiss the queue by reflex.
SecurityIncident
| where TimeGenerated > ago(30d)
| summarize Incidents = count() by Status, Classification
| sort by Incidents desc

// 5. Ownership. Correlation reduces volume; it does not decide who responds.
SecurityIncident
| where TimeGenerated > ago(30d)
| where Status != "Closed"
| summarize Open = count() by Owner = tostring(Owner.assignedTo)
| sort by Open desc

// 6. Hunting pattern worth internalising: filter early, project narrow,
//    summarise last. Cost follows the data carried through each stage.
SigninLogs
| where TimeGenerated > ago(7d)                       // filter FIRST
| where ResultType == 0
| project TimeGenerated, UserPrincipalName, IPAddress, AppDisplayName, Location
| summarize Countries = dcount(Location), Ips = dcount(IPAddress) by UserPrincipalName
| where Countries > 2
| sort by Countries desc

// 7. Behavioural baselining rather than a static threshold - the operator that
//    turns telemetry into a detection you could not have written by hand.
SigninLogs
| where TimeGenerated > ago(30d)
| make-series Attempts = count() default = 0 on TimeGenerated step 1h by UserPrincipalName
| extend (Anomalies, Score, Baseline) = series_decompose_anomalies(Attempts, 2.5)
| mv-expand TimeGenerated, Attempts, Anomalies, Score
| where toint(Anomalies) != 0
| project UserPrincipalName, TimeGenerated, Attempts, Score
| sort by toreal(Score) desc
```

## Lab

**Objective:** Measure ingestion against detection value before changing anything, write an analytics rule with correct entity mapping, and demonstrate why a rule without a named response is harmful.

### Steps

1. Rank workspace tables by billable ingestion over 30 days and record the top five.
2. Determine which of those tables are actually referenced by queries and by analytics rules.
3. Identify one expensive table that feeds no detection and one expensive table that is load-bearing.
4. Move the first to the basic or auxiliary tier and confirm the query limitations that come with it.
5. Write a scheduled analytics rule in KQL without entity mapping and inspect the resulting alert.
6. Add entity mapping for account and IP, re-run, and compare how the incident presents.
7. Enable several rule templates without reviewing them, then measure the alert volume they generate.
8. For each of those rules, attempt to write the response action; disable any rule where you cannot.
9. Create an automation rule that assigns incidents by severity and confirm the unowned count falls.

### Validation

You can name an expensive table that feeds no detection and an expensive table that is load-bearing, from measurement rather than assumption.,The entity-mapped alert produces a navigable incident graph while the unmapped one does not.,Enabled-without-review rules produce measurable noise, and at least one is disabled for having no response.,The automation rule reduces the unowned incident count.

## Operational automation

## Automating SIEM operations

**Measure ingestion by table and cross-reference against detection usage before any cost action.** The cheapest table to disconnect and the least useful table are rarely the same one, and cost-driven disconnection without that cross-reference removes detections nobody realised depended on it.

**Require an expected alert volume and a named response for every rule before enabling it.** A rule nobody would act on is not neutral — it trains analysts to dismiss the queue, which degrades response to the rules that matter.

**Automate assignment and enrichment with automation rules and playbooks.** Analysts doing lookups by hand on every incident is exactly the work a Logic App performs identically and instantly, and it is the difference between triage capacity and triage backlog.

**Track closed-as-false-positive as a tuning backlog with an owner.** A rising false-positive share is a measurable, actionable signal, and left alone it is the mechanism by which a SIEM becomes ignored.

## Troubleshooting

### Scenario 1: Sentinel cost is far above forecast

**Likely cause:** Connectors were enabled by availability rather than against intended detections, so high-volume verbose telemetry sits in the analytics tier

**Resolution:** Rank tables by billable ingestion, cross-reference against which tables feed detections and queries, then move high-volume low-query tables to the basic or auxiliary plan rather than disconnecting blind

### Scenario 2: Disconnecting a data source to save money broke detections

**Likely cause:** The cost decision was made on volume alone without checking which analytics rules depended on that table

**Resolution:** Always cross-reference ingestion volume against rule and query usage before changing a source, and restore the table to the tier its detections require

### Scenario 3: Alerts appear as rows of text with no investigation context

**Likely cause:** Entity mapping was not configured on the analytics rule, so Sentinel cannot build the entity graph

**Resolution:** Add entity mappings for accounts, hosts, IPs and files on every rule; this is the single most consequential rule setting and it is optional by default

### Scenario 4: Analysts dismiss incidents without reading them

**Likely cause:** A large number of rule templates were enabled without review, and the false-positive rate has trained the team to treat the queue as noise

**Resolution:** Disable every rule for which no response action can be written, tune the noisiest by measured volume, and track closed-as-false-positive as a backlog with an owner

### Scenario 5: A query times out or costs far more than expected

**Likely cause:** The query summarises or joins before filtering, so the engine carries full data volume through every stage

**Resolution:** Filter first with where, project only required columns, then summarise; on large joins put the smaller table on the left

### Scenario 6: Incidents accumulate with no owner

**Likely cause:** No automation rules exist to assign by severity, scope or entity

**Resolution:** Create automation rules for assignment and enrichment, and report the unowned open-incident count as a standing operational metric

## Interview questions

### 1. What is the defining architectural consideration in a Sentinel deployment?

That ingestion is the cost model, and therefore an architecture decision rather than a configuration step. Sentinel bills primarily on data ingested and retained, so connecting every available connector produces both a very large invoice and a signal-to-noise problem that makes hunting harder rather than easier. The discipline is to ingest against detections you intend to write and investigations you expect to run, not against what happens to be available, and to tier deliberately: high-value security logs in the analytics tier where they are queried constantly, high-volume low-query data such as firewall and proxy in the basic or auxiliary tier, and compliance retention in archive. Getting that wrong is expensive in both directions — high-value data in archive makes detection impossible, and verbose telemetry in the analytics tier is simply money.

### 2. Why is entity mapping the most important analytics rule setting?

Because it is what turns an alert into an investigation. Without entity mapping an alert is a row of text: something happened, here are some fields. With accounts, hosts, IPs and files mapped, Sentinel builds an entity graph, so an analyst can pivot from the alert to everything else that entity touched, and incidents involving the same entity group together automatically. That is the difference between a SIEM that produces work and one that produces answers. It is also optional by default and frequently skipped when rules are created from templates in bulk, which is how organisations end up with a functioning detection pipeline that analysts find unusable — the detections fire correctly and there is no way to investigate them efficiently.

### 3. How do you decide which analytics rules to enable?

By requiring two things per rule before it is turned on: an expected alert volume, and a named response action. If nobody can say what happens when the rule fires, the rule should not be enabled — not because it is useless in principle but because it is actively harmful. A queue full of alerts nobody acts on trains analysts to dismiss by reflex, and that degrades response to the rules that do matter, which is a worse outcome than not having the detection at all. The common failure is enabling large numbers of templates because they exist and are one click away. Tuning should then be driven by measurement — rank rules by actual alert volume and by closed-as-false-positive share, and work the top of that list rather than whichever rule was most recently added.

### 4. What separates an effective Sentinel deployment from an expensive log archive?

KQL capability, almost entirely. The product ingests and stores either way; the difference is whether the team can turn telemetry into detections and hunt through it. The foundational pattern is cost-aware query structure — filter early with where, project only the columns needed, summarise last — because the engine cost follows the data carried through each stage, and inverting that order is how queries time out. Beyond that, the leverage is in the hunting operators: join for cross-table correlation, externaldata to bring threat intelligence in, bin for time bucketing, and series_decompose_anomalies for behavioural baselining, which produces detections you could not reasonably write as static thresholds. A team fluent in those builds detections continuously; a team without them is paying analytics-tier ingestion rates for data nobody queries.

## Certification alignment

- SC-200 — Microsoft Security Operations Analyst
- SC-100 — Microsoft Cybersecurity Architect
- AZ-500 — Microsoft Azure Security Technologies
- DP-203 — Data Engineering on Microsoft Azure: KQL and Log Analytics

## References

- Microsoft Learn: Microsoft Sentinel analytics rules and entity mapping
- Microsoft Learn: Log Analytics table plans — analytics, basic and auxiliary
- Microsoft Learn: Sentinel costs and billing, and reducing ingestion
- Microsoft Learn: KQL query best practices and hunting operators

## Suggested video search

Microsoft Sentinel analytics rules entity mapping KQL hunting cost optimization basic logs playbooks automation rules

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
