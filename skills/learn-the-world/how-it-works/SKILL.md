---
name: how-it-works
description: "Explain how the thing discussed in the current conversation (a tool, system, feature, config, protocol or concept) works under the hood: the components involved, what happens step by step, and the underlying mechanism that makes it work. Use when asked: how does this work, what happens under the hood, what's the mechanism behind this, how does X actually do Y, explain the internals."
---

# How It Works

Explain what actually happens inside the thing, and the mechanism that makes it work.

## 1. Identify the subject

- Work out the subject from the conversation. If the user named one, use that.
- If it's unclear which one is meant, ask in one line before going further.

## 2. Fill gaps in context

Use what's already in the conversation first. Get more context only when it's needed to be correct:

- **In a repo:** read the code or config that implements it, so the explanation matches how it works here.
- **External tool/library/protocol:** check the official docs or source rather than relying on memory.

Don't invent internals. If a step can't be confirmed, say so.

## 3. Write the explanation

Use this structure:

```
**In short:** <one or two sentences: what it does and the core mechanism>

**Components:** <the 2–5 parts involved, one line each>

**Step by step**
1. <what happens first> — <which component, and why>
2. ...

**The key mechanism:** <the one idea that makes it work, e.g. caching, polling vs push, a lock, a hash, a reconciliation loop>

**Example:** <one short, concrete trace through the steps, ideally from the user's own context>
```

- Follow one typical path; skip edge cases and failure modes unless asked.
- Keep it to 3–7 steps.
- Use real-looking names and values (prefer the user's services, envs, configs), not `foo`/`bar`.
- Add a small ASCII diagram only if the flow has more than one moving part and it's clearer than text.

## Style

- Clean and concise: short sentences, no preamble, no history lessons.
- Explain the *how* and the mechanism, not every option.
- Write in the language the user has been using.
- Output as plain markdown in the chat. Don't create files or run commands that change anything.
