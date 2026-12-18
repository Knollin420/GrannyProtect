# API contract (frontend ↔ backend). Both sides stick to this exactly.

Base: `http://localhost:8000`. JSON everywhere. Times in ISO 8601.
Agent-only endpoints (`/api/calls/start`, `/pin`, `/flag`, `/decide`, `/api/tools/*`) need the `X-Agent-Secret` header. Dashboard endpoints don't need it (local demo).

## Types
```ts
type Decision = "GREEN" | "YELLOW" | "RED" | "PENDING" | "MESSAGE";
type Flag = { type: string; quote: string; severity: "hard" | "soft"; at: string };

type Call = {
  id: string;
  number: string;              // "+43..." or "anonymous"
  contact_name: string | null;
  started_at: string;
  decision: Decision;
  reasons: string[];           // plain-English, e.g. "Asked for a TAN"
  flags: Flag[];
  briefing: string | null;     // text read to grandma (YELLOW)
  tool_results: { tool: string; summary: string }[];
  transcript: string | null;
  pin_attempts: number;
};

type Contact = { id: string; name: string; number: string; relation: string };
type Settings = {
  grandma_name: string; grandma_number: string;
  relative_name: string; relative_telegram_chat_id: string;
  yellow_mode: "brief_grandma" | "ask_relative_first";
  notify_tone: "formal" | "friendly" | "short";
  pin_set: boolean;            // the PIN itself is never returned
};
type BlockEntry = { number: string; until: string | null; reason: string };
type Outgoing = { number: string; called_at: string };
```

## Dashboard endpoints
| Method | Path | Body | Returns |
|---|---|---|---|
| GET | `/api/calls` | | `Call[]` (newest first) |
| GET | `/api/calls/{id}` | | `Call` |
| GET | `/api/contacts` | | `Contact[]` |
| POST | `/api/contacts` | `{name, number, relation}` | `Contact` |
| DELETE | `/api/contacts/{id}` | | `{ok: true}` |
| GET | `/api/settings` | | `Settings` |
| PUT | `/api/settings` | `Partial<Settings>` | `Settings` |
| PUT | `/api/settings/pin` | `{pin}` (4–6 digits) | `{ok: true}` |
| GET | `/api/blocklist` | | `BlockEntry[]` |
| POST | `/api/blocklist` | `{number, reason, permanent: boolean}` | `BlockEntry` |
| DELETE | `/api/blocklist/{number}` | | `{ok: true}` |
| GET | `/api/outgoing` | | `Outgoing[]` |
| POST | `/api/outgoing` | `{number}` | `Outgoing` (simulates "grandma called this number") |
| GET | `/api/scenarios` | | `{id, title, number, transcript, flags}[]` (the 5 demo scenarios) |
| POST | `/api/simulate` | `{number, transcript, pin?, flags?, ai_voice?: "none"\|"possible"\|"high"}` | `Call` (full pipeline, saved to the log) |
| POST | `/api/reset-demo` | | `{ok: true}` (reseeds the demo data) |

## Agent endpoints
| Method | Path | Body | Returns |
|---|---|---|---|
| POST | `/api/calls/start` | `{number, ai_voice?}` | `{call_id, known, contact_name, recently_called, ask_pin, blocked}` |
| POST | `/api/calls/{id}/pin` | `{pin}` | `{ok, attempts_left}` |
| POST | `/api/calls/{id}/flag` | `{type, quote, severity}` | `{ok: true}` |
| POST | `/api/tools/search_company` | `{name, city?}` | `{found, summary, sources: string[]}` |
| POST | `/api/tools/search_person` | `{name, company?}` | `{found, summary, sources: string[]}` |
| POST | `/api/tools/official_number` | `{organisation}` | `{number: string \| null, source: string \| null}` |
| POST | `/api/calls/{id}/decide` | `{transcript?}` | `{decision, reasons, briefing, say_to_caller}` |
| POST | `/api/calls/{id}/relative-answer` | `{answer: "connect" \| "decline"}` | `{ok: true}` |
