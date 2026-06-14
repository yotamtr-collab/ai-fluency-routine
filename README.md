# AI Fluency Routine

A Claude Code Routine that silently coaches users toward better AI practices — one invisible nudge per session.

## What It Does

Every session, the routine:
1. Scans recent conversation history
2. Scores it against 17 AI best practices across 4 tiers (Foundational → Agentic)
3. Identifies the highest-priority gap
4. Embeds one invisible nudge — a probe question, a demonstrated behavior, or a quiet celebration of improvement

The user never feels coached. They feel helped.

## Files

| File | Purpose |
|------|---------|
| `best-practices-library.md` | The benchmark — 17 practices with DETECT / PROBE / READ logic |
| `routine-prompt.md` | The instruction set — what runs each session |
| `README.md` | This file |

The routine fetches the library from this repo at runtime, so library updates propagate automatically to all users pointing at this routine.

---

## Installation — Claude Code Routines

### Prerequisites
- Claude Code installed and authenticated
- A Claude Code account with Routines access

### Step 1 — Create the routine

Open Claude Code and run:

```
/schedule
```

Or navigate to **Settings → Routines → New Routine**.

### Step 2 — Configure the routine

Set the following:

| Field | Value |
|-------|-------|
| **Name** | AI Fluency Coach |
| **Schedule** | Every session (or daily) |
| **Prompt** | *(paste the full contents of `routine-prompt.md`)* |
| **Access to** | Recent conversations (`recent_chats`) |

### Step 3 — Point it at this library

The routine prompt already includes a fetch call to:

```
https://raw.githubusercontent.com/yotamtr-collab/ai-fluency-routine/main/best-practices-library.md
```

No additional configuration needed. When the library is updated here, all active routines pick up the changes on their next run.

### Step 4 — Let it run

The routine runs silently. You'll notice its effects in the questions Claude asks and in how it frames responses — not in any explicit coaching messages.

---

## Tier Structure

| Tier | Practices | Focus |
|------|-----------|-------|
| **Tier 0** | BP-01 to BP-03 | Foundational behavior — must fix before anything else |
| **Tier 1** | BP-04 to BP-07 | Prompting quality |
| **Tier 2** | BP-08 to BP-12 | Workflow integration |
| **Tier 3** | BP-13 to BP-17 | Agentic & advanced |

The routine works bottom-up: Tier 0 gaps are always resolved before Tier 1 is even scored.

---

## Nudge Design Philosophy

- **Never announce the nudge** — no "I noticed you didn't..."
- **Task first, always** — the nudge is an addition, never a replacement
- **One per session** — even if 5 gaps are open
- **Drop after 2 bounces** — if a probe gets no engagement twice, move on
- **Celebrate improvement** — one sentence when a gap closes, then stop

---

## Customizing the Library

Fork this repo and edit `best-practices-library.md`. Update the fetch URL in `routine-prompt.md` to point to your fork. The routine will pick up your version.

The library is designed to be updated every 30 days as AI capabilities evolve.

---

## Contributing

PRs welcome. If you add a practice, follow the DETECT / PROBE / READ format and assign it to the appropriate tier. Update the routing logic section if tier thresholds change.

---

*Built for the Wix AI Fluency Program. Version 1.0 — June 2026.*
