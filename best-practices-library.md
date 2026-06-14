# AI Best Practices Library
## Wix AI Fluency Routine — Benchmark & Recommendation Engine
### Version 1.0 | June 2026

---

## How This Library Works

Every best practice has three operational fields:

- **DETECT** — what to look for in conversation history (measurable from `recent_chats`)
- **PROBE** — a light, natural question to ask when behavior is invisible
- **READ** — how to interpret the response and whether to keep nudging or drop it

Practices are organized in four tiers. The routine should always address lower-tier gaps before higher-tier ones — no point nudging someone toward agents if they're still restarting every session.

---

## TIER 0 — Foundational Behavior
*These are prerequisites. If gaps exist here, skip all higher tiers.*

---

### BP-01 · Context at Session Start
**Standard:** The user provides relevant background before making a request — who they are, what project this belongs to, what the output should look like.

**DETECT:**
- Scan first message in each conversation
- Flag: starts with a bare task ("write me X", "make a list of") with no context
- Flag: same context re-explained across multiple sessions that could have been persistent
- Score: % of sessions where first message has context vs. bare task

**PROBE (if invisible):**
> "I noticed you often jump straight into requests — do you usually work with a project file or running context, or do you prefer to set context each time?"

**READ:**
- "I have a CLAUDE.md / skill / memory" → already advanced, drop BP-01, flag for BP-12
- "I just explain it each time" → active gap, continue nudging toward persistent context
- No response / deflects → low priority, check again in 2 cycles

---

### BP-02 · Output Definition
**Standard:** The user specifies what the output should look like — format, length, audience, tone — before asking for it.

**DETECT:**
- Look for phrases like "as a bullet list", "in plain English for non-technical audience", "max 3 paragraphs", "formatted as a table"
- Flag: long tasks with no output specification
- Flag: user corrects format *after* receiving output (signals they had a spec but didn't share it)

**PROBE (if invisible):**
> "When you ask me to write something, do you usually have a format in mind — or do you prefer I make a judgment call?"

**READ:**
- "I usually just see what you give me" → gap, start embedding output spec suggestions
- "I correct it if it's wrong" → gap variant — nudge toward upfront spec
- "I always specify" → drop, move up

---

### BP-03 · Iterative Refinement vs. Restart
**Standard:** The user builds on responses within a conversation rather than starting a new chat for each variation.

**DETECT:**
- Count average turns per conversation
- Flag: many short 1–2 turn conversations on similar topics
- Flag: user restarts and re-explains the same context (detectable by similar first messages)

**PROBE (if invisible):**
> "Do you tend to keep working in the same conversation when something needs adjusting, or start fresh?"

**READ:**
- "I start fresh" → active gap, explain context carry-over value
- "Depends on the task" → partial, probe what drives the choice
- "I always continue" → drop

---

## TIER 1 — Prompting Quality
*These separate capable users from functional ones.*

---

### BP-04 · Constraint Specification
**Standard:** The user proactively states what *not* to do, what to avoid, or what constraints apply — not just what they want.

**DETECT:**
- Look for negative framing in prompts: "don't include", "avoid", "not more than", "no jargon", "without using bullet points"
- Flag: absence of any constraints on complex creative or analytical tasks
- Flag: user corrects constraint violations *after* receiving output

**PROBE:**
> "When you're building something complex, do you usually tell me what to avoid, or do you prefer to correct it after?"

**READ:**
- "I correct after" → gap, nudge toward upfront constraints
- "I try to specify" → check if it actually shows in history

---

### BP-05 · Example-Driven Prompting
**Standard:** The user provides examples of what good output looks like — especially for writing, formatting, or tone-sensitive tasks.

**DETECT:**
- Look for "like this:", "for example:", "similar to X", pasted examples in prompts
- Flag: repeated tone corrections that could have been prevented by an example
- Flag: creative tasks with no reference point given

**PROBE:**
> "When you need a specific tone or style, do you usually give me an example, or describe it in words?"

**READ:**
- "I describe it" → gap, explain that examples outperform descriptions by a large margin
- "I give examples sometimes" → partial, encourage consistency

---

### BP-06 · Role and Persona Framing
**Standard:** The user assigns Claude a role or expert framing when it would improve output quality ("act as a senior product manager reviewing this spec").

**DETECT:**
- Look for "act as", "you are a", "from the perspective of", "as an expert in"
- Flag: complex analytical tasks with no framing
- Flag: tasks where the target audience matters but isn't specified

**PROBE:**
> "Do you ever frame me as a specific expert or role before asking a technical question?"

**READ:**
- "No, I just ask" → gap, show an example of role framing improving output
- "Sometimes" → probe which cases, help generalize the pattern

---

### BP-07 · Step-by-Step Reasoning Requests
**Standard:** For complex analytical or planning tasks, the user explicitly requests step-by-step reasoning rather than just the conclusion.

**DETECT:**
- Look for "think step by step", "walk me through", "reason through this", "what's your logic"
- Flag: complex decisions or analyses where only a conclusion was requested
- Flag: user pushing back on reasoning quality (signals they wanted visible reasoning but didn't ask)

**PROBE:**
> "When you ask me to analyze something complex, do you usually ask me to show my reasoning, or just give you the answer?"

**READ:**
- "Just the answer" → gap, explain reasoning requests improve output quality
- "Depends" → probe which tasks — help them build a rule

---

## TIER 2 — Workflow Integration
*These separate strategic users from capable ones.*

---

### BP-08 · Persistent Memory and Preferences
**Standard:** The user has configured memory rules, custom instructions, or skill files that carry preferences across sessions — so they don't re-explain the same things repeatedly.

**DETECT:**
- Visible in memory system (check `userMemories` in context)
- Look for repeated preference statements across sessions ("always respond in English", "I work in VS Code", "format as a Word doc")
- Flag: same preference stated 3+ times across different sessions

**PROBE:**
> "Have you set up any memory rules or custom instructions so I remember things about how you work?"

**READ:**
- "No, what's that?" → high-value gap, explain memory system and offer to set it up now
- "I have some" → check what's there, look for gaps
- "Yes, fully set up" → drop, move to BP-09

---

### BP-09 · Artifact and File Usage
**Standard:** The user creates reusable artifacts, downloads files, and builds outputs that persist beyond the conversation — rather than leaving everything in chat.

**DETECT:**
- Look for file creation requests, artifact usage, "save this as", "create a document"
- Flag: long structured outputs (tables, reports, templates) left as inline chat responses
- Flag: user asking for the same structure repeatedly (signals they didn't save the last one)

**PROBE:**
> "When I produce something useful — a template, a structured doc — do you usually save it somewhere, or keep it in the chat?"

**READ:**
- "Keep it in chat" → gap, explain artifact persistence and reuse value
- "Sometimes save" → help build a consistent habit around what's worth saving

---

### BP-10 · Tool and Integration Usage
**Standard:** The user connects Claude to external tools (Drive, Calendar, Slack, search) rather than copying and pasting data manually into chat.

**DETECT:**
- Look for tool calls in session history (Drive search, Calendar lookup, web search)
- Flag: user pasting in content that could have been fetched directly
- Flag: user describing a data source they manually copied from

**PROBE:**
> "When you need information from your Drive or calendar, do you ask me to look it up directly, or do you copy-paste it in?"

**READ:**
- "Copy-paste" → high-value gap — show them the integration exists
- "Didn't know I could" → immediately demonstrate, high engagement likely
- "I use it sometimes" → probe which tools they've connected

---

### BP-11 · Multi-Session Project Continuity
**Standard:** The user maintains a handoff artifact (status note, decision log, next steps) that lets new sessions resume cleanly without re-explaining.

**DETECT:**
- Look for session-open searches ("search past chats"), references to previous work
- Flag: user re-explaining a project that has appeared in 3+ prior sessions
- Flag: sessions that end mid-task with no closure artifact

**PROBE:**
> "For ongoing projects — do you have a way to pick up where we left off, or do you usually re-explain the context?"

**READ:**
- "Re-explain" → active gap, offer to create a status note right now for any open project
- "I search past chats" → partial, probe if it's reliable or hit-or-miss
- "I have a project file" → advanced, drop

---

### BP-12 · Skill and Custom Instruction Usage
**Standard:** The user has built or installed skills that encode reusable workflows — so complex tasks can be triggered with one phrase rather than re-prompted each time.

**DETECT:**
- Check available skills in environment
- Look for skill invocations in session history
- Flag: repeated long prompts that could have been encoded as a skill
- Flag: user manually walking through a process they've done identically before

**PROBE:**
> "Are there workflows you run regularly — like building a specific type of doc, or following a specific process — that you've encoded as a skill or saved prompt?"

**READ:**
- "No, what's a skill?" → high-value gap for tech-savvy users
- "I have some skills" → check which, look for gaps in coverage
- "Yes, fully built out" → drop, move to Tier 3

---

## TIER 3 — Agentic & Advanced
*These separate multipliers from strategic users. Only probe these after Tier 0–2 gaps are addressed.*

---

### BP-13 · Automated Workflows (Routines)
**Standard:** The user has built at least one automated workflow that runs without manual initiation — scheduled tasks, event-triggered actions, or recurring scans.

**DETECT:**
- Not directly visible in chat history (routines run outside claude.ai)
- Look for: discussions about automation, Claude Code, scheduling, Routines
- Flag: the user manually does something every week that could clearly be automated

**PROBE (embed naturally when a recurring task comes up):**
> "You've mentioned doing this weekly — have you looked at automating it with Claude Code Routines? It runs on Anthropic's infrastructure, no laptop needed."

**READ:**
- "What's that?" → high-value gap, explain Routines, offer to help set one up
- "I looked at it but didn't set it up" → probe the blocker — usually setup friction
- "I have some running" → ask what they run, look for gaps in coverage
- No response → drop for this cycle, try again next

---

### BP-14 · Agent Design and Delegation
**Standard:** The user designs multi-step agentic tasks — breaking complex goals into sub-tasks and delegating them to Claude with appropriate checkpoints, rather than doing them manually step by step.

**DETECT:**
- Look for agentic task patterns: "do X, then Y, then Z and report back"
- Look for sub-agent language: "handle this end to end", "don't stop until done"
- Flag: user manually sequencing steps that Claude could chain autonomously
- Flag: user doing a 10-step process in 10 separate messages instead of one compound prompt

**PROBE (when a multi-step task comes up):**
> "This is a multi-step workflow — do you want me to run the whole thing end to end, or would you prefer to check in at each step?"

**READ:**
- "Check in at each step" → not a gap necessarily — probe if it's a trust issue or a preference
- "End to end" → already advanced, look for quality of task design
- "I didn't know I could do end to end" → active gap, demonstrate

---

### BP-15 · Output QA and Verification
**Standard:** The user actively verifies AI output — not just reading it but checking logic, math, sources, and internal consistency — especially before using it in high-stakes contexts.

**DETECT:**
- Look for explicit verification requests: "check your math", "verify this", "are you sure", "cite your source"
- Look for user catching errors (good sign — means they're checking)
- Flag: high-stakes outputs (documents, decisions, numbers) with no verification step
- Flag: user trusting long outputs without any pushback

**PROBE (after delivering a complex output):**
> "Do you usually verify outputs like this before using them, or do you have a QA step?"

**READ:**
- "I just use it" → active gap for high-stakes work, introduce verification habits
- "I read through it" → partial, help them build a faster verification framework
- "I have a QA process" → probe what it is — good material for a skill

---

### BP-16 · Capability Discovery and Frontier Awareness
**Standard:** The user actively explores new AI capabilities — new model releases, new tools, new features — and evaluates whether they apply to their workflow. They don't stay frozen at the capability level they first learned.

**DETECT:**
- Look for questions about new capabilities, model comparisons, feature exploration
- Look for use of recently-released capabilities (Claude Code Routines, MCP connectors, etc.)
- Flag: user using the same small set of features across 40+ sessions with no expansion
- Flag: user asking "can you do X?" where X is a basic capability that's been available for a year

**PROBE (once per cycle, at natural moment):**
> "Is there something you've wanted to do with AI but weren't sure was possible? I can tell you if it exists."

**READ:**
- Lists something that already exists → immediate demonstration, high engagement
- "I didn't know about [recent feature]" → good signal, introduce frontier updates as a habit
- "I keep up pretty well" → probe how — good model for others

---

### BP-17 · Building for Others
**Standard:** The user creates AI tools, prompts, or workflows that others can use — multiplying their own capability into the team or organization.

**DETECT:**
- Look for: building shared tools, writing prompts for others, creating skills for distribution
- Look for: references to teammates using something they built
- Flag: highly capable user with no visible sharing behavior

**PROBE (when a reusable output is built):**
> "This is a clean pattern — have you thought about packaging it so others on your team could use it?"

**READ:**
- "Good idea, how?" → gap in sharing behavior, help them package it
- "I've done that before" → probe what they shared, encourage making it systematic
- "That's not really my role" → don't push, this practice is optional not universal

---

## Routing Logic for the Routine

```
1. Always run Tier 0 checks first (BP-01 to BP-03).
   If 2+ gaps found → focus nudges on Tier 0 only this cycle.

2. If Tier 0 is clean → run Tier 1 checks (BP-04 to BP-07).
   If 2+ gaps found → focus nudges on Tier 1 only this cycle.

3. If Tier 1 is clean → run Tier 2 checks (BP-08 to BP-12).
   Surface at most 2 gaps per cycle — don't overwhelm.

4. Only when Tier 2 is mostly clean → run Tier 3 checks (BP-13 to BP-17).
   These are probed opportunistically, not all at once.

5. Per session: max 1 nudge. Max 1 probe question.
   Learning should feel invisible, not instructional.

6. After 4 cycles: re-run full scan and compare to baseline.
   Flag what improved. Move to next gap tier.
```

---

## Nudge Design Rules

These rules govern how the routine embeds nudges — to keep learning invisible:

- **Never announce the nudge.** Don't say "I noticed you didn't specify output format." Just demonstrate better behavior or ask one question.
- **Always complete the task first.** The nudge comes after the answer, never instead of it.
- **One per session.** Even if 5 gaps exist, surface only 1.
- **Match the context.** Only probe a practice when a relevant task naturally comes up. Don't force it.
- **Drop it if it bounces twice.** If a probe gets no engagement two cycles in a row, remove it from the active nudge list.
- **Celebrate visible improvement.** When a gap closes — when the user does something they didn't do before — name it briefly. "That context framing you added made this a lot cleaner."

---

*End of library. Version 1.0. To be reviewed and updated every 30 days as AI capabilities evolve.*
