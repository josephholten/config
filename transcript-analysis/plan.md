# Plan: analyse Claude Code transcripts for workflow improvements

Goal: find where work with Claude is slowed down, in two directions:

- **How Joseph interacts with Claude** — prompts that needed several rounds, context re-explained every session, tasks that should have been split or planned first.
- **How Claude interacts with the computer(s)** — permission prompts, failing or retried commands, oversized tool output, missing skills or CLAUDE.md rules.

Status as of 2026-11-12: nothing run yet beyond sizing. The expensive part (phase 2) waits for the end of a weekly limit window with quota left over.

## What is available

Measured on the laptop on 2026-11-12.

- `~/.claude/projects/**/*.jsonl`: 91 sessions, 228 MB, 29 projects, oldest from 2026-10-14. Everything older was removed by the default 30-day cleanup. `cleanupPeriodDays` is 365 since 2026-11-12, so the material grows from here (about 3–4 GB and 1,100–1,700 sessions per year at the current rate).
- `~/.claude/history.jsonl`: 3,595 prompts from 2026-04-01 onward. Not subject to the cleanup. Prompts only, no replies or tool calls.
- Other machines (desktop, cluster) have their own `~/.claude/projects` and are not included yet.

Content split of the transcripts, estimated as chars/4:

| Content | Count | Approx. tokens |
|---|---|---|
| Joseph's prompts | 1,551 | 110k |
| Claude's text | – | 600k |
| Tool call inputs | 6,386 | 1.7M |
| Tool results | 6,385 | 13M |

Reading the transcripts raw (about 15M tokens) is not feasible. Condensed to prompts, Claude's text, one-line tool calls and only errors or truncated results, it is roughly 1–1.5M tokens.

The volume is concentrated in PhD work: HyperHDG and its worktrees account for 34 sessions and about 98 MB. One poster session alone is 20 MB and worth a separate look.

## Phase 0: preparation (nearly free)

1. Done: `cleanupPeriodDays: 365` in `claude/settings.json`. The other machines need to pull it.
2. Collect the transcripts from the other machines into one place.
3. Try the built-in `/insights` and the `fewer-permission-prompts` skill, to see what a custom analysis still has to add.

## Phase 1: script only, no LLM reading

A Python script over the JSONL files, living in this directory. It produces:

- **Friction metrics per session and project**
  - interrupts and denied tool calls
  - failed commands, and retries of the same command
  - largest tool results (context waste)
  - compactions and session length
  - prompts typed repeatedly (candidates for skills or CLAUDE.md rules), using `history.jsonl` as well
  - corrections ("no", "don't", "I said")
- **A condensed version of each transcript**, as input for phase 2.

Estimated cost: 50–100k tokens to write and run. The statistics alone probably answer most of the "Claude and the computer" half.

## Phase 2: LLM reading of the condensed transcripts

One subagent per batch of sessions, on a cheaper model. Each returns findings in a fixed form:

- what happened
- category
- evidence (session, position)
- proposed fix

This is the part that answers the "Joseph and Claude" half.

## Phase 3: synthesis

On the main model: one ranked list of concrete changes — CLAUDE.md rules, new skills, hooks, permission allowlist entries, memories, and habits for Joseph. Joseph picks which to implement.

## Budget

- **Pilot first**: run phase 2 on five sessions and read `/usage` before and after. That replaces the estimates below with a measured cost per session.
- **Tiers**
  - A: phase 1 only.
  - B: phase 1 plus the 15–20 sessions with the most friction. Estimate: 300–500k tokens.
  - C: every session. Estimate: 2–3M tokens including subagent overhead.
- **Recommended: B.** Friction is concentrated, and phase 1 shows where.
- **Timing**: phase 1 and the pilot are cheap enough for any time. Only the phase 2 fan-out waits for the end of the weekly window, sized to what is left.

As the retained history grows, a full read (tier C) gets further out of reach; script first, then sample.
