---
name: browser-agent-operator
description: Safe operating playbook and prompt templates for Browser Agent / Computer Use (Claude for Chrome) to automate Google Docs drafting, WordPress publishing, email triage, shopping, reservations, and form filling.
---

# Browser Agent / Computer Use Operator Skill

## Purpose
Provide structured, reliable instructions for browser-controlling AI agents (such as Claude for Chrome / Computer Use) while minimizing risk on logged-in accounts.

## Safety Mode Selection
- **`Ask Before Acting` (Recommended Default)**: Agent proposes a step-by-step plan and requests approval before clicking submit, publishing, sending emails, or spending money.
- **`Act Without Asking` (High-Risk / Controlled Tasks Only)**: Use only for non-destructive drafting (e.g., creating a blank Google Doc and typing an article draft). Never use for financial transactions, bulk deletions, or irreversible public posts without review.

## Ready-to-Use Browser Agent Prompt Templates
1. **Google Docs Auto-Drafter**:
   > "Open a new tab, navigate to Google Docs, create a blank document titled `[Title]`, write a complete SEO article on `[Topic]` with H2/H3 headings and 1 sentence per line, and stop before sharing."
2. **WordPress Draft Publisher**:
   > "Log into my WordPress dashboard (already signed in), go to Posts -> Add New, paste the provided title and HTML/Markdown content, set category to `[Category]`, and click **Save Draft** (do NOT click Publish until I review)."
3. **Inbox Triage**:
   > "Review my unread emails from the last 24 hours, summarize urgent client inquiries in a list, and draft replies without sending them."
4. **Form & Reservation Assistant**:
   > "Fill out the booking/application form on `[URL]` using my provided details, stop at the final confirmation screen, and ask me to confirm before submitting."
