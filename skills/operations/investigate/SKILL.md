---
name: investigate
description: "Investigate an operational issue from a given context (alert, error, incident, Slack thread, ticket, log line, suspicious activity): find the root cause, analyze the impact and the fix, run the analyze-attack-chain skill if an attack is involved, publish a short report as an Artifact, and draft a message with the draft-msg skill. Then offer to spread out: look for similar issues elsewhere and for anything else the attacker did. Use when asked to: investigate this, find the root cause, why did this happen, why is this failing, look into this alert, debug this incident, is this an attack."
---

# Investigate

Go from a symptom to a proven root cause, its impact and the fix, in a report that takes a minute to read.

## Core rules

- **Evidence, not assumption.** Back every claim with something you read (log, metric, trace, config, code, commit). Mark the rest as Unconfirmed.
- **Read-only.** Don't change, restart, block or revoke anything. Give the user the commands to run.
- **Mask secrets and personal data** in the chat, the report and the message.
- **Urgent things first.** If the issue is still causing damage or an attack is still active, tell the user right away with the action that stops it, then continue.

## 1. Take the context

The input is whatever the user gives: a link, an alert, an error, a description, or the current conversation. Open the links in it, then pin down:

- **Symptom:** what is wrong, compared with what is expected.
- **Where:** system, environment, component.
- **When:** start, end, or still ongoing.

Ask only if a missing fact blocks the investigation, all questions in one short message.

## 2. Find the root cause

- Build a timeline: when it started, and what changed just before (deploy, config, traffic, dependency, expiry).
- List the likely causes, then check each against the evidence. Look for what would disprove it, not only what supports it.
- Follow the chain down: keep asking why until you reach the thing that, once fixed, stops it from happening again.
- The root cause must explain the whole symptom, including its timing. If it doesn't, keep looking.
- If the evidence runs out, give the most likely cause, how confident you are, and what would confirm it.

## 3. Analyze the impact and the fix

- **Impact:** who and what was affected, how much (requests, users, orders, records, money), and for how long. Say whether it is still going on.
- **Fix:** the permanent fix at the root cause, plus a temporary workaround if the fix takes time. Give the exact command or change for each.
- **Attack:** if the evidence points to an attack or a leak (e.g. probing, credential abuse, scraping, card testing, exposed secret), run the **analyze-attack-chain** skill, and use its findings for the impact and the fix.

## 4. Publish the report

Publish the output format below as an Artifact. Keep it clear and concise: conclusion first, each fact once, only what explains the cause, impact or fix.

- **Title:** `operations/<artifact_name>`, a short kebab-case name with no date or status (e.g. `operations/checkout-5xx`).
- **Update, don't duplicate:** list the user's own Artifacts first. If one already covers this issue, update it in place (same URL).
- Link the evidence (queries, dashboards, commits), and the attack chain report if there is one.

## 5. Draft the message

Run the **draft-msg** skill on the findings, with the report link in the message. Only draft it; the user sends it.

## 6. Ask whether to spread out

After the message, end with one question, and wait for the answer:

> Do you need me to spread out? I would check <where similar issues are likely>, and <what else the attacker may have done; only if there was an attack>.

If the user says yes:

1. **Similar issues:** search for the same root cause in other services, environments, accounts and repos. List where you checked and what you found.
2. **Attacker's other actions** (only if there was an attack): pivot on the attacker's identifiers (IP, ASN, user agent, account, token, session, request pattern) across other systems and a wider time window. Look for what they did before and after: recon, other targets, data read, accounts or keys created. Separate actions confirmed as theirs from ones that only look similar.
3. **Update the report** in place with the findings, and revise the root cause, impact and fix if they changed. If they did, run **draft-msg** again.

## Output format

```
**Root cause:** <one or two sentences>
**Impact:** <who/what, how much, how long>
**Status:** Ongoing / Mitigated / Resolved

**Fix**
- Permanent: <change or command>
- Workaround: <what to do until then>

**Timeline**
- <time + timezone>: <event>

**Evidence**
1. <what was checked>: <finding> (<link>)

**Attack** (only if there was one)
- <who, how, what they got>. Full report: <link>

**Spread** (only after step 6)
- Similar issues: <where>: <finding>
- Attacker's other actions: <time>: <action> (Confirmed / Possible)
- Checked, nothing found: <list>

**Unconfirmed:** <what couldn't be verified, and what would confirm it>
```

## Style

- Short sentences and bullets, one idea per line. No preamble, no recap.
- Plain words; explain a term once if the reader may not know it.
- Concrete over generic: named services, numbers, timestamps.
- Leave out empty sections.
- Write in the language the user has been using.
