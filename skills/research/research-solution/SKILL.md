---
name: research-solution
description: "Research a solution for the problem or need in the current conversation: pin down the target and requirements, list the best-practice options that meet them, compare those options with the evaluate-options skill, and give one clear recommendation, published as an Artifact (with a data flow diagram from the draw-data-flow skill when the options change how data moves). Use when asked to: research a solution, find the best way to do X, what are the options for X, how should we solve this, what's best practice for X, recommend an approach."
---

# Research Solution

Go from a problem to one recommended solution: know exactly what must be achieved, find the established ways to achieve it, compare them honestly, and pick one.

## Core rules

- **Requirements first.** Don't list options before the target and requirements are clear. Options are only good or bad against them.
- **Best practice, not brainstorming.** Options come from vendor guidance, official docs and what teams commonly run in production, cited. Don't pad the list with weak or invented options.
- **Fit the real context.** Use the facts of this situation (existing stack, scale, team, budget, constraints), not an idealised greenfield.
- **End with one pick.** Not "it depends", unless one specific missing fact decides it; then name that fact.
- **Clear and concise.** Answer first. Say each fact once. Keep only what changes the decision; cut background the reader already knows.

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
- Keep 2–4 options that meet every must-have.
- Explain how each option works, so the reader can judge it without looking it up, in 3 lines:
  - **How it works:** the components (named as the vendor names them) and the mechanism as one arrow chain (e.g. pod starts → projected token → STS swaps it for temporary credentials → SDK uses them).
  - **What we'd run:** what we set up and operate day to day, in this context.
  - **Source:** the doc or guide it comes from, linked.
- Name any well-known option you dropped and the must-have it fails, in one line each, so the user can see it was considered.

## 3. Compare the options with evaluate-options

Run the **evaluate-options** skill on the shortlist, using the target, requirements and context from step 1 as its goal and context. It verifies facts and rates each option on security, cost, feasibility, reliability, operability, scalability, reversibility and best-practice alignment.

If that skill isn't available, do the same comparison inline: rate each option Good / OK / Poor per aspect with an evidence-based reason, and call out deal-breakers.

In the report, keep only the aspects where the options differ or that decide the pick, and one short reason (under ~10 words) per cell. Fold the rest into one line: "Equal on: <aspects>".

## 4. Give the recommendation

- **Why this option:** pick one and give the strongest 2–3 reasons it wins against the target and must-haves, one line each, each tied to a fact from the comparison.
- **Why not the others:** for every other shortlisted option, one line with the deciding reason it lost (the must-have it barely meets, the aspect it is Poor on, the cost it adds). Name the one condition under which it would win, only if that condition is realistic in this context.
- **Trade-off:** what the pick costs you versus the closest other option.
- List up to 5 concrete next steps to adopt it.

## 5. Draw the data flow (when it helps)

When the options change how data or requests move (new components, stores, integrations, network paths), run the **draw-data-flow** skill on the recommended option, and on the current setup too if the change is easier to see side by side. Put the diagram in the Artifact (always the Artifact version, even for simple flows). Skip it for choices that don't change the flow (e.g. picking a library or a setting).

## 6. Publish the Artifact

Publish the report as an Artifact, using the output format below as its content. Load the `artifact-design` skill (or the Artifact tool's quickstart) before writing the page, and follow it.

**Output path:** title the Artifact `research/<artifact_name>` (e.g. `research/log-retention`). Artifacts have no folders, so the path is the title. Use a short kebab-case name for the subject, with no date or status, so a re-run gets the same path.

**Update, don't duplicate:** before publishing, list the user's own Artifacts. If one already has this path, or is clearly the same kind of report on the same subject under an older title, read it, update it in place (same URL) and set its title to the path. Create a new one only if there is none.

- Recommendation at the top, so a reader gets the answer first; "Why <pick>" and "Why not the others" right after it, side by side, so the choice reads clearly without the table.
- Comparison as a real table; colour Good / OK / Poor ratings so the winner stands out.
- Data flow diagram (if any) after the options, before the comparison.
- Cite sources as links.

In the chat, give the Artifact link with a 2–3 line summary: the pick, why, and why not the closest other option.

## Output format

```
**Recommendation:** <option>

**Why <pick>**
- <reason, tied to a fact from the comparison>
- <reason>

**Why not the others**
- <B>: <deciding reason it lost> — would win if <condition, only if realistic>
- <C>: <deciding reason it lost>

**Trade-off:** <what the pick costs you vs the closest other option>

**Target:** <one sentence>
**Must-haves:** <list>
**Nice-to-haves:** <list>
**Context:** <only the facts that drive the choice>

**Options (best practice)**
- A: <name>
  - How it works: <components, as an arrow chain>
  - What we'd run: <one line>
  - Source: <link>
- B: ...
- Dropped: <option> — fails <must-have>

**Data flow** (from draw-data-flow, if relevant): <diagram of the recommended option, and current setup if useful>

**Comparison** (from evaluate-options)
| Aspect | A | B |
|---|---|---|
| Security | Good — <short reason> | OK — <short reason> |
| ... | ... | ... |

Equal on: <aspects> · Deal-breakers: <any; omit if none>

**Next steps**
1. ...

**Unconfirmed:** <claims that couldn't be verified, if any>
```

## Style

- Concise and straight to the point: no preamble, no hedging, no flattery, no recap at the end.
- Short sentences and bullets over paragraphs; one idea per line.
- Plain words: define a term once if the reader may not know it, then use it the same way throughout.
- Leave out empty sections (e.g. no Nice-to-haves, nothing Unconfirmed) instead of writing "None".
- Concrete over generic: named services, rough numbers, file paths, doc links.
- Write in the language the user has been using.
- Publish only the Artifact. Don't change files or post anything elsewhere (Slack, Jira, PRs).
