# Workflow 2 — Daily Backfill

Runs every day at 9am. Fetches ALL open issues from GitHub with pagination, classifies each with AI, logs to Google Sheets, and sends a Gmail summary report.

## Flow

```
Schedule → Generate Pages → GitHub API (paginated) → Filter → Groq AI → Enrich Fields → Merge → Google Sheets → Count → Gmail
```

## Nodes

| Node | Type | Purpose |
|------|------|---------|
| Schedule Trigger | Schedule | Fires daily at 9am |
| Generate Page Numbers | Code (JS) | Generates page numbers 1–10 for pagination |
| Fetch GitHub Issues | HTTP Request | GitHub API with state=open, per_page=30, paginated |
| Filter | Filter | Keeps only items with a valid issue number |
| Groq AI Classification | HTTP Request | Classifies each issue title with Llama 3.3 |
| Edit Fields | Set (JSON mode) | Merges GitHub data + AI output |
| Merge | Merge (Append) | Collapses all paginated results into one batch |
| Append row in sheet | Google Sheets | Appends all classified issues |
| Count Issues | Code (JS) | Counts total issues processed |
| Send Daily Report Email | Gmail | Sends HTML summary email |

## Pagination Strategy

Generates pages 1–10 upfront (handles up to 300 open issues). Each page fetches 30 issues from the GitHub API. The Filter node drops empty pages, so no errors if repo has fewer than 300 issues.

## Gmail Report Format

```
Subject: GitHub Issues Report — 23/06/2026

GitHub Issues Daily Report
Repo: YOUR_USERNAME/YOUR_REPO
Date: 23/06/2026
Total Open Issues: 12

[View Issues on GitHub]
```

## Setup Notes

- Update GitHub API URL with your repo path: `YOUR_USERNAME/YOUR_REPO_NAME`
- Update Gmail `sendTo` with your email address
- Update timezone in Count node if needed (default: `YOUR_TIMEZONE`)
- Credentials required: GitHub Bearer Auth, Groq Header Auth, Google Sheets OAuth2, Gmail OAuth2
- Can trigger manually for immediate run — no need to wait for schedule
