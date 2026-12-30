---
name: analyze-attack-chain
description: "Analyze a data leak or exposure discussed in the current conversation (leaked credential or token, public bucket or endpoint, secret in a repo or log, exposed dump or config): find out exactly what data leaked, map the attack chains an attacker could build from it, show how to break each chain and prevent it happening again, and publish the report as an Artifact. Use when asked to: analyze a leak, what was exposed, what can an attacker do with this, assess the impact of this leak, map the attack chain, how bad is this exposure, how do we prevent this."
---

# Analyze Attack Chain

Go from "something leaked" to a clear picture: what exactly is exposed, what an attacker can do with it step by step, and which fixes break those chains first.

## Core rules

- **Evidence, not assumption.** Every claim about what leaked, what it grants and whether it was used is backed by something you read (the exposed file, the config, the policy, the logs). Mark the rest as Possible.
- **Read-only.** Never use a leaked credential, not even to "test" it. Check what it grants from the owning side (its policy, scopes, expiry) with your own read access. Don't rotate, revoke or delete anything yourself: give the user the commands.
- **Never copy secrets.** Mask every secret value in the chat and the Artifact (`AKIA…XYZ1`, `ghp_…a9`, `postgres://user:****@host`). An Artifact can be shared further.
- **Chains, not lists.** A leak matters through what it leads to. Combine leaked items with each other and with what an attacker can reach anyway.
- **Clear and concise.** Answer first. Say each fact once. Keep only what changes the risk or the fix.

## 1. Find out what data has leaked

Pin down the exposure from the source itself (the repo, file, bucket, log, page or dump), not from the report about it.

- **Source:** where it was exposed and how (public repo, open bucket, verbose error page, log shipped to a third party, pasted in chat).
- **Window:** since when and until when it was exposed; whether it is **still exposed**; whether it may have been copied (indexed by search engines, forked, cached, in git history, picked up by scanners).
- **Audience:** who could see it: anyone on the internet, any logged-in user, one vendor, internal staff.
- **Items:** list every leaked item and classify it:
  - **Credential / secret:** keys, tokens, passwords, private keys, session cookies, webhook URLs. For each: what it grants (role, scopes, resources), whether it is still valid, and when it expires.
  - **Personal data:** whose data, which fields, how many records.
  - **Business data:** orders, prices, contracts, internal docs.
  - **Infra details:** hostnames, internal URLs, IPs, versions, account IDs, architecture. Low value alone; they matter as steps in a chain.
- **Signs of use:** if read access allows, check the logs for use of the leaked item during the window (cloud audit logs, access logs, auth logs, API usage). State Confirmed used / No sign of use (and what was checked) / Not checked.

If the source, window or audience can't be inferred with confidence, ask in one short message (all questions at once) before going further.

## 2. Analyze the possible attack chains

For each leaked item, and for useful combinations of them, work out what an attacker could do, step by step:

- **Chain:** entry → each step → final impact, as one arrow chain, naming the real resource at each step (e.g. leaked CI token → read repo secrets → DB password → dump `customers` table).
- **Preconditions:** what else the attacker needs (network access, a valid account, a second leaked item). A chain that needs something the attacker can't get is out; say so in one line.
- **Impact:** what the attacker ends up with (data read, data changed, money, persistence, lateral movement to other systems, outage).
- **Likelihood:** High / Medium / Low, with a one-line reason (public and automated scanners find it in minutes, vs needs internal network access).
- **Status:** Confirmed (logs show it happened), Possible (nothing blocks it), or Blocked (a control stops it; name the control).

Rank the chains by impact × likelihood. Keep the ones that matter; fold the rest into one line.

## 3. Show how to break each chain and prevent it

- **Contain now:** stop the exposure and kill what leaked: make the resource private, remove the file, revoke or rotate each credential, invalidate sessions, purge caches and history where that matters (rotating is still needed; removing from history doesn't undo a copy). Give the exact command or console step for each, for the user to run.
- **Break the chains:** for each ranked chain, name the cheapest step to cut (least privilege on the role, network restriction, MFA, short-lived credentials) and what it costs.
- **Prevent the leak:** the root cause of how it leaked and the fix for it (secret scanning / push protection, a secrets manager instead of files, bucket policy guardrails, log redaction, review rules).
- **Detect next time:** the alert or check that would have caught this sooner.
- **Obligations:** if personal data leaked, say that privacy/legal notification may be required and who should decide. Don't judge the legal question yourself.

## 4. Publish the Artifact

Publish the report as an Artifact, using the output format below as its content. Load the `artifact-design` skill (or the Artifact tool's quickstart) before writing the page, and follow it.

**Output path:** title the Artifact `security/<artifact_name>` (e.g. `security/ci-token-leak`). Never put a secret value in it. Artifacts have no folders, so the path is the title. Use a short kebab-case name for the subject, with no date or status, so a re-run gets the same path.

**Update, don't duplicate:** before publishing, list the user's own Artifacts. If one already has this path, or is clearly the same kind of report on the same subject under an older title, read it, update it in place (same URL) and set its title to the path. Create a new one only if there is none.

- Verdict at the top: severity, still exposed or not, used or not, and the top actions, so a reader gets the answer first.
- Draw each top chain as a flow (entry → steps → impact), with the step to cut highlighted.
- Leaked items and chains as real tables; colour severity, likelihood and status so the worst stands out.
- Contain-now actions as a checklist, in order.
- Mask every secret value. Cite evidence (file paths, log queries, policy names) as links where possible.

In the chat, give the Artifact link with a 2–3 line summary: severity, the worst chain, and the first action to take.

## Output format

```
**Severity:** Critical / High / Medium / Low — <one-line reason>
**Still exposed:** Yes / No · **Used by an attacker:** Confirmed / No sign (checked <what>) / Not checked

**Do now**
1. <action — command or console step, for the user to run>
2. ...

**What leaked**
- Source: <where and how> · Window: <from – to> · Audience: <who could see it>
| Item (masked) | Type | Grants / contains | Still valid |
|---|---|---|---|
| AKIA…XYZ1 | AWS key | <role>: read/write <bucket> | Yes |

**Attack chains** (ranked)
1. <name> — Impact: <what> · Likelihood: High — <reason> · Status: Possible
   - <entry> → <step> → <step> → <impact>
   - Needs: <preconditions>
   - Break it: <cheapest step to cut> — <cost>
2. ...
- Ruled out: <chain> — <what blocks it>

**Prevent it**
- Root cause: <how it leaked>
- Fix: <change>
- Detect: <alert or check that would catch it sooner>

**Obligations:** <personal data leaked → who decides on notification; omit if none>

**Unconfirmed:** <claims that couldn't be verified, if any>
```

## Style

- Concise and straight to the point: no preamble, no hedging, no recap at the end.
- Short sentences and bullets over paragraphs; one idea per line.
- Plain words: define a term once if the reader may not know it, then use it the same way throughout.
- Leave out empty sections (e.g. no Obligations, nothing Unconfirmed) instead of writing "None".
- Concrete over generic: named resources, roles, record counts, timestamps.
- Write in the language the user has been using.
- Publish only the Artifact. Don't change files or post anything elsewhere (Slack, Jira, PRs).
