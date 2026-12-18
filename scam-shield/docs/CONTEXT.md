# CONTEXT: hackathon, judging and how we win

Read this before planning. Every decision should earn points on the criteria below.

## Event
- **Grok Build Hackathon Vienna** (SpaceXSI), Fri 18 Dec 2026, WU Wien Library & Learning Center.
- Build window 12:00–18:00. **We submit at 17:30.** Submission closes at 18:00, enforced by the server.
- Theme: "AI agents that do real work on their own. No pitch decks, just agents that work."
- Our track: **Business workflows** (agents that use tools and run whole processes on their own).

## Prizes (organizer mail, 18 Dec)
1. **Main prize:** "Build something cool". EUR 1,500. ← target
2. **Mazed challenge:** "Build something that can **see and talk**", using Mazed's audio-vision model Percept-1. EUR 1,000 + EUR 500 Mazed credits. ← **main target**
3. Shared workspace for a team and its AI coding agents. Not for us.
4. Crypto. Not for us.

## Judging (from the submission site's code)
Each judge scores 1–10 per criterion. Total = Σ weight × score.

| Criterion | Weight | What the judge reads |
|---|---|---|
| Agent capability | **30%** | "How much real work the agent does on its own, and how well it's built." |
| Usefulness & impact | 25% | "Would someone use this next week? How big is the problem?" |
| Use of Grok Build | 15% | "How well the team used Grok Build to build it." |
| Creativity | 15% | "Original idea or a fresh take on a known one." |
| Demo & pitch | 15% | "Clear story, working demo, honest about limits." |

**Rounds:** 2 judges per team score remotely, about 5 minutes each, from the submission only (18:00–19:45). The finalists pitch live at 20:00 for 3 minutes.

**What a judge sees, in this order:** name, track, one-liner (140 characters) → demo video button → repo link → "How it works" (1,000 characters) → an AI summary of our repo → the AI's repo questions with our answers → notes for judges (1,000 characters).

**The repo AI:** It reads a packed copy of the repo **once**, when we select it (~17:00), and asks 5–6 questions that point at concrete files:
- 2–3 about the agent: trigger to result, decisions without a human, tools and APIs, model choice, failure handling, where a human stays in the loop.
- 3 about Grok Build: plan mode, parallel subagents, AGENTS.md and skills, MCP, hooks, headless runs. It explicitly checks for **"a rules file or the lack of one"**.
- The README pre-fills the form. A clear README matters.

**Judges include:** Parahelp (AI support agents, expect questions on call reliability), Olostep (web data API, our verification uses it), Philips, TU Wien, cybersecurity founders (expect questions on spoofing and abuse).

## What must be visible in the repo, per criterion
| Criterion | Evidence |
|---|---|
| Agent capability | `server/rules.py` with one test per rule · tool calls (Olostep) · every decision stored with reasons and flags · fallbacks (Olostep timeout → YELLOW, never a crash) · human in the loop only at YELLOW |
| Usefulness | README: problem figure: the OeNB reports **EUR 115 million** in damage from fraud schemes in Austria, including fake-authority and grandchild tricks. Concrete user: grandma who lives alone, set up by her grandson. |
| Grok Build | `AGENTS.md`, `docs/PLAN.md` (plan mode), parallel worktrees (frontend and backend at the same time), a skill in `.grok/skills/`, a headless review, `docs/BUILD_LOG.md` with real moments and times |
| Creativity | PIN against spoofed numbers · Mazed AI-voice detection against cloned grandchild voices · ask a relative first for YELLOW calls · optional video as a hint · audio + vision together |
| Demo | `/api/simulate` + 5 seeded scenarios always work · honest limits in the README |

## Available APIs and credits (keys only in `.env`)
- **Mazed Percept-1:** full-duplex audio + vision, runs as a LiveKit participant, tool calling (55 s limit per tool, results over ~14 KB are cut). **English only.** Phone via SIP, but phone audio is narrowband, so no vision on phone calls. Has AI-caller detection.
- **Grok Build:** credits from the organizers. **xAI API key not confirmed yet.** The backend must work without it (template fallback).
- **Olostep:** 50k credits. Search API with `query` in natural language and `category` (`any` / `people` / `companies`); people or company searches cost 40 credits per hit.
- **Apify:** $50 (optional).

## Positioning
- Product for Austria/DACH. Today in English because Percept-1 is English-only. Mention that once in the README, don't repeat it everywhere.
- Our edge over phone call screeners (Pixel, iPhone): it verifies, it's built for vulnerable people and their families, and it uses the family PIN, AI-voice detection and the ask-a-relative flow.

## Honest limits (put them in the README)
- It's not 100% safe. A leaked PIN defeats it.
- Video and online checks are hints, not proof.
- Telephony on Mazed is in beta. The simulator shows the full decision logic.
- Not being found online is never enough for RED.
