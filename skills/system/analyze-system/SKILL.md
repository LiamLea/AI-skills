---
name: analyze-system
description: "Analyze how a system is built inside and what it does for the business: given a system name, repo or other info about it, explore its code and infra, draw the internal architecture (services, jobs, data stores, queues, external dependencies), find the core business flows and draw the data flow of each. Publishes the result as an Artifact. Use when asked to: analyze this system, draw the architecture, what is this system made of, how do its services connect, what are the core business flows, how does data move through this system."
---

# Analyze System

Answer two questions about a system: **what is it made of**, and **how does data move through it when it does its core business**.

Related skills: `analyze-entry-points` covers how a request reaches the system (DNS, CDN, WAF, gateway); `onboard-me` explains a system to someone new to it. Here, start at the workloads and go inwards.

## 1. Identify the system

- Take whatever the user gives: a system name, repo, namespace, cloud account or doc. If they gave nothing, use the system discussed in the conversation; if there is none, ask.
- Fix the boundary: what belongs to the system, and what is an external dependency. Draw external systems as single boxes and don't explore inside them.
- Cover one environment, production by default, and say which one.
- If the name matches several systems, ask in one line before going further.

## 2. Explore

- **App code:** entry points (`main`, routes, consumers, cron jobs), client constructors, DB schemas and migrations, published and consumed events.
- **Infra code:** k8s manifests, Helm, Terraform, GitOps config. Shows what is really deployed, and which database, queue or bucket each workload points at.
- **Live state**, if there is read access: running workloads, traces, service maps. Use it to confirm what the code says.
- **Docs:** README, design docs, for purpose and business terms.

Search in parallel where possible. For a large system, delegate the infra and the code side to separate subagents and keep only the findings.

Rules:

- **Read-only.** Don't change anything.
- **Evidence for everything.** Each component, connection and step has a source (`file:line`, resource name or command). Mark anything inferred as `(unverified)`. Where code and live state disagree, trust the live state and say so.
- **Don't copy secrets or personal data** into the output.

## 3. Draw the architecture

One diagram of the components and how they connect:

- **Workloads:** services, workers, scheduled jobs.
- **Data stores:** databases, caches, queues/topics, buckets.
- **External dependencies:** other systems and third parties.

Keep it readable: about 12 boxes at most. Group workloads that share a role, and leave out internal classes and generic tooling (logging, CI) unless the system depends on it to work. If it still doesn't fit, draw an overview, then one diagram per area.

Label each connection with its purpose and protocol (`create order, gRPC`), and show async ones as dashed lines. This is the static view: no step numbers.

## 4. Find the core business flows

A **core** flow is one the system exists for: if it stops, the business stops getting what it needs from the system. Pick 1–3, and name each by its result, e.g. "A customer places an order", not `POST /orders`.

- Judge from evidence: the purpose in the docs, the main entities in the schema, the routes and events with the most logic or traffic.
- Leave out supporting flows (login, admin CRUD, health checks, reports) unless they are the system's purpose. List them in one line.

Follow each flow through the code from its trigger to its final result, including the async part after the response. Note the business rules that decide the outcome, the state changes of the main entity, and what happens when a step fails.

## 5. Draw the data flows

Use the `draw-data-flow` skill to draw each core flow, one diagram per flow. Always draw it for the Artifact (step 6), even when the flow is simple.

Use the same component names as in the architecture diagram, so the reader can match them.

## 6. Publish the Artifact

Always publish the result as one Artifact, with the output format below as its content. Load the `artifact-design` and `artifact-diagramming` skills (or the Artifact tool's quickstart) before writing the page, and follow them. Draw the diagrams as inline SVG in the same Artifact; don't publish them separately.

**Output path:** title the Artifact `system/<system_name>/architecture` (e.g. `system/shop/architecture`). Artifacts have no folders, so the path is the title. Add no date or status, so a re-run gets the same path.

**Update, don't duplicate:** before publishing, list the user's own Artifacts. If one already has this path, or is clearly the same kind of report on the same subject under an older title, read it, update it in place (same URL) and set its title to the path. Create a new one only if there is none.

In the chat, reply with only the link and the **In short** lines.

## Output format

```
**In short:** <what the system does and for whom, its main parts, its core flows> (<environment>)

**Architecture**
<diagram>
| Component | Type | Responsibility | Source |
|---|---|---|---|
| order-svc | Service | Creates orders and tracks their status | <file:line> |

**Core business flows**

### 1. <flow name, e.g. "A customer places an order">
<data flow diagram>
1. <source> → <target>: <what data, how> (<file:line>)
2. ...

**Rules:** <business rules that decide the outcome>
**If it fails:** <retry, rollback, or what is left inconsistent>

**Other flows:** <supporting flows, in one line>

**Worth noting:** <only what matters: a single point of failure, a store shared by several services, code and live state that disagree>

**Not checked:** <what couldn't be accessed or confirmed>
```

## Style

- Clear and concise: the diagrams carry the answer. Don't repeat them in prose.
- Leave out empty sections and columns.
- Use the names from the code and infra, so the user can find them.
- Write in the language the user has been using.
