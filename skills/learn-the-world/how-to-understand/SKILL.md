---
name: how-to-understand
description: "Help understand the concept, config, setting or feature discussed in the current conversation. For a concept: what it is, why it's needed and how it works. For a config or setting: what it is and what happens with it versus without it. Uses one simple real-world example. Use when asked: help me understand this, what is this for, why do we need this, what does this config do, what if we remove it, explain this concept."
---

# How To Understand

Explain why the thing exists: for a concept, what it is, why it's needed and how it works; for a config, what changes when it's there or not.

## 1. Identify the subject

- Work out the subject from the conversation: the concept, config option, setting, feature or pattern. If the user named one, use that.
- If it's unclear which one is meant, ask in one line before going further.

## 2. Fill gaps in context

Use what's already in the conversation first. Get more context only when it's needed to be correct:

- **In a repo:** read the config or code where it's set, so the explanation matches how it's used here.
- **External tool/library:** check the official docs for its actual behavior and default value rather than relying on memory.

For a config, "without it" means the default behavior when it's unset or removed. Confirm that default; don't guess. If it can't be confirmed, say so.

## 3. Write the explanation

Pick the format by the kind of subject. If it's both (e.g. a feature you turn on with a config), use the config format.

### Concept or knowledge

For an idea, pattern, protocol or term (e.g. idempotency, eventual consistency, mTLS):

```
**What it is:** <one or two sentences, plain words>

**Why it's needed:** <the problem it solves, and what goes wrong without it>

**How it works:** <the core mechanism in 2–4 short steps or sentences>

**Example:** <a short, concrete scenario, ideally from the user's own context>

**Analogy:** <one line comparing it to an everyday thing, only if it makes the idea clearer>
```

### Config, setting or feature

For something you set, enable or remove (e.g. a Terraform argument, a k8s field, a feature flag):

```
**What it is:** <one or two sentences: what it controls and the problem it solves>

|                | With it          | Without it (default) |
|----------------|------------------|----------------------|
| <aspect 1>     | <what happens>   | <what happens>       |
| <aspect 2>     | ...              | ...                  |

**Example:** <the same scenario twice, once with it and once without, so the difference is obvious>
```

- Keep the table to 2–4 rows: only the differences that matter (behavior, failure mode, cost, security, performance).
- Use real-looking names and values (prefer the user's services, envs, configs), not `foo`/`bar`.

## Style

- Clear and concise: short sentences, no preamble, no history lessons.
- Explain the *why*, not every option or edge case.
- Write in the language the user has been using.
- Output as plain markdown in the chat. Don't create files or run commands that change anything.
