# GitHub Issue Intelligence Pipeline

An n8n automation system that monitors a GitHub repository for new issues, classifies them using AI (Groq Llama 3.3), logs structured data to Google Sheets, and sends daily email summaries — fully automated with zero manual work.

Built as a portfolio project demonstrating real-world automation engineering skills: webhook handling, pagination, rate limiting, AI enrichment, and multi-service integration.

---

## Architecture

Two workflows work together to cover all scenarios:

```
┌─────────────────────────────────────────────────────────┐
│  WORKFLOW 1 — Real-time (Webhook)                       │
│                                                         │
│  GitHub Issue Opened                                    │
│       │                                                 │
│       ▼                                                 │
│  Webhook → Extract Fields → IF (action=opened)         │
│                                   │                     │
│                                   ▼                     │
│                          Groq AI Classification         │
│                                   │                     │
│                                   ▼                     │
│                          Enrich Fields → Google Sheets  │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  WORKFLOW 2 — Backfill (Scheduled Daily)                │
│                                                         │
│  Schedule (9am daily)                                   │
│       │                                                 │
│       ▼                                                 │
│  Generate Pages (1–10)                                  │
│       │                                                 │
│       ▼                                                 │
│  GitHub API (paginated, 30 issues/page)                 │
│       │                                                 │
│       ▼                                                 │
│  Filter (valid issues only)                             │
│       │                                                 │
│       ▼                                                 │
│  Groq AI Classification                                 │
│       │                                                 │
│       ▼                                                 │
│  Enrich Fields → Merge → Google Sheets                  │
│                                   │                     │
│                                   ▼                     │
│                          Count → Gmail Report           │
└─────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| n8n | Workflow automation engine |
| GitHub Webhooks | Real-time issue event triggers |
| GitHub REST API v3 | Paginated issue fetching |
| Groq API (Llama 3.3 70B) | AI issue classification |
| Google Sheets | Structured data storage |
| Gmail | Automated daily reports |
| Cloudflare Tunnel | Local n8n webhook exposure |

---

## Google Sheets Output

| issue no | Title | Opened By | Repo | State | Created At | Action | Category | AI Summary |
|----------|-------|-----------|------|-------|-----------|--------|----------|------------|
| 42 | Login button broken | user123 | org/repo | open | 2026-06-23 | opened | bug | Login button fails on Safari due to CSS conflict |
| 43 | Add dark mode | user456 | org/repo | open | 2026-06-23 | backfill | feature | User requests dark mode theme option |

AI automatically classifies every issue into: `bug` / `feature` / `question`

---

## Project Structure

```
github-issue-intelligence-pipeline/
├── README.md
├── .gitignore
├── workflow-1-realtime/
│   ├── README.md
│   └── workflow.json          ← Import into n8n
├── workflow-2-backfill/
│   ├── README.md
│   └── workflow.json          ← Import into n8n
└── screenshots/
    ├── workflow-1-canvas.png
    ├── workflow-2-canvas.png
    └── sheets-output.png
```

---

## Setup Guide

### Prerequisites

- n8n (self-hosted or cloud)
- GitHub account with a repo
- Groq API key (free at [console.groq.com](https://console.groq.com))
- Google account (Sheets + Gmail)
- Cloudflare Tunnel (for local n8n webhook exposure)

### Step 1 — Credentials Setup in n8n

Create these credentials in n8n before importing workflows:

| Credential Name | Type | Value |
|----------------|------|-------|
| GitHub Bearer Auth | Bearer Token Auth | Your GitHub Personal Access Token |
| Groq API — Header Auth | Header Auth | Key: `Authorization`, Value: `Bearer YOUR_GROQ_KEY` |
| Google Sheets account | OAuth2 | Connect via Google OAuth |
| Gmail account | OAuth2 | Connect via Google OAuth |

### Step 2 — Google Sheet Setup

Create a new Google Sheet with these exact column headers in row 1:

```
issue no | Title | Opened By | Repo | State | Created At | Action | Category | AI Summary
```

Copy the Sheet ID from the URL:
```
https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID_HERE/edit
```

### Step 3 — Import Workflows

1. Open n8n → **Workflows** → **Import from File**
2. Import `workflow-1-realtime/workflow.json`
3. Import `workflow-2-backfill/workflow.json`
4. In each workflow, update the **Google Sheets** node with your Sheet ID
5. In Workflow 2, update the **GitHub API** node URL with your repo path
6. In Workflow 2, update the **Gmail** node with your email address

### Step 4 — Webhook Setup (Workflow 1 only)

1. Start Cloudflare Tunnel:
   ```bash
   cloudflared tunnel --url http://localhost:5678
   ```
2. Copy the generated URL (e.g. `https://abc123.trycloudflare.com`)
3. In n8n, activate Workflow 1 and copy the webhook URL
4. Go to your GitHub repo → **Settings** → **Webhooks** → **Add webhook**:
   - Payload URL: `https://YOUR-TUNNEL-URL.trycloudflare.com/webhook/git-hub`
   - Content type: `application/json`
   - Events: **Issues only**
5. Click **Add webhook**

> ⚠️ Cloudflare Tunnel URL changes every session — update the GitHub webhook each time you restart.

### Step 5 — Test

**Workflow 1 (Real-time):** Open a new issue in your GitHub repo. Check Google Sheets within seconds.

**Workflow 2 (Backfill):** Trigger manually in n8n to run immediately, or wait for 9am schedule. Check Sheets and Gmail inbox.

---

## Key Engineering Decisions

**Why two workflows instead of one?**
Webhook handles real-time new issues. Scheduled backfill catches existing open issues and handles cases where the webhook was offline.

**Why Groq over OpenAI?**
Groq's free tier with Llama 3.3 70B is sufficient for classification tasks and has no rate limit concerns for low-volume pipelines. Easily swappable to any OpenAI-compatible API.

**Why Merge node before Google Sheets in Workflow 2?**
n8n's pagination causes a double-execution bug without a Merge node in append mode. The Merge collapses all paginated results into a single batch before writing.

**Why bracket notation in IF/expressions?**
n8n's `$json.field` dot notation silently fails in certain node contexts. `$json["field"]` bracket notation is always reliable.

---

## Lessons Learned

1. IF node — always use `$json["field"]` not `$json.field`
2. Edit Fields — always use JSON mode, never Manual Mapping
3. Groq API uses POST, not GET
4. Llama `llama3-8b-8192` is decommissioned — use `llama-3.3-70b-versatile`
5. Double-append in Sheets — fix with Merge node (append mode) before Sheets node
6. Use `$('NodeName').item.json.field` to reference data from earlier nodes after AI enrichment overwrites context
7. Production executions don't show on canvas — check the Executions list
8. Cloudflare Tunnel URL changes every session — always update GitHub webhook

---

## Author

Built with n8n as part of an automation engineering portfolio.
