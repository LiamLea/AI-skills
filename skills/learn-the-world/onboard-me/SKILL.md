---
name: onboard-me
description: "Onboard the user to the topic, system or project discussed in the current conversation, assuming they know nothing about it: the background, the problem, the key terms and the current state. For a system, runs every skill in the AI-skills `skills/system` folder, then explains the architecture from an overview perspective, how clients get in and the business flow, linking to each full report. For a project (work with an end), explains the goal, scope, plan, status and the systems it changes. Publishes the explanation as an Artifact, unless a few sentences in the chat are enough. Use when asked to: onboard me, get me up to speed, give me the context, I'm new to this, I know nothing about this, explain this system, explain this project, walk me through this codebase."
---

# Onboard Me

Take the user from knowing nothing about the topic to being able to follow it and join the discussion.

For a quick explanation of one concept or config, `how-to-understand` is enough. Use this skill when the user needs the whole picture: the background, the problem and the alternatives too.

## 1. Identify the subject

- Work out the subject from the conversation: a discussion, ticket, incident, proposal, concept, technique, system or project. If the user named one, use that.
- Decide the type:
  - **System**: something that keeps running or being used, with no planned end, e.g. a service, platform, app or codebase.
  - **Project**: temporary work that ends once a specific result is delivered, e.g. a migration, an upgrade or a feature rollout.
  - **Topic**: anything else, including a concept or technique.
- To tell a system from a project, ask "when is it done?": a project has an answer, a system doesn't. Go by that, not by the word used: people often call a codebase or system a "project".
- For a topic about one part of a system, use the topic format and explain only the parts of the system it needs.
- If it's unclear which subject is meant, ask in one line before going further.

## 2. Gather context

Use what's already in the conversation first, then fill the gaps.

**Topic:** read the links, tickets, threads, PRs and docs it refers to. Look for what started it, who is involved, what was decided and what is still open. For a concept or technique, check the official docs or source rather than relying on memory, and look for how the user's own repos use it.

**System:** always explore it; don't explain from the name or README alone.

1. **Purpose:** read the README, docs, design docs and `CLAUDE.md`/`AGENTS.md` for what the system is for and its business terms.
2. **List the system skills.** They are the folders in [skills/system](https://github.com/LiamLea/AI-skills/tree/main/skills/system). Always look them up, since more get added:
   ```sh
   curl -fsS https://api.github.com/repos/LiamLea/AI-skills/contents/skills/system | jq -r '.[] | select(.type == "dir") | .name'
   ```
   If the lookup fails, use the installed skills whose Artifact path is `system/<system_name>/...`, and say the list may be incomplete.
3. **Run every one of them**, in full, including publishing its own Artifact.

Settle the system name, boundary and environment once and use the same ones in every skill, so the reports match. Reuse what one skill found in the next instead of exploring again. For a large codebase, run the skills in parallel subagents and keep only the findings and Artifact links.

If a skill isn't installed, read its `SKILL.md` from that folder and follow it. If it can't finish, explore that part yourself as far as the page needs, and say which report is missing. If a skill finds nothing to report (e.g. no client-facing endpoints), say so in one line.

**Project:** read the proposal or design doc, the epic and its tickets, the PRs and the discussion threads.

1. **Goal:** why it was started, and what must be true for it to be done.
2. **Scope and plan:** what's in and out, the milestones, dates and owners.
3. **Status:** what has actually shipped. Check merged PRs and the code or config, not only ticket status.
4. **Systems it changes:** explore only the parts the project touches, enough to explain before and after.

Where docs and code disagree, trust the code and say so. Don't invent background, reasons or components: mark anything inferred as `(unverified)`.

## 3. Write the explanation

**Publish it as an Artifact by default.** Load the `artifact-design` skill (or the Artifact tool's quickstart) before writing the page, and follow it. Answer in the chat only when a few sentences are enough to explain the whole subject; then skip the formats below.

**Output path:** title the Artifact `system/<system_name>/<artifact_name>` for a system, or `onboarding/<artifact_name>` for a topic or project (e.g. `system/shop/onboarding`). Artifacts have no folders, so the path is the title. Use a short kebab-case name for the subject, with no date or status, so a re-run gets the same path.

**Update, don't duplicate:** before publishing, list the user's own Artifacts. If one already has this path, or is clearly the same kind of report on the same subject under an older title, read it, update it in place (same URL) and set its title to the path. Create a new one only if there is none.

Go from the big picture to the details, and define each term before using it. Use these formats for the page:

### Topic

```
**In short:** <one or two sentences: what this is about and why it matters>

**Background:** <what exists today and how it got here, only what's needed to follow the problem>

**Key terms**
- <term>: <plain-words meaning>

**The problem:** <what's wrong or needed, who is affected, what happens if nothing is done>

**Where it stands:** <what's been decided or tried, what's still open>

**Example:** <one concrete scenario that shows the problem>
```

For a **concept or technique**, replace **Where it stands** with:

```
**How it works:** <the core mechanism in a few steps>

**When to use it:** <where it fits, where it doesn't, and the main alternatives>
```

For a **technique** (something the user would apply, e.g. blue-green deployment), also follow the `how-to-use` skill and use its walkthrough in place of **Example**. Put it in the same Artifact.

### System

```
**In short:** <what the system does, for whom, and the problem it solves>

**Key terms**
- <business or technical term>: <plain-words meaning>

**Architecture**
<overview diagram>
- <component>: <what it's responsible for> (<directory or file>)

**How clients get in:** <who connects, through which main endpoints, and what is in front of the workload>

**Business flow:** <the main flow, named by what the user achieves, e.g. "A customer places an order">
1. <who does what, and what happens in business terms> — <component> (<file:line>)
2. ...

**Where to start reading:** <3–5 files or docs, in order, and what each one teaches>

**Full reports**
- [<Artifact title>](<link>): <what it answers>
```

- This page is the starting point; the system skills' reports hold the details. Summarize their findings and link to them, don't copy their tables and full diagrams. If a report covers something the sections above don't, add a short section for it.
- **Architecture** is the overview: the 3–8 main components, how they connect and what they depend on. Leave out internal classes and helpers.
- **Business flow** is told from the user's or business's side first, and the code second. Cover the main flow; list other important flows in one line each.

### Project

```
**In short:** <what the project delivers, for whom, and why now>

**Background:** <the situation or problem that started it>

**Key terms**
- <term>: <plain-words meaning>

**Done when:** <the result that ends the project>

**Scope:** <what's in, and what's explicitly out>

**What changes**
<before/after diagram, when the architecture or data flow changes>
- <system or component>: <before> → <after>

**Plan and status** (as of <date>)
| Milestone | Status | Owner | Target date |
|---|---|---|---|

**Risks and open questions:** <what could block or delay it, and what's undecided>

**After it ends:** <who owns and runs what it leaves behind>

**Where to start reading:** <3–5 docs, tickets or PRs, in order, and what each one teaches>
```

- Explain an affected system only as far as the project needs; offer a separate onboarding for the whole system.
- If the end result, an owner or a date isn't defined anywhere, say so instead of guessing: a newcomer needs to know that.

For every type, drop any section that has nothing useful to say.

## 4. Draw it when it helps

Follow the `draw-data-flow` skill when the flow crosses several components, or words alone make it hard to follow. Skip it for a topic where no data moves.

Put the diagrams in the same Artifact, as inline SVG, next to the section they explain; don't publish them separately (the system skills' own reports are the exception). For a system, always draw the architecture overview, and draw the business flow too if it's complex. For a project that changes the architecture or data flow, draw before and after.

## 5. Reply in the chat

With an Artifact, reply with only its link and the **In short** lines; don't repeat the page. For a system, also list the links to the full reports. Either way, end with one line naming the 2–3 parts most worth digging into next, so the user can pick one.

## Style

- Clear and concise: it should be readable in about 5 minutes. Depth comes from follow-up questions.
- Assume no prior knowledge: spell out acronyms and avoid unexplained jargon, but don't talk down.
- Explain *why* something exists before *how* it works.
- When a term, mechanism or step is hard to grasp from words alone, add a minimal, real-world example right next to it: one scenario that really happens in practice, cut down to only what shows the point (1–3 lines), with no `foo`/`bar` placeholders. Skip it where the explanation is already clear.
- When comparing things, compare the essential difference, not the surface ones. Say what each one fundamentally does differently (the mechanism, the responsibility or the trade-off) and what that changes for the user, before any differences in syntax, naming or feature lists. E.g. for a queue vs. a pub/sub topic: "each message is handled by one consumer" vs. "every subscriber gets its own copy", not "SQS is polled, SNS pushes".
- Use the real names from the code, docs or discussion, so the user recognizes them later.
- Write in the language the user has been using.
- Don't change any code or infra; this is for explanation only.
