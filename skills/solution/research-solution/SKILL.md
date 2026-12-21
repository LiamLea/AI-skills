---
name: research-solution
description: "Research a solution for the problem or need in the current conversation: pin down the target and requirements, list the best-practice options that meet them, compare those options with the evaluate-options skill, and give one clear recommendation. Use when asked to: research a solution, find the best way to do X, what are the options for X, how should we solve this, what's best practice for X, recommend an approach."
---

# Research Solution

Go from a problem to one recommended solution: know exactly what must be achieved, find the established ways to achieve it, compare them honestly, and pick one.

## Core rules

- **Requirements first.** Don't list options before the target and requirements are clear. Options are only good or bad against them.
- **Best practice, not brainstorming.** Options come from vendor guidance, official docs and what teams commonly run in production, cited. Don't pad the list with weak or invented options.
- **Fit the real context.** Use the facts of this situation (existing stack, scale, team, budget, constraints), not an idealised greenfield.
- **End with one pick.** Not "it depends", unless one specific missing fact decides it; then name that fact.

## 1. Figure out the target and requirements

- **Target:** the outcome the solution must deliver, in one sentence (e.g. "let service X read secrets from AWS without static keys").
- **Requirements:** split into
  - **Must-haves:** hard constraints; an option that fails one is out (security/compliance rules, deadlines, must work with the existing stack, budget cap).
  - **Nice-to-haves:** preferences used to rank the options that pass.
- **Context:** current setup, scale, team skills, prior decisions. Read the relevant code, config or infra, or search Slack, Jira or docs for prior decisions, when the conversation doesn't give it.
- If the target or a must-have can't be inferred with confidence, ask in one short message (all questions at once) before going further.

## 2. List the best practices that meet the requirements

- Research how this is solved in practice: official docs and vendor guidance (e.g. AWS Well-Architected, Kubernetes docs, OWASP), what's already in the stack, and common production patterns.
- Prefer, in this order: something the stack already provides → an official / managed option → a widely used open-source option → building it yourself.
- Keep 2–4 options that meet every must-have. For each, give one sentence on how it works and the source it comes from.
- Name any well-known option you dropped and the must-have it fails, in one line each, so the user can see it was considered.

## 3. Compare the options with evaluate-options

Run the **evaluate-options** skill on the shortlist, using the target, requirements and context from step 1 as its goal and context. It verifies facts and rates each option on security, cost, feasibility, reliability, operability, scalability, reversibility and best-practice alignment.

If that skill isn't available, do the same comparison inline: rate each option Good / OK / Poor per aspect with an evidence-based reason, and call out deal-breakers.

## 4. Give the recommendation

- Pick one option and say why it wins against the target and must-haves, using the strongest 2–3 reasons from the comparison.
- Say what it costs you: the main trade-off accepted versus the runner-up.
- Name the runner-up and the one condition under which it would be the better pick, only if that condition is realistic in this context.
- List concrete next steps to adopt it.

## Output format

```
**Recommendation:** <option — one line on why>

**Target:** <one sentence>
**Must-haves:** <list>
**Nice-to-haves:** <list>
**Context:** <key facts that drive the choice>

**Options (best practice)**
- A: <how it works> — <source>
- B: <how it works> — <source>
- Dropped: <option> — fails <must-have>

**Comparison** (from evaluate-options)
| Aspect | A | B |
|---|---|---|
| Security | Good — <reason> | OK — <reason> |
| ... | ... | ... |

**Deal-breakers:** <any, or "None">

**Why <pick>:** <2–3 reasons>
**Trade-off accepted:** <what you give up vs the runner-up>
**Runner-up:** <option, and when it would win — if realistic>

**Next steps**
1. ...

**Unconfirmed:** <claims that couldn't be verified, if any>
```

## Style

- Concise and straight to the point: no preamble, no hedging, no flattery.
- Concrete over generic: named services, rough numbers, file paths, doc links.
- Write in the language the user has been using.
- Output as plain markdown in the chat. Don't change files or post anything.
