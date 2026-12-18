# Task (optional, for a third teammate): the Mazed agent worker (`agent/`)

Only edit `agent/`. Read `AGENTS.md`, `docs/CONTEXT.md`, `docs/DESIGN.md` and `docs/API_CONTRACT.md` (agent endpoints) first.

1. `agent/worker.py`: a LiveKit agent with `livekit-agents` + `livekit-plugins-mazed`. Use `mazed.realtime.RealtimeModel` as the LLM of an `AgentSession`. Instructions come from `agent/prompts/screener.md` (fill in the variables).
2. Tools as function tools, each calling our backend with the `X-Agent-Secret` header: `start_call`, `check_pin`, `log_flag`, `search_company`, `search_person`, `find_official_number`, `decide`. Each tool returns in under 55 s and short text (< 14 KB).
3. **Order: browser video room first** (a LiveKit room, the caller joins via a web link, so vision works). Then telephony: read the caller number from the SIP participant attribute `sip.phoneNumber`; GREEN → `TransferSIPParticipant` to `grandma_number`.
4. If Mazed provides an AI-voice detection result, pass it to `start_call` as `ai_voice`.
5. Commit after each working step (`agent: ...`). Run `/skillify` after the first successful test call → skill `test-call`.
