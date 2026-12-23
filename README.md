# BusinessFlow AI

BusinessFlow AI is a demo that sorts customer inquiries with keyword rules, drafts a reply from an approved policy, and lets a person approve or escalate it before an outcome is logged.

Small teams drown in repetitive inquiries. This project shows one way to keep a human decision in that loop.

[![CI](https://github.com/Bamaboy101/businessflow-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/Bamaboy101/businessflow-ai/actions/workflows/ci.yml)
[![Browser acceptance](https://github.com/Bamaboy101/businessflow-ai/actions/workflows/e2e.yml/badge.svg)](https://github.com/Bamaboy101/businessflow-ai/actions/workflows/e2e.yml)
[![Frontend deploy](https://github.com/Bamaboy101/businessflow-ai/actions/workflows/pages.yml/badge.svg)](https://github.com/Bamaboy101/businessflow-ai/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg">
  <img src="docs/diagrams/architecture-light.svg" alt="Architecture diagram: GitHub Pages serves a React page, which calls a Cloudflare Worker where an edge guard passes allowed requests to Hono routes that use rules and policies in code and read and write Cloudflare D1">
</picture>

**Live application:** https://bamaboy101.github.io/businessflow-ai/ (open it in any browser; no login and no installation).

| Service | Address |
|---|---|
| Frontend | https://bamaboy101.github.io/businessflow-ai/ |
| Backend API base | `https://businessflow-api.marketmesh-api.workers.dev` |
| API health | https://businessflow-api.marketmesh-api.workers.dev/api/health |

> Use synthetic inquiries only. Do not submit real customer data. No email is sent and no CRM is changed.

## Contents

* [What it does](#what-it-does)
* [Quick start](#quick-start)
* [How it works](#how-it-works)
* [Security and data isolation](#security-and-data-isolation)
* [Test evidence](#test-evidence)
* [Project layout](#project-layout)
* [Status and next steps](#status-and-next-steps)
* [License](#license)

## What it does

| Step | Behaviour |
|---|---|
| Intake | Takes a synthetic inquiry and assigns sales, billing, escalation or support by keyword matching |
| Urgency | Marks the inquiry high when it mentions words such as refund, fraud or manager |
| Draft | Quotes the approved policy for billing and escalation inquiries with its source id; other categories are reported as having no matching policy |
| Decision | A person chooses Approve Reply or Escalate; the choice is recorded with actor, reason and timestamp |
| Activity log | Writes a sandbox entry for each decision, visible only to the same anonymous session, and still there after a reload |

Classification and drafting are deterministic. No language model is called or claimed.

## Quick start

These commands were run in a fresh clone with Node 24 and npm 11, and all succeeded. CI uses Node 22.

```bash
git clone https://github.com/Bamaboy101/businessflow-ai.git
cd businessflow-ai/apps/api
npm ci
npm test            # unit tests
npm run build       # typecheck
```

To serve the frontend, run this from the repository root (also run and checked):

```bash
python3 -m http.server 5173 --directory apps/web
```

**Note:** `apps/web/index.html` points at the deployed Worker, so a locally served page reads and writes the live demo database. To use a local API, change `API_BASE` in that file. The Worker accepts browser calls from ports 5173 and 4173 on `localhost`, and port 5173 on `127.0.0.1`.

### Local API (not verified)

The bundled Cloudflare runtime did not start on the macOS 12 machine used for checking, so these two commands are **not verified**. Run them from `apps/api`.

```bash
npx wrangler d1 execute businessflow-db --local --file=schema.sql
npx wrangler dev    # API on http://localhost:8787
```

### Browser acceptance tests (not verified locally)

These run against the deployed public URL by default, so they create records in the live demo. They were not run locally; GitHub Actions runs them.

```bash
cd e2e
npm ci
npx playwright install chromium
APP_NAME=businessflow-ai WORKER_BASE=https://businessflow-api.marketmesh-api.workers.dev npx playwright test
```

Screenshots are written to `e2e/screenshots/`.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/sequence-dark.svg">
  <img src="docs/diagrams/sequence-light.svg" alt="Sequence diagram: the page submits an inquiry through the edge guard, which can reject it with 413 or 429; the routes store it, save a draft, and after a person approves or escalates, record the decision; unknown inquiries get 404, a missing actor gets 400, and a failed database write still returns 200">
</picture>

<details>
<summary><b>React page</b> (<code>apps/web/index.html</code>)</summary>

A single self contained file that loads React and Tailwind from public CDNs. There is **no build step**, so the committed file is exactly what is served. It keeps the session id in `localStorage`, shows a banner when a request fails, and offers the Approve Reply and Escalate buttons once a draft exists.
</details>

<details>
<summary><b>Edge guard</b> (<code>apps/api/src/guard.ts</code>)</summary>

Runs before every route. It resolves the session, sets CORS and safety headers, adds the `session_id` column to the data tables when missing, rejects oversized bodies and throttles busy sessions.
</details>

<details>
<summary><b>Routes</b> (<code>apps/api/src/index.ts</code>)</summary>

| Route | Purpose |
|---|---|
| `GET /api/health` | Health check |
| `GET /api/inquiries`, `GET /api/inquiries/:id` | List or read this session's inquiries |
| `POST /api/inquiries` | Classify and store an inquiry |
| `POST /api/draft` | Build and store a draft for an inquiry |
| `POST /api/inquiries/:id/decide` | Record a decision and a sandbox activity entry |
| `GET /api/policies`, `GET /api/policies/:topic` | Read the approved policies |
| `GET /api/decisions`, `GET /api/sandbox`, `GET /api/metrics` | Read this session's decisions, activity and queue counts |
</details>

<details>
<summary><b>Classification and drafting</b></summary>

Each category has a list of keywords matched as substrings. The category with the most matches wins. A tie goes to the earlier one in the order sales, billing, escalation, support, and no match means support. A draft is chosen by matching the category name to a policy topic, so only the billing and escalation policies are ever cited. Sales and support drafts say that a human agent will review the inquiry and are flagged with one unsupported claim. See also the [grounding and safety notes](docs/grounding-safety.md).
</details>

<details>
<summary><b>Storage</b> (Cloudflare D1, <code>apps/api/schema.sql</code>)</summary>

Tables hold inquiries, drafts, decisions, sandbox activity and policies. The routes serve policies from constants in the code.
</details>

<details>
<summary><b>Deployment and CI</b> (<code>.github/workflows</code>)</summary>

| Workflow | Purpose |
|---|---|
| `pages.yml` | Publishes `apps/web/index.html` to GitHub Pages and verifies that the *published* HTML references the Worker |
| `ci.yml` | API typecheck (`tsc --noEmit`) and unit tests (`vitest`) with committed lockfiles |
| `e2e.yml` | Headless Chromium against the **live public URL**, after each frontend deploy and on a daily schedule; uploads screenshots, a Playwright report and network and console diagnostics |

Frontend deployment is deliberately separate from backend tests, so a failing test can never take the public site down.
</details>

Technologies: React (CDN) and Tailwind standalone frontend, a Cloudflare Worker (Hono) and Cloudflare D1.

## Security and data isolation

* **Anonymous sessions.** The Worker issues an opaque UUID session id; the browser stores it in `localStorage` and sends it as `x-demo-session`. Records are stamped with that id and reads of them are filtered by it, so two different browsers do not see each other's records, while a reload keeps your own history. Anyone holding a session id can read that session's records.
* **Rate limiting.** 120 requests per minute per session; exceeding it returns `429` with `Retry-After`. The counter lives in one Worker instance and a caller that sends no session id gets a new one, so this is a light brake and not a quota.
* **Request size ceiling.** Bodies whose declared length is above 512 KiB are rejected with `413`.
* **CORS allowlist.** Only the published GitHub Pages origin and local development origins receive `Access-Control-Allow-Origin`.
* **Input validation.** Write endpoints check for their required fields and return `400` with a JSON error.
* **No secrets in the frontend.** The published HTML contains no API keys, tokens or credentials.

## Test evidence

| Check | Result |
|---|---|
| API typecheck and unit tests (`ci.yml`) | 4 unit tests, covering `apps/api/src/classify.ts` |
| GitHub Pages deployment (`pages.yml`) | Publishes `apps/web/index.html` and verifies that the *published* HTML references the Worker |
| Browser acceptance (`e2e.yml`) | Headless Chromium, desktop (1440×900) and mobile (Pixel 7), against the live public URL |
| Screenshots | 14 PNGs (desktop and mobile) uploaded as Actions artifacts, kept for 30 days |
| Session isolation | Checked by the browser test with two independent browser contexts |
| Persistence after reload | Checked by the browser test against the deployed Worker |

A recorded browser acceptance run: https://github.com/Bamaboy101/businessflow-ai/actions/runs/43515496851

All runs, Playwright HTML reports, screenshots and diagnostics: https://github.com/Bamaboy101/businessflow-ai/actions

## Project layout

```text
apps/api/        Cloudflare Worker: routes, guard, classifier, schema, unit tests
apps/web/        single page frontend
e2e/             Playwright acceptance tests
docs/            safety notes and diagrams
n8n/             example n8n workflow (inactive)
screenshots/     early interface captures
wrangler.toml    Worker and D1 configuration
```

## Status and next steps

The demo is deployed and usable. It is a sandbox, not a production support system. Known gaps:

* **No real actions.** Approvals write to the sandbox activity log only.
* **Failed writes are silent.** Database errors are logged and the route still answers successfully.
* **The decision gate is in the page.** The decide route does not require a draft, accepts repeated decisions, and treats a missing `approved` value as an escalation.
* **Queue state never changes.** Inquiries stay `queued` after a decision.
* **Refund and shipping policies are never cited** by the draft route.
* **Tests miss the deployed classifier.** The unit tests import `classify.ts`, while the Worker uses its own copy inside `index.ts`.
* **Leftover files.** `docker-compose.yml` and `apps/api/Dockerfile` do not match the current code and are not expected to work. The n8n workflow targets a local port the Worker does not use by default and contains email steps. The model keys listed in `.env.example` are not read by any code.

Sensible next steps follow from that list: one shared classifier with tests on the routes, visible write errors, a draft requirement and state update on decide, and policy lookup that reaches all four policies.

## License

[MIT](LICENSE)
