# Task: build the dashboard (`web/`)

You are working in a git worktree. Only edit `web/` and `docs/BUILD_LOG.md`. Another agent is building `server/` at the same time.

## Read first
1. `AGENTS.md`
2. `docs/CONTEXT.md`: judges watch a 2-minute video and look at the repo for about 5 minutes. The dashboard has to make the agent's work visible at a glance.
3. `docs/DESIGN.md`
4. `docs/API_CONTRACT.md`: use these endpoints and types **exactly**

## Tech
- `web/index.html` + `web/app.js` + `web/styles.css`. No build step, no framework. Tailwind via CDN is fine.
- Served by FastAPI at `/`. API at the same origin under `/api`.
- **Mock mode:** `?mock=1` loads fixtures from `web/mock.js`, which follow the contract types and cover the 5 demo scenarios. This way you can build right away, before the backend is ready. Without `?mock`, use the real API.

## Screens (one page with tabs)
1. **Live / Call log** (start screen): a list of calls with a big traffic light (GREEN / YELLOW / RED / PENDING / MESSAGE), number or contact name, time and the first reason. Click → detail view: all `reasons`, `flags` with quotes, `tool_results` (e.g. "Olostep: company found, official number +43…"), `briefing` and the transcript. **The reasons are the core: they show what the agent decided on its own.** Refresh every 3 s.
2. **Test call (simulator):** the 5 scenarios as buttons. Clicking one fills in number, transcript, PIN and the AI-voice option, then "Run" → `POST /api/simulate` → result as a large card with an animated traffic light. Free input is also possible. This is the demo, so it has to look good on video.
3. **Contacts & PIN:** contacts (add, delete), set the PIN (only shows whether one is set), and "Grandma called this number" (`/api/outgoing`).
4. **Settings:** names, relative and Telegram chat ID, `yellow_mode` (brief grandma or ask a relative first), notification tone.
5. **Block list:** entries with the reason; unblock; add a permanent block.

## Design
- Calm and trustworthy, large type, high contrast, readable for older people too. Colours: green #16a34a, yellow #eab308, red #dc2626.
- Header: product name + tagline "Answers unknown calls so scammers never reach grandma."
- Small "Reset demo" button (`POST /api/reset-demo`).
- Responsive (phone width too, the relative uses their phone).

## Workflow
Short plan → save it to `docs/PLAN.md` under the heading "Frontend". Build the screens in the order 2 → 1 → 3 → 4 → 5. **Commit after each screen** (`web: ...`). Don't push. When done, add 1–2 entries with the time to `docs/BUILD_LOG.md`.
