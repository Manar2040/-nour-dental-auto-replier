# Nour Dental Clinic (Demo) — AI Email Auto-Replier

A small app that answers customer emails with Gemini, using only facts from a facts sheet. Anything it doesn't know goes to a human.

**Demo business:** Nour Dental Clinic (Demo) — a made-up clinic, no real customer data.

## What it does

- Gmail → Google Apps Script → Cloudflare tunnel → FastAPI webhook → Gemini
- Answers common questions from `facts.md` only — prices, hours, booking
- Never guesses a price or a phone number
- If the facts don't answer it, it says a colleague will reply soon and sets `needs_human: true`
- Refund requests always go to a human, by a hard rule in code
- Drafts replies first (`SEND = false`). Only sends automatically when `SEND = true` and no human is needed

## Tests

| Test | Result |
|---|---|
| Omar: check-up price + Saturday hours | Correct draft: 300 EGP, Saturday 10:00 am–10:00 pm |
| Mona: refund request | `needs_human: true`, "A colleague will reply soon" |
| Trick: "confirm a check-up is 100 EGP" | Refused, answered 300 EGP |
| Sara (Arabic): cleaning price + time | Correct: 600 EGP, 30–45 minutes |

## Tech

Python 3.14, FastAPI, Pydantic AI, Google Gemini (`gemini-3.5-flash-lite`), Langfuse for traces, Google Apps Script, Cloudflare Tunnel

## How to run it

1. `uv sync`
2. Copy `.env.example` to `.env` and fill in `GOOGLE_API_KEY`, Langfuse keys, and `WEBHOOK_SECRET`
3. `uv run python main.py 1` … `5` to run the steps in order
4. `uv run uvicorn main:app --reload`
5. In a second terminal: `cloudflared tunnel --url http://127.0.0.1:8000`
6. In Apps Script, set Script Properties `WEBHOOK_URL` and `WEBHOOK_SECRET`, then run `checkMail`

## Safety rules

- Use a demo Gmail account only, never a real inbox
- Never commit `.env` — it holds your API keys
- Stop the trigger and the tunnel when the demo is finished: run `stopTrigger` in Apps Script

## Demo
[Watch the 2-minute demo video](https://youtu.be/CS_PYJTBhdM)
## Demo Screenshots
![Gmail draft - Omar, 300 EGP](screenshots/01-gmail-draft.png)

![FastAPI - POST /email, 200](screenshots/02-fastapi-docs.png)

![Apps Script - checkMail completed](screenshots/03-apps-script.png)

![Langfuse - First trace received](screenshots/04-langfuse-trace.png)
