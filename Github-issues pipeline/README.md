# Workflow 1 — Real-time Issue Pipeline

Triggers instantly when a new issue is opened on GitHub. Classifies it with AI and logs it to Google Sheets.

## Flow

```
Webhook → Extract Fields → IF (action=opened) → Groq AI → Enrich Fields → Google Sheets
```

## Nodes

| Node | Type | Purpose |
|------|------|---------|
| Webhook | Webhook | Receives GitHub issue events via POST |
| Edit Fields | Set (JSON mode) | Extracts issue_no, title, opened_by, repo, state, created_at, action |
| If | IF | Filters to `action = opened` only — ignores edits/closes |
| HTTP Request — Groq AI | HTTP Request | Sends title to Llama 3.3 for classification |
| Edit Fields — Enrich | Set (JSON mode) | Merges AI output (category, ai_summary) with issue data |
| Append row in sheet | Google Sheets | Appends one row per issue |

## Webhook Configuration

- Path: `git-hub`
- Method: POST
- Response mode: Immediately (200 OK)
- GitHub event: Issues only

## AI Prompt

```
System: You are an issue classifier. Classify the given GitHub issue title 
into exactly one category: bug, feature, or question. Then write a one-line 
summary. Respond in this exact format:
Category: bug
Summary: one line summary here

User: {issue title}
```

## Setup Notes

- Activate workflow before setting up GitHub webhook
- Webhook URL format: `https://YOUR-TUNNEL.trycloudflare.com/webhook/git-hub`
- Update GitHub webhook URL every session (Cloudflare URL rotates)
- Credential required: GitHub Bearer Auth, Groq Header Auth, Google Sheets OAuth2
