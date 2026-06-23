# GitHub Push Guide — Step by Step

This guide walks you through pushing this project to GitHub from scratch.

---

## Step 1 — Download the Files

Download all files from Claude and place them in a folder on your PC:

```
github-issue-intelligence-pipeline/
├── README.md
├── .gitignore
├── GIT-PUSH-GUIDE.md
├── workflow-1-realtime/
│   ├── README.md
│   └── workflow.json
├── workflow-2-backfill/
│   ├── README.md
│   └── workflow.json
└── screenshots/        ← Add your screenshots here later
```

---

## Step 2 — Create the GitHub Repo

1. Go to https://github.com/new
2. Fill in:
   - **Repository name:** `github-issue-intelligence-pipeline`
   - **Description:** `n8n automation pipeline — real-time GitHub issue classification with Groq AI, Google Sheets logging, and daily Gmail reports`
   - **Visibility:** Public ✓ (portfolio needs to be visible)
   - **Do NOT** check "Add README" or ".gitignore" — you already have them
3. Click **Create repository**
4. Copy the repo URL shown (e.g. `https://github.com/YOUR_USERNAME/github-issue-intelligence-pipeline.git`)

---

## Step 3 — Open Terminal / Git Bash

On Windows, right-click inside your project folder and select **"Open Git Bash here"**
(or open Command Prompt and `cd` to the folder)

---

## Step 4 — Initialize Git and Push

Run these commands one by one:

```bash
# Initialize git
git init

# Add all files
git add .

# First commit
git commit -m "feat: add GitHub Issue Intelligence Pipeline with AI classification

- Workflow 1: Real-time webhook pipeline for new issue events
- Workflow 2: Scheduled daily backfill with pagination (up to 300 issues)
- Groq Llama 3.3 70B for bug/feature/question classification
- Google Sheets integration for structured data logging
- Gmail daily summary reports
- Sanitized workflow JSONs with placeholder credentials"

# Connect to GitHub (replace with your actual URL)
git remote add origin https://github.com/YOUR_USERNAME/github-issue-intelligence-pipeline.git

# Push
git branch -M main
git push -u origin main
```

---

## Step 5 — Add Screenshots (Optional but Recommended)

Screenshots make your portfolio project 10x more impressive to clients.

Take screenshots of:
1. Workflow 1 canvas in n8n (full flow visible)
2. Workflow 2 canvas in n8n (full flow visible)
3. Google Sheets with real data (blur any private info)
4. Gmail report email received

Save them to the `screenshots/` folder, then:

```bash
git add screenshots/
git commit -m "docs: add workflow screenshots"
git push
```

---

## Step 6 — Verify on GitHub

Open your repo URL and check:
- [ ] README renders correctly with the architecture diagram
- [ ] Both workflow JSON files are present
- [ ] `.gitignore` is present
- [ ] No personal info visible (email, API keys, Sheet IDs)

---

## Step 7 — Update Existing Repo (Future Changes)

Whenever you make changes, use:

```bash
git add .
git commit -m "your message here"
git push
```

---

## Commit Message Format (Professional Standard)

Use this format for clean git history:

```
type: short description

- detail 1
- detail 2
```

Types: `feat` (new feature), `fix` (bug fix), `docs` (README/docs only), `refactor` (restructure)

Examples:
```
feat: add error handling to Groq API node
fix: resolve double-append bug with Merge node
docs: update setup guide with timezone instructions
```

---

## Placeholder Reference — What to Replace

When setting up on a new n8n instance, search the workflow JSONs for these placeholders and replace them:

| Placeholder | Replace With |
|------------|-------------|
| `YOUR_GITHUB_USERNAME` | Your GitHub username |
| `YOUR_REPO_NAME` | Your repository name |
| `YOUR_GOOGLE_SHEET_ID` | ID from your Google Sheet URL |
| `YOUR_EMAIL@gmail.com` | Your Gmail address |
| `YOUR_GROQ_CREDENTIAL_ID` | Auto-assigned by n8n after creating credential |
| `YOUR_GITHUB_CREDENTIAL_ID` | Auto-assigned by n8n after creating credential |
| `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID` | Auto-assigned by n8n after creating credential |
| `YOUR_GMAIL_CREDENTIAL_ID` | Auto-assigned by n8n after creating credential |
| `YOUR_TIMEZONE` | e.g. `Asia/Karachi`, `America/New_York` |
