---
name: explore-summarize
description: "Given a URL (web page, Slack thread, Jira ticket or GitHub PR), fetch it, follow all links found in it (for a merged PR, also the latest base branch), and produce a cited summary shaped to the content: an incident timeline (as an Artifact), a discussion summary (topic, conclusion, open items) or the key points of a long text. Use when asked to: summarize a link, explore a URL, research a page and its links."
---

# Explore & Summarize

## If the URL is a Jira ticket (`atlassian.net/browse/`)

1. `getJiraIssue` — fetch the issue details, comments, and linked issues
2. `slack_search_public_and_private` — search Slack for the ticket ID and key terms to surface related discussions
3. `searchJiraIssuesUsingJql` — search for related issues (same component, epic, or linked tickets)
4. For every web URL in the description/comments, apply the web steps below with that URL as the root

## If the URL is a Slack thread (`slack.com/archives/` or `app.slack.com`)

1. `slack_read_thread` — extract channel ID and ts from the URL (`p1234567890123456` → `1234567890.123456`)
2. `slack_search_public_and_private` — 2–3 queries on key terms/topics from the thread to find related context
3. For every web URL in the thread, apply the web steps below with that URL as the root

## If the URL is a web page

1. WebFetch the URL; extract content and all links
2. Skip: nav/footer, auth pages, social profiles, file downloads, `#anchor`-only links; cap at 20 links per page
3. WebFetch each included link; follow their links one level deeper with the same rules (GitHub PRs: use the PR steps below instead)
4. If a fetch fails, skip and note it

## If a GitHub PR is found (`github.com/<owner>/<repo>/pull/<n>`, as the root URL or anywhere above)

Use `gh`, not WebFetch (private repos fail). Keep only what relates to the topic being explored.

1. `gh pr view <url> --json title,body,state,mergedAt,baseRefName,files,comments,reviews` — the why, the decisions and the discussion
2. `gh pr diff <url>` plus review comments (`gh api repos/<owner>/<repo>/pulls/<n>/comments`) — what changed, and what reviewers raised
3. If the PR is **merged**, also read the latest base branch to find all related context:
   - Read the changed files (and code they reference that relates to the topic) on the base branch: `gh api repos/<owner>/<repo>/contents/<path>?ref=<base>` (`-H "Accept: application/vnd.github.raw"`)
   - Find later commits to those files: `gh api "repos/<owner>/<repo>/commits?sha=<base>&path=<path>&since=<mergedAt>"`
   - Find the PR of each related commit: `gh api repos/<owner>/<repo>/commits/<sha>/pulls`
   - Read those PRs with steps 1–2 for more context

## Output

First decide which kind of content it is, then use the matching format. Keep every format concise and clear: key points only, no filler.

### Incident (outage, alert, bug in prod, postmortem)

**Output path:** title the Artifact `incidents/<artifact_name>` (e.g. `incidents/checkout-5xx-v1-2-3`). Artifacts have no folders, so the path is the title. Use a short kebab-case name for the subject, with no date or status, so a re-run gets the same path.

**Update, don't duplicate:** before publishing, list the user's own Artifacts. If one already has this path, or is clearly the same kind of report on the same subject under an older title, read it, update it in place (same URL) and set its title to the path. Create a new one only if there is none.

Publish an **Artifact** with one timeline of events and actions, in time order:

| Time (JST) | Type | What happened | Why | Impact |
|---|---|---|---|---|
| 10:02 | Event | Alert fired: API 5xx > 5% | — | ~30% of checkout requests failing |
| 10:10 | Action | @alice rolled back deploy v1.2.3 | 5xx started right after v1.2.3 went out | 5xx back to baseline by 10:15 |

- One short line per row; merge minor steps
- Action rows: **Why** = the reason it was taken (evidence or hypothesis); **Impact** = what changed after it (fixed, no effect, side effects). Event rows: Why is "—" unless the cause is known
- Under the timeline: impact, root cause (or "unknown"), open follow-ups
- Give the artifact link in the chat with a 2–3 line summary

### Discussion between people or teams

Plain markdown in the chat:
- **Topic** — what is being discussed and why it came up
- **Positions** — who argued what, and why (only if views differ)
- **Conclusion** — what was decided and why
- **Unresolved** — open questions, pending actions and owners

### Long text (doc, article, spec)

Plain markdown in the chat:
- **TL;DR** — 1–2 sentences
- **Key points** — 3–7 bullets
- **Crux** — the core argument, decision or trade-off it hinges on

### Citations (all formats)

Cite inline and end with a **References** list.
- Jira: cite as `[TICKET-123 title](jira-url)`
- Slack: cite as `[#channel @author](slack-url)`
- GitHub: cite as `[repo#123 title](pr-url)`, and files on the base branch as `[path@branch](blob-url)`
- Web: cite as `[title](url)`
- Consolidate duplicate info across sources rather than repeating it
- State how many links were found vs. followed
