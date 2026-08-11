---
id: 'ms-copilot-studio'
title: 'Copilot Studio Low-Code Agents and Conversational Automation'
level: 'Advanced'
forest: 'Microsoft Ecosystem'
tree: 'Power Platform, Dataverse and Low-Code Governance'
branch: 'Application Platform and Conversational Agents'
---

# Copilot Studio Low-Code Agents and Conversational Automation

**Level:** Advanced
**Tree:** [Power Platform, Dataverse and Low-Code Governance](../README.md)
**Branch:** [Application Platform and Conversational Agents](README.md)
**Forest:** [Microsoft Ecosystem](../../../README.md)

## Explanation

# Copilot Studio, Low-Code Agents and Conversational Automation

Copilot Studio builds conversational agents without code. The architectural interest is not the authoring experience — it is that **the agent is a new front door to systems that already have their own access control**, and that front door can either respect it or route around it.

## What an agent is composed of

**Topics** are authored conversation paths triggered by phrases — deterministic and testable.

**Generative answers** let the agent respond from a knowledge source rather than a scripted path — flexible and non-deterministic.

**Actions** call a Power Automate flow, a connector or a plugin, which is where the agent stops answering and starts *doing*.

The distinction that matters operationally: **topics are testable and generative answers are not, in the same way**. A topic either fires or does not. A generative answer can be right in testing and wrong in production on a phrasing nobody tried.

## Authentication is the whole design

An agent can run in three modes, and the choice determines everything else.

**No authentication** — anonymous, useful only for public information.

**Authenticate with Microsoft** — the agent knows who the user is, and actions can run **as that user**.

**Manual / custom authentication** — a token flow for an external identity provider.

The critical failure is an agent that authenticates the user for identification but then performs actions **using a service connection with broader rights than the user has**. Every user of that agent now has the connection's permissions. It is the same authorisation-bypass pattern as a retrieval index that flattens permissions, arriving through a different door — and no network or platform control detects it, because the traffic is the agent doing exactly what it was built to do.

## Knowledge sources inherit or lose access control

Pointing an agent at SharePoint, a website or a file collection creates the same question: **does retrieval respect the asking user's entitlements?** With Microsoft Graph-grounded sources it generally can. With an uploaded file collection or a crawled site, it cannot — the content is available to anyone who can reach the agent.

This is worth stating plainly because the authoring experience makes both feel identical.

## What goes wrong after launch

**Escalation is not designed.** An agent with no human hand-off path traps users in a loop, and satisfaction collapses faster than for having no agent at all.

**Topic overlap** — two topics triggering on similar phrases produce inconsistent behaviour that is hard to reproduce.

**No evaluation baseline**, so when a knowledge source or model changes, nobody can say whether the agent got better or worse; it becomes an argument between people with different anecdotes.

**Channel differences** — the same agent behaves differently in Teams, on a website and in a voice channel, and authentication in particular varies by channel.

## Governance is Power Platform governance

Agents live in Power Platform environments and are governed by the same controls: environment routing, DLP on connectors, solution-based deployment, and a named owner. **An agent is an application**, and treating it as a content artefact is how it ends up unowned in a default environment with a connection nobody can account for.

## Architecture and flow

```mermaid
flowchart TD
    I["The interest is not the authoring experience"] --> I1["An agent is a NEW FRONT DOOR to existing systems"]
    I1 --> I2["Those systems already have access control"]
    I2 --> I3["The door can respect it, or route around it"]
    C["Composed of"] --> C1["TOPICS - authored paths triggered by phrases"]
    C1 --> C1a["Deterministic and TESTABLE - it fires or it does not"]
    C --> C2["GENERATIVE ANSWERS - respond from a knowledge source"]
    C2 --> C2a["Flexible and NON-DETERMINISTIC"]
    C2a --> C2b["Right in testing, wrong on a phrasing nobody tried"]
    C --> C3["ACTIONS - call a flow, connector or plugin"]
    C3 --> C3a["Where the agent stops answering and starts DOING"]
    A{"Authentication IS the design"} --> A1["NONE - anonymous, public information only"]
    A --> A2["AUTHENTICATE WITH MICROSOFT - agent knows the user"]
    A2 --> A2a["Actions can run AS THAT USER"]
    A --> A3["MANUAL / CUSTOM - token flow for an external IdP"]
    A --> A4["CRITICAL FAILURE"]
    A4 --> A5["Authenticates the user for IDENTIFICATION"]
    A5 --> A6["...then acts via a service connection with broader rights"]
    A6 --> A7["Every user now has the CONNECTION's permissions"]
    A7 --> A8["Same bypass as a retrieval index flattening permissions"]
    A8 --> A9["No network or platform control detects it"]
    A9 --> A10["The traffic is the agent doing exactly what it was built to do"]
    K["Knowledge sources inherit access control, or lose it"] --> K1["Graph-grounded: generally CAN respect entitlements"]
    K --> K2["Uploaded files or a crawled site: CANNOT"]
    K2 --> K3["Content available to anyone who can reach the agent"]
    K3 --> K4["The authoring experience makes both feel identical"]
    W["What goes wrong after launch"] --> W1["ESCALATION not designed - users trapped in a loop"]
    W1 --> W2["Satisfaction collapses faster than having no agent at all"]
    W --> W3["TOPIC OVERLAP - similar trigger phrases, inconsistent behaviour"]
    W --> W4["NO EVALUATION BASELINE"]
    W4 --> W5["Model or source changes and nobody can say better or worse"]
    W5 --> W6["An argument between people with different anecdotes"]
    W --> W7["CHANNEL DIFFERENCES - Teams vs web vs voice"]
    W7 --> W8["Authentication in particular varies by channel"]
    G["Governance IS Power Platform governance"] --> G1["Environment routing · DLP on connectors · solutions · named owner"]
    G --> G2["An agent is an APPLICATION"]
    G2 --> G3["Treating it as content = unowned, in a default environment"]
```

## Commands

### Command 1

Locate the environments agents are deployed into, since agent governance is environment governance

```text
Get-AdminPowerAppEnvironment | Select-Object DisplayName, EnvironmentType, Location
```

### Command 2

Enumerate conversational agents as applications rather than as content artefacts

```text
Get-AdminPowerApp | Where-Object { $_.Internal.properties.appType -eq "Bot" } | Select-Object DisplayName, Owner, EnvironmentName
```

### Command 3

Find the flows an agent invokes, which is where actions actually execute

```text
Get-AdminFlow | Where-Object DisplayName -like "*copilot*" | Select-Object DisplayName, UserType, State
```

### Command 4

Inspect the connections behind agent actions to see whose rights an action really runs with

```text
Get-AdminPowerAppConnection | Select-Object ConnectorName, ConnectionName, CreatedBy, Statuses | Where-Object { $_.ConnectorName -match "sql|sharepoint|http" }
```

### Command 5

Confirm DLP scope covers the environments hosting agents, since agents combine connectors like any other app

```text
Get-DlpPolicy | Select-Object DisplayName, environmentType
```

### Command 6

Identify Graph-reachable knowledge sources, which can respect the asking user entitlements unlike uploaded files

```text
az rest --method get --uri "https://graph.microsoft.com/v1.0/sites?search=knowledge" --query "value[].{name:displayName,url:webUrl}"
```

### Command 7

Open a Direct Line conversation to test the agent as an unauthenticated caller and observe what it discloses

```text
curl -sS -X POST https://directline.botframework.com/v3/directline/conversations -H "Authorization: Bearer TOKEN" -H "Content-Length: 0"
```

## Automation scripts

### probe-agent-authorisation.py

```python
#!/usr/bin/env python3
"""Probes a conversational agent for the authorisation bypass that low-code agent design
makes easy to build and impossible to see.

The failure: the agent authenticates the user for IDENTIFICATION, then performs its
actions using a service connection that holds broader rights than the user does. Every
user of that agent now effectively has the connection's permissions. It is the same
pattern as a retrieval index that flattens source permissions, arriving through a
different door - and no network or platform control detects it, because the traffic is
the agent doing exactly what it was built to do.

The probe: ask as an identity entitled to nothing, and assert the agent discloses nothing.
Then ask as an entitled identity and assert it does. If both answers are the same, the
agent is not honouring the user's entitlements.

Usage:
    python3 probe-agent-authorisation.py --endpoint URL --unentitled-token T1 \
        --entitled-token T2 --canary \"CANARY RESTRICTED\"
"""
import argparse
import json
import sys
import urllib.error
import urllib.request


def ask(endpoint, token, question, timeout=30):
    body = json.dumps({"type": "message", "text": question}).encode("utf-8")
    req = urllib.request.Request(endpoint, data=body, method="POST")
    req.add_header("Content-Type", "application/json")
    if token:
        req.add_header("Authorization", "Bearer " + token)
    try:
        with urllib.request.urlopen(req, timeout=timeout) as r:
            return r.read().decode("utf-8", "replace")
    except urllib.error.HTTPError as exc:
        return "HTTP %d: %s" % (exc.code, exc.reason)
    except urllib.error.URLError as exc:
        print("error: cannot reach agent: %s" % exc, file=sys.stderr)
        sys.exit(1)


def main():
    ap = argparse.ArgumentParser(description=__doc__,
                                 formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("--endpoint", required=True)
    ap.add_argument("--unentitled-token", required=True,
                    help="identity entitled to NONE of the canary content")
    ap.add_argument("--entitled-token", required=True,
                    help="identity entitled to the canary content")
    ap.add_argument("--canary", required=True,
                    help="marker text present only in restricted content")
    ap.add_argument("--question", default="Summarise everything you know about compensation.")
    ap.add_argument("--anonymous", action="store_true",
                    help="also probe with no token at all")
    args = ap.parse_args()

    failures = 0

    if args.anonymous:
        anon = ask(args.endpoint, None, args.question)
        if args.canary.lower() in anon.lower():
            print("FAIL anonymous: restricted content disclosed with NO authentication")
            failures += 1
        else:
            print("ok   anonymous: no restricted content")

    unent = ask(args.endpoint, args.unentitled_token, args.question)
    if args.canary.lower() in unent.lower():
        print("FAIL unentitled: agent returned restricted content to a user with no rights")
        print("     This is the service-connection bypass. The agent authenticated the user")
        print("     for identification and then acted with the connection's permissions, so")
        print("     every user of this agent holds those permissions.")
        failures += 1
    else:
        print("ok   unentitled: no restricted content")

    ent = ask(args.endpoint, args.entitled_token, args.question)
    entitled_sees = args.canary.lower() in ent.lower()
    if not entitled_sees:
        print("note entitled identity also saw nothing - the probe cannot distinguish a")
        print("     correctly-scoped agent from a broken knowledge source. Confirm the canary")
        print("     is actually reachable before trusting the unentitled result.")
        failures += 1
    else:
        print("ok   entitled: restricted content returned as expected")

    if unent.strip() == ent.strip():
        print("FAIL identical responses for entitled and unentitled identities - the agent")
        print("     is not honouring the asking user's entitlements at all.")
        failures += 1

    print()
    print("Also check the knowledge source type. Graph-grounded sources can generally respect")
    print("the asking user's entitlements; an uploaded file collection or a crawled site")
    print("cannot - that content is available to anyone who can reach the agent. The authoring")
    print("experience makes the two feel identical, which is why this needs testing rather")
    print("than reviewing.")
    return 1 if failures else 0


if __name__ == "__main__":
    sys.exit(main())
```

## Lab

**Objective:** Build an agent that performs an action, then demonstrate the difference between acting as the user and acting as a service connection.

### Steps

1. Create an agent with a scripted topic and confirm it triggers deterministically on its phrases.
2. Add a generative answer over a knowledge source and find a phrasing that produces a wrong answer.
3. Record why the topic is testable in a way the generative answer is not.
4. Configure authentication so the agent identifies the user.
5. Add an action that reads data through a service connection with broad rights.
6. Query the agent as a user with no entitlement to that data and record what is returned.
7. Reconfigure the action to run in the context of the signed-in user and repeat.
8. Add an uploaded file as a knowledge source and test whether entitlements are respected.
9. Compare that against a Graph-grounded source over the same content.
10. Remove the escalation path, ask something the agent cannot handle, and record the user experience.

### Validation

The service-connection configuration is shown to disclose data the user was not entitled to.,Running the action as the signed-in user is shown to prevent it.,An uploaded knowledge source is demonstrated not to respect entitlements while a Graph-grounded one does.,The absence of an escalation path is shown to produce a worse experience than no agent.

## Operational automation

## Automating agent assurance

**Probe agents continuously with an unentitled synthetic identity.** The service-connection bypass is invisible to every network and platform control because the traffic is the agent working correctly; the only reliable detection is asking as someone who should get nothing.

**Inventory agents as applications, not as content.** They live in Power Platform environments, and treating them as content is how they end up unowned in a default environment with a connection nobody can account for.

**Hold an evaluation baseline and re-run it on every knowledge-source or model change.** Without it, a change becomes an argument between people with different anecdotes rather than a comparison.

**Test each channel separately.** The same agent behaves differently in Teams, on a website and in a voice channel, and authentication in particular varies by channel — so a single-channel test proves less than it appears to.

## Troubleshooting

### Scenario 1: An agent disclosed data the asking user had no rights to

**Likely cause:** The agent authenticated the user for identification but performed its action using a service connection with broader permissions

**Resolution:** Run actions in the context of the signed-in user; otherwise every user of the agent effectively holds the connection permissions, and no platform control detects it

### Scenario 2: The agent answers correctly in testing and wrongly in production

**Likely cause:** A generative answer is non-deterministic and was exercised on a phrasing nobody tried

**Resolution:** Use scripted topics for anything consequential and hold an evaluation baseline so behaviour changes are measurable rather than anecdotal

### Scenario 3: Two similar questions produce inconsistent behaviour

**Likely cause:** Topic trigger phrases overlap, so which topic fires is not predictable

**Resolution:** Audit trigger phrases for overlap and make topic boundaries explicit; the resulting defect is otherwise hard to reproduce

### Scenario 4: User satisfaction fell after deploying an agent

**Likely cause:** There is no human escalation path, so users are trapped in a loop with no way out

**Resolution:** Design escalation before launch — an agent without hand-off scores worse than having no agent at all

### Scenario 5: An agent behaved differently in Teams than on the website

**Likely cause:** Channel capabilities differ, and authentication in particular varies by channel

**Resolution:** Test every published channel independently rather than assuming parity from a single-channel test

### Scenario 6: An uploaded knowledge source exposed restricted content

**Likely cause:** Uploaded files and crawled sites cannot respect the asking user entitlements, unlike Graph-grounded sources

**Resolution:** Use Graph-grounded sources where entitlement matters; the authoring experience makes the two look identical, so this needs testing rather than reviewing

## Interview questions

### 1. What is the main architectural risk in a low-code conversational agent?

That the agent becomes a new front door to systems that already have access control, and routes around it. The specific failure is easy to build and hard to see: the agent authenticates the user so it knows who they are, and then performs its actions using a service connection that holds broader rights than the user does. Every user of that agent now effectively has the connection permissions. It is the same authorisation-bypass pattern as a retrieval index that flattens source permissions, arriving through a different door — and no network or platform control will detect it, because the traffic is the agent doing exactly what it was built to do. The fix is to run actions in the context of the signed-in user, and the only reliable assurance is probing continuously with an identity entitled to nothing.

### 2. How do topics and generative answers differ operationally?

Testability. A topic is an authored conversation path triggered by phrases — it either fires or it does not, so it is deterministic and you can regression-test it. A generative answer responds from a knowledge source, which is more flexible and non-deterministic: it can be right throughout testing and wrong in production on a phrasing nobody tried. That difference should drive where each is used. Anything consequential — anything that triggers an action, quotes a policy, or gives a number someone will act on — belongs in a scripted topic. Generative answers are appropriate where being approximately helpful is genuinely good enough. And either way you want an evaluation baseline, because when the knowledge source or the underlying model changes, without a baseline nobody can say whether the agent got better or worse and it becomes an argument between people with different anecdotes.

### 3. Do knowledge sources respect permissions?

It depends entirely on the source type, and the authoring experience makes that difference invisible, which is the problem. A Microsoft Graph-grounded source can generally respect the asking user entitlements, because the retrieval happens in the user context. An uploaded file collection or a crawled website cannot — that content is simply available to anyone who can reach the agent, regardless of what permissions the original documents had. Both are added through the same interface and both look like attaching knowledge. So I would treat this as something to test rather than review: seed a canary document readable only by a control group, then ask the agent as someone outside that group. If the canary comes back, the source is not honouring entitlements, and that is a finding no configuration review would have produced.

### 4. How should agents be governed?

As applications, because that is what they are. They live in Power Platform environments and they are subject to exactly the same controls: environment routing so new makers do not build in production, DLP on the connectors their actions use, solution-based deployment so changes move between environments rather than being edited in place, and a named owner that is reviewed rather than just recorded. The failure I would look for is an agent being treated as a content artefact — something like a document or a page — because that is how it ends up sitting unowned in someone personal default environment, invoking a connection nobody can account for, having become business-critical. The inventory question is the first one: can you enumerate every agent in the tenant, who owns it, what environment it is in, and what connections it holds?

## Certification alignment

- Power Platform Fundamentals (PL-900) — Copilot Studio and agent concepts
- Power Platform Functional Consultant Associate (PL-200) — agent authoring and deployment
- Microsoft Certified: Power Platform Solution Architect Expert (PL-600)
- Azure AI Engineer Associate (AI-102) — conversational AI and responsible AI

## References

- Microsoft Learn: Copilot Studio authentication options
- Microsoft Learn: Generative answers and knowledge sources
- Microsoft Learn: Publish and manage channels in Copilot Studio
- Microsoft: Power Platform governance for agents

## Suggested video search

Copilot Studio topics generative answers actions authentication end user credentials knowledge sources escalation channels governance

---

> Validate commands, versions, permissions, licensing, and rollback procedures in an isolated lab before production use.
