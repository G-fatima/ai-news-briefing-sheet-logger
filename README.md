# AI News Briefing & Sheet Logger

[![n8n](https://img.shields.io/badge/Workflow-n8n-EA4B71?logo=n8n&logoColor=white)](#workflow-architecture)
[![Search](https://img.shields.io/badge/Search-Tavily-2563EB)](#stack)
[![LLM](https://img.shields.io/badge/LLM-Groq-F55036)](#stack)
[![Storage](https://img.shields.io/badge/Log-Google%20Sheets-34A853?logo=googlesheets&logoColor=white)](#google-sheets-schema)

An automated **n8n** workflow that runs every morning at **09:00 AM (Asia/Karachi)** to fetch recent AI development news, filter out fallback/no-news runs, deliver a digest via Gmail, and log each story as its own row in Google Sheets.

## Workflow Overview

![AI News Briefing & Sheet Logger Workflow](./images/workflow-overview.png)

## Problems Solved
- **Saves manual curation time:** Automates daily search, summarization, and email delivery without opening tabs every morning.
- **Cuts duplicate noise:** Exposes a `past_news_log` Google Sheets tool to the AI Agent and uses a `Has new news?` `If` node to skip logging fallback messages.
- **Cleaner sheet tracking:** Splits digests into individual stories so each item is stored as its own row instead of one giant wall of text.
- **Lower API overhead:** Replaces paid Perplexity/OpenAI research steps with Tavily + Groq + Google Sheets.

## Architecture & Flow
1. **Schedule Trigger** — Fires daily at `09:00 Asia/Karachi`.
2. **Search the web (Tavily)** — Pulls recent AI news items and source URLs.
3. **AI Agent (Groq Chat Model + `past_news_log`)** — Summarizes stories, includes source links, and checks past entries.
4. **Send a message (Gmail)** — Sends the **Daily AI News Digest** email.
5. **Has new news? (If)** — Blocks logging when the output contains `"No notable AI development news"`.
6. **Split news items (Set) & One row per news item (Split Out)** — Separates multi-item digests into individual records.
7. **Append row in sheet (Google Sheets)** — Writes each story to the log sheet.

## Google Sheets Schema
Create a spreadsheet (e.g., `AI News Log`) with `Sheet1` using these headers:

| Date | Headline | Summary |
| :--- | :--- | :--- |
| `2026-12-24` | Short cleaned headline | 1–2 sentence summary + source URL |

## Setup
1. Import [`workflow.json`](./workflow.json) into **n8n**.
2. Create the Google Sheet above and connect it to both `past_news_log` and **Append row in sheet**.
3. Add credentials for **Tavily**, **Groq**, and **Gmail**.
4. Set your recipient email and schedule timezone, then publish/activate the workflow.

## Example Output Screenshots
| Email Digest | Logged Sheet Rows |
| :---: | :---: |
| ![Email Digest Example](./images/email-digest.png) | ![Google Sheet Log Example](./images/sheet-log.png) |

## Known Limitations
- **Best-effort deduplication:** Tool-based checks depend on the LLM calling `past_news_log`; rare repeats can still happen.
- **Formatting caveat:** Plain-text Gmail sends can show literal `**` markdown markers unless HTML formatting is enabled.

## Repo Contents
- `workflow.json` — Exported n8n workflow (credentials stripped)
- `README.md` — Project documentation
- `assets/workflow-overview.png` — Canvas screenshot
- `assets/email-digest.png` — Sample Gmail output
- `assets/sheet-log.png` — Sample Google Sheets rows
