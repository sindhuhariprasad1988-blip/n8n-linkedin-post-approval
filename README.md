# LinkedIn Post Approval (n8n) — Week 4 Day 2

AI drafts a LinkedIn post, a second AI reviews it, and **nothing is saved until a human approves it** by email.

![Workflow canvas](screenshots/workflow-canvas.png)

## Demo

[Watch the walkthrough video](video/LinkedIn-Post-Approval.mp4) (44s, a silent walkthrough made from the run's screenshots).

## How it works

| # | Node | What it does |
|---|------|--------------|
| 1 | **On form submission** | Web form with one required field: `Topic` |
| 2 | **Writer Agent** (+ Gemini) | Drafts the post: hook in line one, 120-150 words, one CTA, max 3 hashtags |
| 3 | **Reviewer Agent** (+ Gemini) | Scores hook, clarity and CTA out of 10, rewrites the weakest part, returns the final post only |
| 4 | **Gmail – Send and wait for response** | Emails the post with Approve / Decline buttons; the run pauses (max 1 day) |
| 5 | **If** | `{{ $json.data.approved }}` is true |
| 6 | **Google Sheets – Append row** | Only on approval: `Date | Topic | Final Post | Status` |

### Design decisions
- **Writer and Reviewer are separate agents** so the one who writes is not the one who judges.
- **Reviewer returns the rewritten post, not feedback**, so the approval email shows exactly what will be saved.
- **Decline = drop.** The false branch is left empty, so a declined post is never written.
- **Date in India time:** `{{ $now.setZone('Asia/Kolkata').toFormat('yyyy-MM-dd') }}`
- Model: `models/gemini-flash-lite-latest` (Gemini 2.5 Flash-Lite returned 404 for new users).

## Result

Approval email:

![Approval email](screenshots/approval-email.png)

Saved row in Google Sheets:

![Sheet row](screenshots/sheet-row.png)

## Run it yourself
1. Import `LinkedIn Post Approval.json` into n8n.
2. Add your own credentials: Google Gemini (PaLM) API, Gmail OAuth2, Google Sheets OAuth2 (enable the Sheets API in Google Cloud).
3. In the Gmail node, replace `your-email@gmail.com` with your address.
4. Create a sheet with header row `Date | Topic | Final Post | Status` and pick it in the Sheets node.
5. Open the form URL, submit a topic, click **Approve** in the email.

Credentials are kept in the n8n credential store and are not part of the JSON.

## Real-world use
Any "AI drafts, owner approves" job: quotations for a textile exporter, school circulars approved by the principal, daily offer posts for a showroom, lab report summaries checked by a doctor.
