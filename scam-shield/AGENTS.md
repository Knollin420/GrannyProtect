# AGENTS.md

## Project
**<Name>**: an AI call screener that protects older and vulnerable people from phone scams (fake bank staff, fake police, the "grandchild in trouble" trick, cloned voices).
Calls to grandma's number reach our Mazed Percept-1 agent first. It checks who is calling, verifies the caller with web tools and decides:
**GREEN** (transfer), **YELLOW** (transfer with a briefing, or ask a relative first) or **RED** (polite hang-up plus a notification with the reasons).
Built at the Grok Build Hackathon Vienna, 18 Dec 2026, 12:00–18:00. Target market: Austria/DACH. Today the agent speaks English, because Percept-1 is English-only.

## Stack
- Call agent: Mazed Percept-1 via LiveKit (`livekit-agents` + `livekit-plugins-mazed`, Python 3.10+) in `agent/`. Prompt in `agent/prompts/screener.md`.
- Backend: Python, FastAPI + SQLite, in `server/`. Holds the rules engine, tools API, notifications and the call log.
- Dashboard: plain HTML + JS (no build step), served by FastAPI from `web/`. Relatives set things up here and see every call with its traffic light and reasons.
- Web data: Olostep Search API (company/person checks, official phone numbers).
- LLM for the final decision text and briefings: Grok via the xAI API (OpenAI-compatible, `https://api.x.ai/v1`).
- Notifications: Telegram Bot API.

## Commands
- Install: `pip install -r requirements.txt`
- Run server and dashboard: `uvicorn server.main:app --reload --port 8000`
- Run agent: `python agent/worker.py dev`
- Test: `pytest -q`

## Layout
- `agent/`: LiveKit worker, Percept session, tool wrappers that call the server API
- `server/`: `main.py` (API), `rules.py` (decision engine, pure functions), `tools/olostep.py`, `notify.py`, `db.py`
- `web/`: `index.html` dashboard (contacts, PIN, settings, call log, block list, test-call simulator)
- `docs/CONTEXT.md`: hackathon, judging criteria, prizes, what judges see (read first)
- `docs/DESIGN.md`: decision rules (source of truth)
- `docs/API_CONTRACT.md`: exact API between web/ and server/
- `prompts/`: task prompts for the parallel worktrees (BACKEND, FRONTEND, AGENT)
- `docs/PLAN.md`: approved plan from plan mode
- `docs/BUILD_LOG.md`: how we used Grok Build, with times

## Rules for agents working in this repo
- `docs/DESIGN.md` is the source of truth for decisions. Don't invent new rules. Ask instead.
- `server/rules.py` stays deterministic and pure, and every rule has a test in `tests/test_rules.py`.
- Secrets only in `.env` (git-ignored). Never print, log or commit keys: the repo is public.
- Never store the PIN in plain text. Store a hash and compare in constant time.
- Never reveal to an unknown caller that a PIN exists.
- Don't commit or push unless asked.
- When working in parallel, edit only your own folder.
- `POST /api/simulate` must always work. It is the demo fallback without telephony.
- Every decision is saved with its reasons and the flags that caused it. The dashboard shows them.
