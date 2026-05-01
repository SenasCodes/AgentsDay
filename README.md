# Waldyn — AI Lead Qualification & Proposal Agent

> Hackathon project — automated B2B sales pipeline powered by n8n + DeepSeek

---

## What it does

A Telegram bot that qualifies leads, books meetings, and generates branded commercial proposals — fully automated, end to end.

1. **Client sends a message** to the Telegram bot
2. **Bot qualifies the lead** through 8 conversational questions
3. **Google Meet is created** at the exact day and time the client requested
4. **DeepSeek generates a structured proposal** (3 tiers: Starter, Recommended, Full Suite)
5. **DeepSeek renders the proposal as a self-contained HTML file** with a dark-theme design
6. **The HTML file is sent to the internal Telegram group** for review

If the brief is too vague at step 4, the bot sends targeted clarification questions to the client (max 3) and retries once the answers arrive.

---

## Pipeline overview

```
Telegram message
    │
    ├─ /reset → deletes calendar event + clears state
    │
    └─ Qualification Agent (DeepSeek)
           │  8 questions, one at a time:
           │  1. Name & company
           │  2. Problem / process to automate
           │  3. How the team currently handles it
           │  4. Desired outcome
           │  5. Previous attempts / partial solutions
           │  6. Budget
           │  7. Available day → available time (two-step)
           │  8. Contact email
           │
           └─ [BOOK_MEETING] marker detected
                  │
                  ├─ Google Calendar event created at requested time
                  ├─ Google Meet link sent to client
                  │
                  └─ Generate Proposal JSON (DeepSeek)
                         │
                         ├─ Brief too vague? → ask up to 3 clarification questions
                         │                      wait for reply → retry
                         │
                         └─ Generate HTML (DeepSeek)
                                │
                                └─ Send proposal.html to internal Telegram group
```

---

## Tech stack

| Layer | Tool |
|---|---|
| Workflow orchestration | [n8n](https://n8n.io) (cloud) |
| AI model | DeepSeek (`deepseek-chat`) |
| Messaging | Telegram Bot API |
| Calendar & Meet | Google Calendar API (OAuth2) |
| Proposal rendering | DeepSeek → self-contained HTML |

---

## Key files

| File | Description |
|---|---|
| `n8n-deepseek-multi-agent-supervisor.json` | Full n8n workflow — import directly into n8n |
| `prompt.txt` | System prompt for the HTML proposal generator |
| `promptcriarproposta.txt` | Proposal API documentation reference |
| `x.jpeg` | Design reference used for the proposal UI |

---

## How to run

1. Import `n8n-deepseek-multi-agent-supervisor.json` into your n8n instance
2. Set up credentials:
   - **Telegram Bot** — create a bot via @BotFather, add as `Telegram Bot Waldyn`
   - **Google Calendar OAuth2** — connect your Google account
   - **DeepSeek** — add your API key (`sk-...`) as an HTTP header in the relevant nodes
3. Update the internal group chat ID (`-XXXXXXXXXX`) in the Telegram nodes
4. Activate the workflow
5. Send a message to your bot to start a qualification session

---

## Proposal design

The generated HTML uses a dark-theme two-column layout inspired by modern SaaS pricing pages:

- Dark background (`#0a1628`) with card panels (`#0f1f35`)
- Three tier cards (Starter / Recommended / Full Suite) with the recommended option highlighted in amber
- Module breakdown with yellow bullet dots and right-aligned pricing
- Sticky sidebar with proposal summary, total price, and key terms
- Prices formatted in European style: `25 500 €`

---

## Agents

The workflow includes a multi-agent supervisor architecture with specialised sub-agents for Support, Sales, Content, and Ops — routed automatically based on the conversation context.
