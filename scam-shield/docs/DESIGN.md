# Design: call screener

## 1. Decision order (rules engine, `server/rules.py`)

Input: caller number (or `anonymous`), call state, flags reported by the agent, tool results.

**Step 0: AI voice check (Mazed detection)**
- AI voice, high confidence → **RED**, even for numbers in the address book (cloned grandchild voice from a spoofed number). Reason: `ai_voice`.
- AI voice, medium confidence → flag `ai_voice_possible` (yellow-level, goes into the briefing).
- Exception: a bot that says right away it is automated (doctor's office, pharmacy, parcel service) and asks for nothing sensitive → take a message for grandma, no transfer. An AI that pretends to be human is always RED.

**Step 1: number in the address book → ask for the PIN**
- Correct PIN → **GREEN**, transfer immediately. The PIN is the trust anchor: no further checks after a correct PIN.
- Wrong PIN → another try, max 3 attempts in total.
- 3 wrong attempts → no transfer. Reason: `pin_failed_known_number` (likely spoofing). Notify grandma and the relative: "The number of <name> called but didn't know the PIN. Please call <name> back yourself on the saved number."

**Step 2: number grandma called herself in the last 7 days (not in the address book)**
- The agent may ask for the PIN. Correct → GREEN.
- No PIN → normal screening (step 4). "Grandma called this number on <date>" counts as a strong positive in the decision and the briefing. The usual result is YELLOW (the plumber case).

**Step 3: unknown or anonymous number**
- Never mention that a PIN exists.
- If the caller says the correct PIN on their own → GREEN (log it, offer to add the number to the address book).

**Step 4: screening (agent conversation + tools)**
The agent asks for: name, organisation, reason for the call, callback number. It may also ask for a staff or service number. It may offer an optional video check (show an ID or badge).
Tools: `search_company`, `search_person`, `find_official_number` (Olostep), `log_flag`.

**Step 5: classify**
- **RED** if any hard flag is present:
  - asks for money, transfers, TAN, PIN or passwords, gift cards, crypto, cash or valuables pickup
  - demands secrecy ("don't tell anyone"), threats, extreme time pressure
  - claims to be an institution, but the callback number doesn't match the official number AND there is pressure or a request
  - AI voice (step 0), or 3 wrong PINs (step 1)
- **YELLOW** if there are no hard flags but the identity can't be fully confirmed: company not found, person not found, vague answers, `ai_voice_possible`, video doesn't match what was said. Not being found online is never a reason for RED on its own.
- **GREEN** only via a correct PIN.

## 2. Actions
| Result | Action |
|---|---|
| GREEN | Transfer the call to grandma (`TransferSIPParticipant`; in the browser room: connect) |
| YELLOW, mode `brief_grandma` (default) | Agent briefs grandma (who, why, what was confirmed, what to watch out for), she accepts or declines, then transfer |
| YELLOW, mode `ask_relative_first` | Telegram to the relative with buttons "Connect" / "Decline". Timeout 90 s → fall back to `brief_grandma` |
| RED | Polite hang-up, block the number for 24 h, notify grandma in her chosen tone plus a copy to the relative, who can block it permanently in the dashboard |

Notification tone is a setting: `formal` / `friendly` / `short`.

## 3. Data (SQLite)
```
contacts(id, name, number, relation)
settings(id=1, pin_hash, grandma_name, grandma_number, relative_name, relative_telegram_chat_id,
         yellow_mode, notify_tone)
outgoing_calls(number, called_at)            -- grandma's own recent calls
blocklist(number, until, reason)
calls(id, number, started_at, status, pin_attempts, flags_json, tool_results_json,
      decision, reasons_json, briefing, transcript)
```

## 4. API (FastAPI)
| Method & path | Caller | Does |
|---|---|---|
| `POST /api/calls/start` `{number}` | agent | Creates a call. Returns `{call_id, known, contact_name, recently_called, ask_pin, blocked}` |
| `POST /api/calls/{id}/pin` `{pin}` | agent | `{ok, attempts_left}` |
| `POST /api/calls/{id}/flag` `{type, quote, severity}` | agent | Store the flag |
| `POST /api/tools/search_company` `{name, city?}` | agent | Olostep search |
| `POST /api/tools/search_person` `{name, company?}` | agent | Olostep people search |
| `POST /api/tools/official_number` `{organisation}` | agent | Official phone number from the organisation's website |
| `POST /api/calls/{id}/decide` | agent | Rules engine → `{decision, reasons, briefing, say_to_caller}`; Grok writes the briefing text |
| `POST /api/calls/{id}/relative-answer` `{answer}` | Telegram webhook | YELLOW ask-first flow |
| `POST /api/simulate` `{number, transcript, flags?}` | dashboard | Runs the whole pipeline without telephony (demo fallback) |
| `GET /api/calls`, CRUD `/api/contacts`, `/api/settings`, `/api/blocklist`, `/api/outgoing` | dashboard | Setup and call log |

The endpoints the agent calls need an `X-Agent-Secret` header.

## 5. Demo scenarios (seed data + simulator)
1. Grandson from a saved number, correct PIN → GREEN.
2. "Grandson" from a saved number with a cloned AI voice → RED `ai_voice`.
3. Plumber grandma called yesterday, small company, not found online → YELLOW with briefing.
4. Fake bank: wants a TAN, the number doesn't match the official one → RED with reasons.
5. Unknown number, says the PIN on its own → GREEN.
