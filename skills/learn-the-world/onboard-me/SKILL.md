---
name: onboard-me
description: "Onboard the user to the topic or project discussed in the current conversation, assuming they know nothing about it: the background, the problem, the key terms and the current state. For a project, explores the codebase and docs, then explains the architecture from an overview perspective and the business flow. Publishes the explanation as an Artifact, unless a few sentences in the chat are enough. Use when asked to: onboard me, get me up to speed, give me the context, I'm new to this, I know nothing about this, explain this project, walk me through this codebase."
---

# Onboard Me

Take the user from knowing nothing about the topic to being able to follow it and join the discussion.

For a quick explanation of one concept or config, `how-to-understand` is enough. Use this skill when the user needs the whole picture: the background, the problem and the alternatives too.

## 1. Identify the subject

- Work out the subject from the conversation: a discussion, ticket, incident, proposal, concept, technique, system or project. If the user named one, use that.
- Decide the type: a **project** (a repo, service or system with code) or a **topic** (anything else, including a concept or technique). For a topic about one part of a project, use the topic format and explain only the parts of the project it needs.
- If it's unclear which subject is meant, ask in one line before going further.

## 2. Gather context

Use what's already in the conversation first, then fill the gaps.

**Topic:** read the links, tickets, threads, PRs and docs it refers to. Look for what started it, who is involved, what was decided and what is still open. For a concept or technique, check the official docs or source rather than relying on memory, and look for how the user's own repos use it.

**Project:** always explore it; don't explain from the name or README alone.

1. **Purpose:** README, docs, design docs, `CLAUDE.md`/`AGENTS.md`.
2. **Shape:** top-level directories, entry points (`main`, routes, consumers, cron jobs), build and deploy config.
3. **Dependencies:** databases, queues, caches, other services and third parties, from the config, manifests or client constructors.
4. **Business flow:** find the main thing users do with it, then follow that one flow through the code from start to end.

For a large codebase, delegate the exploration to a subagent and keep only the findings.

Where docs and code disagree, trust the code and say so. Don't invent background, reasons or components: mark anything inferred as `(unverified)`.

## 3. Write the explanation

**Publish it as an Artifact by default.** Load the `artifact-design` skill (or the Artifact tool's quickstart) before writing the page, and follow it. Answer in the chat only when a few sentences are enough to explain the whole subject; then skip the formats below.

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

### Project

```
**In short:** <what the project does, for whom, and the problem it solves>

**Key terms**
- <business or technical term>: <plain-words meaning>

**Architecture**
<overview diagram>
- <component>: <what it's responsible for> (<directory or file>)

**Business flow:** <the main flow, named by what the user achieves, e.g. "A customer places an order">
1. <who does what, and what happens in business terms> — <component> (<file:line>)
2. ...

**Where to start reading:** <3–5 files or docs, in order, and what each one teaches>
```

- **Architecture** is the overview: the 3–8 main components, how they connect and what they depend on. Leave out internal classes and helpers.
- **Business flow** is told from the user's or business's side first, and the code second. Cover the main flow; list other important flows in one line each.
- Drop any section that has nothing useful to say.

## 4. Draw it when it helps

Follow the `draw-data-flow` skill when the flow crosses several components, or words alone make it hard to follow. Skip it for a topic where no data moves.

Put the diagrams in the same Artifact, as inline SVG, next to the section they explain; don't publish them separately. For a project, always draw the architecture overview, and draw the business flow too if it's complex.

## 5. Reply in the chat

With an Artifact, reply with only its link and the **In short** lines; don't repeat the page. Either way, end with one line naming the 2–3 parts most worth digging into next, so the user can pick one.

## Style

- Clear and concise: it should be readable in about 5 minutes. Depth comes from follow-up questions.
- Assume no prior knowledge: spell out acronyms and avoid unexplained jargon, but don't talk down.
- Explain *why* something exists before *how* it works.
- When a term, mechanism or step is hard to grasp from words alone, add a minimal, real-world example right next to it: one scenario that really happens in practice, cut down to only what shows the point (1–3 lines), with no `foo`/`bar` placeholders. Skip it where the explanation is already clear.
- When comparing things, compare the essential difference, not the surface ones. Say what each one fundamentally does differently (the mechanism, the responsibility or the trade-off) and what that changes for the user, before any differences in syntax, naming or feature lists. E.g. for a queue vs. a pub/sub topic: "each message is handled by one consumer" vs. "every subscriber gets its own copy", not "SQS is polled, SNS pushes".
- Use the real names from the code, docs or discussion, so the user recognizes them later.
- Write in the language the user has been using.
- Don't change any code or infra; this is for explanation only.
