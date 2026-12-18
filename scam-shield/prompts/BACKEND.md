# Task: build the backend (`server/` + `tests/`)

You are working in a git worktree. Only edit `server/`, `tests/`, `requirements.txt` and `docs/BUILD_LOG.md`. Another agent is building `web/` at the same time.

## Read first
1. `AGENTS.md`
2. `docs/CONTEXT.md`: judging and why each part matters
3. `docs/DESIGN.md`: the decision rules (source of truth)
4. `docs/API_CONTRACT.md`: implement it **exactly**, because the frontend depends on it

## Plan first
Make a short plan and save it to `docs/PLAN.md` under the heading "Backend". Then build in this order, run the tests, and **commit after each step** (`server: ...`). Don't push.

1. **Skeleton:** FastAPI app `server/main.py`, SQLite `server/db.py` (tables from DESIGN.md §3), static files from `web/` at `/`, CORS open, `.env` via python-dotenv.
2. **Rules engine `server/rules.py`:** pure functions, no I/O. It covers every step in DESIGN.md §1: AI voice (high → RED even for contacts; possible → soft flag), PIN for contacts (max 3 attempts → RED `pin_failed_known_number`), recently called (7 days → PIN optional, otherwise screening with a positive signal), unknown numbers (never mention the PIN, PIN said on their own → GREEN), hard flags → RED, otherwise YELLOW, GREEN only via the PIN. Each decision returns plain-English `reasons`. Write `tests/test_rules.py` with **one test per rule**, plus the 5 scenarios from DESIGN.md §5.
3. **`/api/simulate` + `/api/scenarios` + `/api/reset-demo`:** seed data for the 5 scenarios. The seed contains grandma, a grandson "Max" as a contact, PIN 4711 (store only the hash), an outgoing call to the plumber yesterday, and a relative. The simulator extracts flags from the transcript with simple keyword rules (TAN, transfer, gift card, cash, "don't tell", urgency…), and optionally with Grok, and runs the full pipeline. **This must work without any API key.**
4. **Dashboard CRUD endpoints** from the contract.
5. **Agent endpoints** (`/api/calls/*`), protected by `X-Agent-Secret`.
6. **Olostep tools `server/tools/olostep.py`:** search API (`query` in natural language, `category` = `any` / `people` / `companies`). 8 s timeout. On error or a missing key → `{found: false, summary: "check unavailable"}`, never an exception. A failed check never leads to RED.
7. **Briefing text:** Grok via the xAI API (`https://api.x.ai/v1`, OpenAI-compatible, key `XAI_API_KEY`) writes a short, calm briefing for grandma and the reasons in plain English. Without a key → a template text.
8. **Notifications `server/notify.py`:** Telegram (`TELEGRAM_BOT_TOKEN`) for RED and YELLOW `ask_relative_first`, in the tone from the settings. Without a token → log only, no crash.

## Quality
- Type hints, small functions, docstrings on the rules.
- `pytest -q` must pass before every commit.
- Never log keys or the PIN.
- When done, add a section "Backend" to `README.md` with commands and an endpoint overview, and add 2–3 entries with the time to `docs/BUILD_LOG.md` (what Grok Build did, one moment where it helped or got in the way).
