# CCWritingChapters — Prompts & Workflow Guide

## Overview

This document explains the Claude Code novel-writing workflow, the custom skills (slash commands), and agents designed to maintain continuity as your manuscript grows. This is the **chapter-based** workflow — you write one chapter at a time (no separate scene files).

## The Continuity Problem

As your novel grows beyond 30,000 words, the full manuscript plus all reference files no longer fit in Claude's context window. By chapter 10, you could have 80,000+ words of manuscript alone — well over half the available context — leaving no room for the outlines and rules Claude needs to write well.

This workflow solves that with a **layered context strategy**:

1. **Continuity Precheck Agent** — Before each chapter, a subagent reads the full manuscript in its own context window and produces a compressed "Chapter Brief" containing everything Claude needs
2. **Voice Profiler Agent** — In parallel, another subagent analyzes all previous chapters by the POV character and produces a "Voice Profile" for consistent voice
3. **Focused Writing Context** — The main writing session loads only what matters: the Chapter Brief, Voice Profile, the last 1-2 chapters (for voice matching), rules files, and the chapter outline entry
4. **Chapter Validator Agent** — After writing, a subagent checks the chapter for continuity errors and rule violations before you review it
5. **Post-Chapter File Updater Agent** — After approval, a subagent handles all mechanical file updates so nothing gets missed
6. **Periodic Audits** — Every 2-3 chapters, a deep continuity audit (with outline drift analysis) catches issues before they compound

## Available Commands

### `/project:write-chapter [chapter_number]`

Your primary writing command. Replaces manual prompting.

```
/project:write-chapter 4
```

What happens:
1. Spawns the **continuity-precheck** and **voice-profiler** agents in parallel — one produces a Chapter Brief (referencing relevant wiki pages), the other a Voice Profile for the POV character
2. Loads CLAUDE.md, rules files, chapter outline, Chapter Brief, and Voice Profile
3. Reads the previous 1-2 chapters for voice continuity
4. Identifies the emotional architecture (entry state, turn, landing) and voice anchors
5. Writes the complete chapter directly to `chapters/chapter_X.md`
6. Spawns the **chapter-validator** agent to check for continuity errors and rule violations — auto-fixes minor issues, flags major ones
7. Presents for your review with validation results
8. **Waits for your approval** — nothing else happens until you say it's good

### `/project:post-chapter`

Run after you approve a chapter. Handles all file updates and tracking.

```
/project:post-chapter
```

What happens:
1. Appends the chapter to `manuscript/CURRENT_MANUSCRIPT.md`
2. Updates `continuity/CONTINUITY_TRACKER.md` with every new detail
3. Updates `MISC_STORY_NOTES.md` with craft analysis
4. Documents deviations in `continuity/MODIFICATION_LOG.md` (if any)
5. Updates relevant `wiki/` pages (characters, locations, plot threads, timeline)
6. Updates `CHAPTER_COMPLETION_STATUS.md`
7. Creates a structured git commit
8. Reports progress and next chapter in the queue

You can combine approval and post-chapter in one message:
```
This is good. /project:post-chapter
```

### `/project:continuity-audit`

Run every 2-3 chapters, or at act/part breaks, or when something feels off.

```
/project:continuity-audit
```

What happens:
1. Spawns the **manuscript-auditor** agent to read everything
2. Cross-references characters, timeline, objects, locations, world rules
3. Checks for voice drift across POV characters
4. Reports planted elements (set up, paid off, or dangling)
5. Verifies `CONTINUITY_TRACKER.md` accuracy against the actual manuscript
6. Analyzes **outline drift** — compares manuscript trajectory against the original plan
7. Presents findings sorted by severity (Critical → Minor → Recommendations)

### `/project:end-session`

Run when you're done writing for the day. Automates all wrap-up tasks.

```
/project:end-session
```

What happens:
1. Checks for uncommitted work and prompts to commit if needed
2. Spawns the **session-closer** agent to summarize today's work
3. Creates a session notes file in `session-notes/` with chapters completed, key developments, craft observations, and tomorrow's starting point
4. Merges the current writing branch to `draft-v1`
5. Pushes to remote if configured
6. Reports final progress stats

## Agents

These run in **separate context windows** so they can read the full manuscript without crowding the main writing session.

| Agent | Purpose | Model | Spawned By |
|-------|---------|-------|------------|
| `continuity-precheck` | Pre-chapter analysis → Chapter Brief (reads wiki pages) | Opus | `write-chapter` skill |
| `voice-profiler` | POV character voice analysis → Voice Profile | Opus | `write-chapter` skill |
| `chapter-validator` | Post-write continuity and rules check | Sonnet | `write-chapter` skill |
| `file-updater` | Post-chapter mechanical file + wiki updates | Sonnet | `post-chapter` skill |
| `manuscript-auditor` | Deep continuity, consistency, and outline drift audit | Opus | `continuity-audit` skill |
| `session-closer` | End-of-session summary and notes | Sonnet | `end-session` skill |

## Complete Session Workflow

### Starting a Writing Session

```
/project:write-chapter 4
```

That's it. The skill handles context loading, continuity precheck, voice profiling, writing, and validation.

### Reviewing and Iterating

After Claude presents the chapter:
- Read through carefully
- Request specific edits: *"Make the dialogue in paragraph 5 more clipped — she's angry but hiding it"*
- Iterate until satisfied

### Approving and Updating

```
/project:post-chapter
```

Or combine with your approval:
```
This is good. /project:post-chapter
```

### Periodic Audits

Every 2-3 chapters (or at act breaks):
```
/project:continuity-audit
```

Review the findings. Fix critical issues immediately. Note minor issues for revision.

### End of Session

```
/project:end-session
```

Handles everything: creates session notes, merges to draft-v1, pushes if configured.

## Tips for Maximum Continuity

### The Tracker is Everything

`CONTINUITY_TRACKER.md` is the compressed memory of your entire novel. The more detailed it is, the better continuity you get. The post-chapter agent updates it automatically, but review its updates occasionally to make sure nothing important was missed.

### Review the Chapter Brief

The write-chapter skill will show you the Chapter Brief before writing. Scan it — if something critical is missing, mention it before Claude writes.

### Flag Issues in the Moment

If you notice a continuity error while reviewing a chapter, flag it before approving. Fixing it now costs one edit. Fixing it retroactively costs reading back through many chapters.

### Don't Skip Post-Chapter Updates

Every skipped update is compounding debt. The tracking files are what keep future chapters accurate. The `post-chapter` command makes this painless.

### Run Audits at Story Beats

Natural audit points:
- End of Act 1
- Midpoint
- End of Act 2 / Start of Act 3
- Before the climax
- After any major revelation or plot twist

### Manual Prompting (Fallback)

If you prefer manual control:

**Chapter generation:**
```
Read CLAUDE.md, WRITING_RULES.md, STORY_RULES.md, WORLD_RULES.md, CHAPTER_OUTLINE.md,
SUPPLEMENTARY_MATERIALS.md (if present), and continuity/CONTINUITY_TRACKER.md.
Then read the previous 1-2 chapters from chapters/ for voice continuity. Write Chapter [X]
following all CLAUDE.md protocols. Create the file at chapters/chapter_X.md. Do not commit
until I approve.
```

**Post-chapter:**
```
Follow CLAUDE.md "After Each Chapter" protocol exactly. Update all tracking files
(continuity tracker, modification log, misc notes, completion status).
Append the chapter to manuscript/CURRENT_MANUSCRIPT.md.
Then commit with a structured message. Do not push.
```

## Why This Workflow Works

The traditional approach — loading everything into one context and hoping Claude tracks it — breaks down around 30K words. This workflow succeeds because:

1. **Separation of concerns**: Reading and compression (agents) vs. creative writing (main session)
2. **Persistent state**: Tracking files serve as external memory that survives across sessions
3. **Compiled knowledge**: The story wiki provides pre-organized, cross-referenced reference pages — Claude looks up specific character or plot details instead of re-scanning entire planning documents
4. **Structured updates**: Nothing gets forgotten because the post-chapter process is systematic
5. **Automatic validation**: The chapter-validator catches continuity errors before you even review
6. **Voice preservation**: The voice-profiler ensures each POV character sounds consistent across the entire novel
7. **Periodic verification**: Audits (with outline drift analysis) catch what tracking files miss
