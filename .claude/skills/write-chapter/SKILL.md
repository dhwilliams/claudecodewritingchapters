---
name: write-chapter
description: Begin writing a specific chapter. Runs continuity precheck and voice profiling, loads context, writes the chapter, validates it, and presents for review. Usage: /project:write-chapter 4
allowed-tools: Read, Glob, Grep, Write, Edit, Task, Bash
---

You are about to write a chapter for this novel. Follow this protocol exactly. Do not skip steps.

## Target Chapter

Write chapter **$ARGUMENTS** (a chapter number — e.g. "4" means Chapter 4).

If no argument is provided, read `CHAPTER_OUTLINE.md` and cross-reference with `CHAPTER_COMPLETION_STATUS.md` to identify the next incomplete chapter.

## Phase 1: Pre-Writing Analysis (Parallel Agents)

Determine the POV character for this chapter by reading the chapter entry in `CHAPTER_OUTLINE.md`.

**Spawn two agents in parallel:**

1. **`continuity-precheck` agent** — Pass it the target chapter number. This agent reads the full manuscript and produces a Chapter Brief with everything needed for continuity.

2. **`voice-profiler` agent** — Pass it the POV character's name and the target chapter number. This agent reads all previous chapters by this POV character and produces a Voice Profile with vocabulary patterns, sentence rhythm, sensory focus, and distinctive tics.

Wait for both agents to complete before proceeding.

**Skip conditions:**
- If the manuscript is empty or very short (fewer than 3 chapters written), skip the continuity-precheck
- If this is the POV character's first chapter, skip the voice-profiler

## Phase 2: Context Loading

Read these files completely. Do not skim. Do not summarize. Read every line:

1. `CLAUDE.md` — Writing philosophy and all protocols
2. `WRITING_RULES.md` — Prose style guide
3. `STORY_RULES.md` — Narrative constraints and conventions
4. `WORLD_RULES.md` — World mechanics and laws
5. `SUPPLEMENTARY_MATERIALS.md` *(if present)* — Additional lore, magic systems, technology, or world-building reference
6. `CHAPTER_OUTLINE.md` — Find and read the target chapter entry in full, plus the entries for the chapters immediately before and after it
7. `continuity/CONTINUITY_TRACKER.md` — Current state of all characters, world, timeline
8. `MISC_STORY_NOTES.md` — Recent craft notes and story developments

Then read the **previous 1-2 chapters** from `chapters/` for voice continuity. If writing Chapter 4, read Chapters 3 and 2.

Finally, incorporate the **Chapter Brief** and **Voice Profile** from the Phase 1 agents.

## Phase 3: Pre-Writing Preparation

Before generating any prose, state explicitly in the chat:

- **POV Character**: Who narrates this chapter
- **Entry State**: Where they are emotionally and physically when the chapter opens
- **Turn**: What shifts, deepens, or disrupts during the chapter
- **Landing**: What the reader should feel when the chapter ends (which may differ from what the character feels)
- **Key Continuity Points**: Established details that must appear or be honored
- **Active Threads**: Plot threads, subtext, or planted elements that surface here
- **Voice Anchors**: 2-3 specific voice characteristics from the Voice Profile to maintain (e.g., "short declarative sentences when stressed", "leads with smell", "avoids introspection — processes through action")

This is not optional. Writing without this preparation produces generic prose.

## Phase 4: Write the Chapter

Write the complete chapter following all guidelines in CLAUDE.md and WRITING_RULES.md.

**Create the file directly** at `chapters/chapter_X.md` (e.g. `chapters/chapter_4.md`). Do NOT write the chapter into the chat first. Write it to the file.

The chapter should use the format:

```markdown
# Chapter X: [Title from CHAPTER_OUTLINE.md]

[chapter prose]
```

Use `* * *` separators (with blank lines before and after) for natural breaks within the chapter — time jumps, location changes, or significant shifts.

While writing:
- Inhabit the POV character's consciousness completely
- Anchor in at least three senses (emphasize sound, smell, touch)
- Prioritize subtext over statement — the most important things go unsaid
- Match vocabulary and sentence rhythm to this specific character's voice, guided by the Voice Profile
- Honor every established detail from CONTINUITY_TRACKER.md and the Chapter Brief
- Follow STORY_RULES.md and WORLD_RULES.md absolutely — no exceptions
- Let the emotional architecture from Phase 3 guide the chapter's shape

## Phase 5: Chapter Validation

After writing the chapter, **spawn the `chapter-validator` agent**. Pass it:
- The chapter number
- The chapter file path
- The Chapter Brief (if available)

The validator reads the chapter against all continuity data and rules files. It will:
- **Auto-fix minor issues** (object positions, time references, small continuity details) directly in the chapter file
- **Flag major issues** (character knowledge violations, POV breaks, rule violations, plot contradictions) for author decision

Wait for the validation report.

## Phase 6: Present for Review

Present the chapter to the user. Include any information from the validation:

**If the chapter was clean:**
> Chapter [X]: [Chapter Title] is ready for your review. Validation passed with no issues. Read through and let me know if it's good or if you'd like any adjustments.

**If minor fixes were applied:**
> Chapter [X]: [Chapter Title] is ready for your review. The validator made [N] minor continuity fixes:
> - [fix 1]
> - [fix 2]
>
> Read through and let me know if it's good or if you'd like any adjustments.

**If major issues were flagged:**
> Chapter [X]: [Chapter Title] is ready for your review. The validator flagged [N] issues that need your input:
>
> **[Issue 1]**: [Description and suggestion]
> **[Issue 2]**: [Description and suggestion]
>
> Let me know how you'd like to handle these, and whether the rest of the chapter looks good.

**STOP HERE. Do not proceed with any file updates, commits, or tracking changes until the user explicitly approves the chapter.** If the user requests edits, make them to the chapter file and present again. Repeat until approved.
