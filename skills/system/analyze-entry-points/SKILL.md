---
name: analyze-entry-points
description: "Map how clients get into a system: given a system name, repo, domain or other info about it, explore its infra and code, list every client-facing endpoint and its path routes, and draw every component a request goes through (DNS, CDN, WAF, load balancer, gateway, proxy) until it reaches the workload. Publishes the result as an Artifact. Use when asked to: analyze entry points, list the endpoints or routes of a system, what is exposed to clients, how does a request reach this service, which components are in front of this workload, map the ingress path."
---

# Analyze Entry Points

Answer two questions about a system: **where can clients get in**, and **what does a request go through before it reaches the workload**.

Stop at the workload: what happens behind it (databases, queues, other services) is out of scope.

## 1. Identify the system

- Take whatever the user gives: a system name, repo, domain, URL, namespace, cloud account or doc. If they gave nothing, use the system discussed in the conversation; if there is none, ask.
- Cover one environment, production by default, and say which one.
- If the name matches several systems, ask in one line before going further.

## 2. Explore

Start from what the user gave and follow it in both directions: from the domain inwards to the workload, and from the workload outwards to the domain. An entry point found from only one side is a gap to resolve.

- **Infra code:** Terraform, k8s manifests, Helm, GitOps config. Look for DNS records, CDN distributions, WAF rules, load balancers and listeners, API gateways, Ingress / Gateway / HTTPRoute, Services, tunnels, serverless function URLs, public buckets.
- **App code:** router registration, gRPC/GraphQL schemas, OpenAPI specs, reverse proxy config (nginx, Envoy), middleware that checks auth. Client code (web, mobile) shows which hosts and paths are really called.
- **Live state**, if there is read access: cloud and cluster read APIs, `dig`, access logs or traces. Use it to confirm what the code says and to find things created by hand.
- **Docs:** README, runbooks, architecture docs, for names and intent.

Search in parallel where possible. For a large system, delegate the infra and the code side to separate subagents and keep only the findings.

Rules:

- **Read-only.** Don't change anything, scan ports, guess paths or send requests that could write data.
- **Evidence for everything.** Each endpoint, route and hop has a source (`file:line`, resource name or command). Mark anything inferred as `(unverified)`. Where code and live state disagree, trust the live state and say so.
- **Don't copy secrets** (origin-verify headers, API keys, tokens) into the output.

## 3. List the endpoints and routes

**Client-facing** means anything outside the system can connect to it: browsers, mobile apps, partner servers, webhooks from third parties, staff using an admin console. Include non-HTTP entries too (WebSocket, gRPC, SFTP, MQTT). Leave out service-to-service endpoints.

For each endpoint, find:

- **Access:** Public, Restricted (IP allowlist, mTLS) or Private (VPN only).
- **Routes:** which path goes to which workload. Rules exist at several layers (CDN behaviors, load balancer rules, gateway routes, app router), so combine them, apply the match order, and note any path rewrite.
- **Description:** what each route is for, in one short line: what the caller does or gets there, e.g. "Create and list customer orders". Every route needs one, including static files, health checks, redirects and catch-alls. Take it from the handler code, API spec or docs, not just the path name; if only the name suggests it, mark it `(unverified)`.
- **Auth:** what checks the caller, and at which hop.

Group routes by prefix when they share a workload, auth and purpose (`/api/orders/*`), and split out the ones that differ. If one line can't describe a group, split it. If a list is shortened, say how many routes were left out and where the full list is.

## 4. Draw the request path

Use the `draw-data-flow` skill to draw the flow, with the client as the start and the workload as the end. Always draw it for the Artifact (step 5), even when the flow is simple.

Draw every component in between, in order, by its real name. Include the ones that are easy to miss: WAF, TLS termination, auth proxy, sidecar, k8s Service.

- Endpoints that share the same path share one diagram; draw a separate one only where the components differ.
- Branch where routing splits, and label each branch with its host or path.
- Label an arrow with protocol and port only where it changes, e.g. where TLS ends.

Example of what the diagram should show (in the Artifact, draw it as inline SVG):

```
(Browser / App)
   | HTTPS 443
   v
[CloudFront: shop-cdn] -- WAF: shop-waf
   |-- /static/* --> [(S3: shop-assets)]
   |-- /*
   v
[ALB: shop-public]  TLS ends here
   | HTTP 8080
   v
[Envoy Gateway: shop-gw]
   |-- /api/*   --> [Service: shop-api]   --> [Deployment: shop-api]
   |-- /admin/* --> [Service: shop-admin] --> [Deployment: shop-admin]
```

## 5. Publish the Artifact

Always publish the result as one Artifact, with the output format below as its content. Load the `artifact-design` skill (or the Artifact tool's quickstart) before writing the page, and follow it.

**Output path:** title the Artifact `system/<system_name>/<artifact_name>` (e.g. `system/shop/entry-points`). Artifacts have no folders, so the path is the title. Use a short kebab-case name for the subject, with no date or status, so a re-run gets the same path.

**Update, don't duplicate:** before publishing, list the user's own Artifacts. If one already has this path, or is clearly the same kind of report on the same subject under an older title, read it, update it in place (same URL) and set its title to the path. Create a new one only if there is none.

- Put the diagram in the same Artifact; don't publish it separately.
- Use real tables, and colour **Access** so public endpoints stand out.

In the chat, reply with only the link and the **In short** lines.

## Output format

```
**In short:** <how many endpoints, how clients reach them, which workloads serve them> (<environment>)

**Endpoints**
| Endpoint | Used by | Access | Entry component | Source |
|---|---|---|---|---|
| https://shop.example.com | Browser, app | Public | CloudFront shop-cdn | <file:line> |

**Routes**
| Endpoint | Path | Description | Workload | Auth | Source |
|---|---|---|---|---|---|
| shop.example.com | /api/orders/* | Create and list customer orders | shop-api | JWT, checked in shop-api | <file:line> |

**Request path**
<diagram>
1. <component>: <what it does to the request: terminates TLS, filters, routes, rewrites, checks auth> (<source>)
2. ...

**Worth noting:** <only what matters: a route with no auth, a way around the CDN/WAF, code and live state that disagree, a route to nothing>

**Not checked:** <what couldn't be accessed or confirmed>
```

## Style

- Clear and concise: the tables and the diagram carry the answer. Don't repeat them in prose.
- Leave out empty sections and columns, but never the route **Description**.
- Use the names from the code and infra, so the user can find them.
- Write in the language the user has been using.
