# SOC_Alert_bot

> **An AI-powered, self-hosted SOC log triage & alerting pipeline built on n8n.**
> Ingest raw system logs over HTTP, let GPT-4o-mini classify their severity in the right language, archive every event to Google Sheets, and page on-call engineers via Slack — only when it actually matters.

---

## Demo

<p align="center">
  <a href="https://drive.google.com/file/d/1o6h5AwvcdFDCLQbAvrmDJXERWei_C6Qk/view?usp=sharing">
    <img src="assets/demo-thumbnail.jpg" alt="SOC_Alert_bot — click to watch the demo on Google Drive" width="820" />
  </a>
</p>

<p align="center">
  <a href="https://drive.google.com/file/d/1o6h5AwvcdFDCLQbAvrmDJXERWei_C6Qk/view?usp=sharing">
    <img src="https://img.shields.io/badge/▶_Watch_the_Demo-Google_Drive-1f6feb?style=for-the-badge&logo=googledrive&logoColor=white" alt="Watch the demo on Google Drive" />
  </a>
  &nbsp;
  <a href="assets/demo.mp4">
    <img src="https://img.shields.io/badge/⤓_Local_MP4-assets/demo.mp4-2ea44f?style=for-the-badge&logo=files&logoColor=white" alt="Local MP4 in the repo" />
  </a>
</p>

<details>
  <summary><sub>Inline player (renders on browsers that support HTML5 <code>&lt;video&gt;</code>)</sub></summary>

  <p align="center">
    <video src="assets/demo.mp4" controls width="820" muted playsinline poster="assets/demo-thumbnail.jpg">
      Your browser does not support the HTML5 video tag.
      Download the demo here: <a href="assets/demo.mp4">assets/demo.mp4</a>
    </video>
  </p>
</details>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Why this is interesting](#why-this-is-interesting)
- [Repository Layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Usage — Sending Logs via `curl`](#usage--sending-logs-via-curl)
- [Output Schema](#output-schema)
- [Security Notes](#security-notes)
- [License](#license)

---

## Overview

`SOC_Alert_bot` is a fully self-hosted automation that turns a noisy stream of system logs into structured, prioritized incidents — without a single line of glue code in production.

The entire pipeline lives inside an [n8n](https://n8n.io/) workflow (`SOC_Alert_bot.json`) and combines:

- a **`POST` Webhook** as the ingestion interface,
- a **Regex-based language router** (no keyword dictionaries, no third-party language SDKs),
- **two locale-specialized OpenAI Agents** (Japanese / English) that share a single LLM (`gpt-4o-mini`),
- a **deterministic JSON post-processor** powered by n8n Expressions,
- **Google Sheets** as a zero-ops incident database, and
- **Slack** as a real-time pager for `High` severity events only.

The result: a free-tier, vendor-light SOC triage layer that you can stand up next to your existing stack in minutes.

---

## Key Features

| # | Capability | What it actually does |
|---|------------|-----------------------|
| 1 | **Robust ingestion** | A single `POST /webhook/system-log` endpoint that accepts `application/json` with a `message` key. Any log shipper (Fluent Bit, Vector, a cron job, an app) can target it. |
| 2 | **Pure-Regex multilingual triage** | The `Language` IF node uses a Unicode range Regex (`[一-龠ぁ-んァ-ヶ]`) — **no keyword lists, no language detection libraries** — to route logs to the JP or EN AI Agent. |
| 3 | **LLM-graded severity** | Each agent classifies the event into `High` / `Medium` / `Low` and produces a Japanese one-line summary (`summary`), root cause (`reason`), and recommended next action (`action_required`). |
| 4 | **Strict JSON contract** | Agents are prompted to emit raw JSON only (no Markdown fences). The downstream nodes use `JSON.parse($json.output)` so a malformed response fails loudly instead of silently corrupting your sheet. |
| 5 | **n8n static-analysis hack** | All AI branches are merged through a single `Triage` IF node. Downstream nodes reference `$('Triage').item` instead of the un-executed sibling branch — eliminating the *"node has not yet been executed"* error that bites multi-branch n8n workflows. |
| 6 | **Forced JST timestamps** | The Google Sheets node uses `$now.setZone('Asia/Tokyo').toFormat('yyyy-MM-dd HH:mm:ss')` so timestamps are always in JST regardless of the host server's timezone (UTC, container drift, daylight saving, etc.). |
| 7 | **Append-only audit log** | Every triaged event — *including* `Medium` / `Low` — is appended to a Google Sheet with manually mapped columns (`timestamp`, `triage_level`, `summary`, `reason`, `action_required`). |
| 8 | **Selective paging** | Only `High` severity events fan out to Slack via an HTTP Request node. `Medium` and `Low` are silently archived to keep the on-call channel signal-to-noise high. |

---

## Architecture

```text
                          ┌───────────────────────────────────┐
                          │      Any log source (app, k8s,    │
                          │   Fluent Bit, cron, curl, …)      │
                          └──────────────────┬────────────────┘
                                             │  POST application/json
                                             │  { "message": "…" }
                                             ▼
                          ┌───────────────────────────────────┐
                          │  Webhook  (n8n-nodes-base.webhook)│
                          │  path: /webhook/system-log        │
                          └──────────────────┬────────────────┘
                                             ▼
                          ┌───────────────────────────────────┐
                          │  Language IF  (pure Regex router) │
                          │  /[一-龠ぁ-んァ-ヶ]/  → JP branch │
                          │  else                  → EN branch│
                          └──────────┬────────────────┬───────┘
                                     ▼                ▼
                       ┌───────────────────┐  ┌───────────────────┐
                       │  AI Agent (JP)    │  │  AI Agent (EN)    │
                       │  gpt-4o-mini      │  │  gpt-4o-mini      │
                       │  → JSON string    │  │  → JSON string    │
                       └─────────┬─────────┘  └─────────┬─────────┘
                                 └────────────┬─────────┘
                                              ▼
                          ┌───────────────────────────────────┐
                          │  Triage IF (merge + severity gate)│
                          │  JSON.parse(output).triage_level  │
                          │       == "High"  ?                │
                          └──────────┬────────────────┬───────┘
                                     │ true           │ always
                                     ▼                ▼
                       ┌───────────────────┐  ┌───────────────────────┐
                       │  HTTP Request     │  │  Append row in sheet  │
                       │  → Slack Webhook  │  │  → Google Sheets      │
                       │  🚨 CRITICAL ALERT│  │  timestamp = JST      │
                       └───────────────────┘  └───────────────────────┘
```

### Workflow nodes (from `SOC_Alert_bot.json`)

| Node | Type | Role |
|------|------|------|
| `Webhook` | `n8n-nodes-base.webhook` | `POST /webhook/system-log` ingestion |
| `Language` | `n8n-nodes-base.if` | Regex-based JP / EN routing |
| `AI Agent` | `@n8n/n8n-nodes-langchain.agent` | Japanese SOC analyst persona |
| `AI Agent1` | `@n8n/n8n-nodes-langchain.agent` | English SOC analyst persona |
| `OpenAI Chat Model_ja` / `_en` | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | `gpt-4o-mini` backing both agents |
| `Triage` | `n8n-nodes-base.if` | Merge point + `triage_level == "High"` gate |
| `HTTP Request` | `n8n-nodes-base.httpRequest` | Slack incoming webhook (Critical only) |
| `Append row in sheet` | `n8n-nodes-base.googleSheets` | JST-stamped append to the incident sheet |

---

## Why this is interesting

- **No paid SaaS in the data path.** This is **not** Datadog, **not** PagerDuty, **not** Splunk. It runs on a single self-hosted n8n instance plus three free/low-cost APIs (OpenAI, Google Sheets, Slack incoming webhook). For small teams the recurring cost is essentially the OpenAI token spend.
- **Hacks around two real n8n footguns.**
  1. **Static-analysis on un-executed branches.** When you branch with an `IF` node and reference the un-taken side downstream, n8n raises *"node has not yet been executed"* even at design time. The workflow fixes this by funnelling **both** AI Agents through the single `Triage` node and only referencing `$('Triage').item` afterwards.
  2. **Timezone drift on self-hosted servers.** Docker images, VPS hosts, and managed runtimes all disagree on the system clock. `$now.setZone('Asia/Tokyo')` forces every row to JST at write time, so your audit log stays consistent even if you migrate the host.
- **Multilingual without a language model just for detection.** A 17-character Unicode Regex replaces an entire language-detection dependency. It's deterministic, free, and runs in microseconds.
- **Separation of concerns for security data.** Slack webhook URLs, Google credentials, and the OpenAI API key never appear in code — they live in n8n credentials and a sanitized JSON template. The workflow file in this repo (`SOC_Alert_bot.json`) ships with `REPLACE_WITH_…` placeholders so it can be committed publicly without leaking secrets.
- **Production-grade JSON contract.** The agent prompt explicitly forbids Markdown code fences and pins the schema. Combined with `JSON.parse` at every consumer, a malformed LLM response surfaces as a clear node error instead of poisoning the sheet.

---

## Repository Layout

```text
.
├── README.md             ← you are here
└── SOC_Alert_bot.json    ← importable n8n workflow (secrets redacted)
```

> **Tip:** create an `assets/` folder and drop `demo.mp4` / `demo-thumbnail.png` there to populate the [Demo](#demo) section above.

---

## Prerequisites

- A reachable **self-hosted n8n** instance (Docker, Render, Railway, Fly.io, or your own VPS — anything that exposes the webhook URL).
- An **OpenAI API key** with access to `gpt-4o-mini`.
- A **Google account** with the Google Sheets API enabled, and a sheet containing the following header row:

  ```text
  timestamp | triage_level | summary | reason | action_required
  ```

- A **Slack Incoming Webhook URL** for the channel that should receive Critical alerts.

---

## Getting Started

1. **Import the workflow.**
   In n8n: *Workflows → Import from File →* select [`SOC_Alert_bot.json`](./SOC_Alert_bot.json).

2. **Wire up credentials** (these are intentionally blanked out in the committed JSON):
   - `OpenAI Chat Model_ja` and `OpenAI Chat Model_en` → your OpenAI credential.
   - `Append row in sheet` → your Google Sheets OAuth2 credential.
   - `HTTP Request` → paste your Slack incoming webhook URL into the node's `url` field, replacing `https://hooks.slack.com/services/REPLACE/WITH/YOUR_SLACK_WEBHOOK_URL`.

3. **Point the Sheets node at your spreadsheet.**
   Replace `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID` in the `Append row in sheet` node with your sheet's document ID (the long string between `/d/` and `/edit` in the URL).

4. **Activate the workflow** and copy the production webhook URL (n8n shows both a test and a production URL — use production for everything except live debugging).

---

## Usage — Sending Logs via `curl`

The Webhook expects `application/json` with a top-level `message` field. Anything else in the body is forwarded to the LLM verbatim, so feel free to enrich it with `host`, `service`, `env`, etc.

### English log

```bash
curl -X POST "https://<your-n8n-host>/webhook/system-log" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "CRITICAL: PostgreSQL primary lost quorum at 2026-05-20T13:02:11Z. Replication lag 920s. Connection pool saturated, 503s observed on /api/checkout."
  }'
```

### Japanese log

```bash
curl -X POST "https://<your-n8n-host>/webhook/system-log" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "【緊急】認証サービスから5xxエラーが多発。直近5分で SLO を逸脱、ログインが断続的に失敗しています。"
  }'
```

### Low-priority noise (will be archived to Sheets but **not** paged to Slack)

```bash
curl -X POST "https://<your-n8n-host>/webhook/system-log" \
  -H "Content-Type: application/json" \
  -d '{ "message": "INFO: nightly cache warm-up completed in 42s" }'
```

### What you should see

- A new row in your Google Sheet with a **JST** timestamp and the four AI-generated fields.
- For `High` severity only, a Slack message in the format:

  ```text
  🚨 [SOC CRITICAL ALERT]
  ■ Incident Summary: …
  ■ Root Cause: …
  ■ Recommended Action: …
  ```

---

## Output Schema

Each AI Agent returns a single JSON string with the following keys:

```json
{
  "triage_level":    "High | Medium | Low",
  "reason":          "Brief reason why this level was chosen",
  "summary":         "One-line incident summary",
  "action_required": "Concrete next step for the on-call engineer"
}
```

The same schema is appended to Google Sheets, prefixed with a JST `timestamp` column.

---

## Security Notes

- The committed `SOC_Alert_bot.json` has every secret replaced with `REPLACE_WITH_…` placeholders (Slack webhook URL, Google Sheet ID, n8n credential IDs, instance ID, version ID). **Do not commit your filled-in copy back to a public fork.**
- Treat the production Webhook URL as a low-friction secret: anyone who can reach it can spend your OpenAI tokens and write to your sheet. Put it behind a reverse proxy with a shared header, IP allow-list, or n8n's built-in Header Auth if you expose it to the internet.
- Logs are sent to OpenAI for classification. Scrub PII / customer data **before** posting to the webhook if your compliance posture requires it.

---

## License

This project is released under the MIT License. See `LICENSE` (or add one) for details.
