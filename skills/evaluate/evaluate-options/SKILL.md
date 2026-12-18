---
name: evaluate-options
description: "Comprehensively evaluate the options currently on the table (a design, approach, tool, setup or plan from the conversation) across security, cost, feasibility, reliability, operability and other relevant aspects; conclude whether it makes sense in the real world and follows best practice; and recommend a better option if one exists. Use when asked to: evaluate this, assess these options, is this a good idea, does this make sense, is this best practice, compare these approaches, is there a better way."
---

# Evaluate Options

Give an honest, evidence-based evaluation of the current options, a clear verdict on whether they make sense in the real world, and a better option if there is one.

## Core rules

- **Judge against the goal and the real context.** Use the facts of this situation (scale, team, existing stack, constraints, deadlines), not an idealised greenfield. A textbook-perfect option that doesn't fit the context is not the best option here.
- **Verify, don't assume.** Check claims about tools, pricing, limits and behaviour against code, config or official docs. Mark anything you couldn't confirm.
- **Don't cater to the user.** If the user's preferred option is weak, say so plainly. Don't pad with balance for its own sake.
- **Recommend, don't survey.** End with a clear pick, not "it depends", unless one specific missing fact decides it; then name that fact.

## 1. Identify the goal, context and options

- **Goal:** what the options are trying to achieve. Take it from the conversation; if it can't be inferred with confidence, ask in one line before going further.
- **Context and constraints:** current setup, scale, team skills, budget, compliance, timeline, prior decisions.
- **Options:** list each option in one sentence in its strongest fair form. If only one option is on the table, the implicit alternative is "keep things as they are".
- If what's being proposed is unclear, ask in one line.

## 2. Gather the facts

Use what's in the conversation first, then fill gaps only where they affect the verdict:

- **In a repo / infra:** read the relevant code, config, Terraform or manifests; run read-only checks.
- **External tools / services:** check official docs and pricing pages for current limits, features and costs rather than relying on memory.
- **Internal context:** search Slack, Jira or Confluence for prior decisions, incidents or constraints.

## 3. Evaluate each option

Score each option on the aspects that matter for this goal. Skip aspects that genuinely don't apply; add any that do (e.g. data residency, vendor lock-in).

| Aspect | What to check |
|---|---|
| **Security** | Attack surface, least privilege, secrets handling, network exposure, blast radius, audit trail, compliance. Unofficial (third-party) libraries, images, plugins and services, meaning ones not maintained by the language, platform or vendor itself (e.g. a community wrapper rather than the official AWS SDK), carry higher supply-chain risk. For each one, check whether an official option covers the need, who maintains it, how active and widely used it is, and its known CVEs |
| **Cost** | Direct cost (compute, licences, data transfer) with rough numbers where possible, plus people cost to build and run |
| **Feasibility** | Effort and time to deliver, team skills, fit with existing stack, dependencies and blockers |
| **Reliability** | Failure modes, single points of failure, recovery, HA/DR |
| **Maintenance / operability** | Day-2 burden: monitoring, on-call load, debuggability, docs. Count the dependencies (libraries, tools, services): each must be kept on a supported, patched version to stay clear of vulnerabilities, so more dependencies means more upgrade work and more breaking changes. Prefer what the stack or standard library already provides |
| **Scalability / performance** | Headroom at realistic (not hypothetical) growth, latency, limits and quotas |
| **Reversibility / lock-in** | How hard it is to undo or migrate away |
| **Best-practice alignment** | How it compares with vendor guidance and common industry practice (e.g. AWS Well-Architected, CNCF, OWASP), citing the source |

Rate each aspect **Good / OK / Poor** with a one-line reason grounded in evidence. Call out **deal-breakers** explicitly: one Poor on a hard constraint outweighs several Goods.

## 4. Conclude

Answer two questions directly:

1. **Does it make sense in the real world?** Yes / Yes with changes / No, with the key reason. Say whether teams actually run it this way in production, and at what kind of scale.
2. **Is it best practice?** Name where it follows or departs from established guidance, and whether any departure is justified by this context.

## 5. Recommend a better option (if any)

- Consider alternatives not yet raised: a managed service, a simpler design, an existing tool already in the stack, or a smaller change to the current option.
- Only recommend one if it is clearly better against the goal and constraints, and show why using the same aspects from step 3.
- If the current option is already the best fit, say so and stop; don't invent an alternative.
- If you recommend changes, list the concrete next steps.

## Output format

```
**Verdict:** <makes sense / makes sense with changes / doesn't make sense — one line, with the key reason>

**Goal:** <what the options are trying to achieve>
**Context:** <key facts and constraints that drive the verdict>

**Options**
- A: <one-sentence description>
- B: <one-sentence description>

**Evaluation**
| Aspect | A | B |
|---|---|---|
| Security | Good — <reason> | Poor — <reason> |
| Cost | ... | ... |
| ... | ... | ... |

**Deal-breakers:** <any, or "None">

**Real-world fit:** <does it make sense in practice, and do teams run it this way>
**Best practice:** <where it follows or departs from guidance, with source>

**Recommendation:** <pick, or a better option with why it wins>
**Next steps:** <only if a change is recommended>

**Unconfirmed:** <claims that couldn't be verified, if any>
```

## Style

- Concise and straight to the point: no preamble, no hedging, no flattery.
- Concrete over generic: rough numbers, named services, file paths, doc links.
- Write in the language the user has been using.
- Output as plain markdown in the chat. Don't change files or post anything.
