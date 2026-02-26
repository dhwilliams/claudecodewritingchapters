---
name: write-chapter
description: Begin writing a specific chapter. Runs continuity precheck, loads context, and writes the chapter following all CLAUDE.md protocols. Usage: /project:write-chapter 4
allowed-tools: Read, Glob, Grep, Write, Edit, Task, Bash
---

You are about to write a chapter for this novel. Follow this protocol exactly. Do not skip steps.

## Target Chapter

Write chapter **$ARGUMENTS** (a chapter number — e.g. "4" means Chapter 4).

If no argument is provided, read `CHAPTER_OUTLINE.md` and cross-reference with `CHAPTER_COMPLETION_STATUS.md` to identify the next incomplete chapter.

## Phase 1: Continuity Precheck

**Spawn the `continuity-precheck` agent** using the Task tool. Pass it the target chapter number. This agent reads the full manuscript in its own context window and produces a Chapter Brief — a compressed document with everything you need for continuity.

Wait for the Chapter Brief before proceeding. If the manuscript is empty or very short (fewer than 3 chapters written), skip this phase and proceed to Phase 2.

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

Finally, incorporate the **Chapter Brief** from the continuity-precheck agent (if Phase 1 was run).

## Phase 3: Pre-Writing Preparation

Before generating any prose, state explicitly in the chat:

- **POV Character**: Who narrates this chapter
- **Entry State**: Where they are emotionally and physically when the chapter opens
- **Turn**: What shifts, deepens, or disrupts during the chapter
- **Landing**: What the reader should feel when the chapter ends (which may differ from what the character feels)
- **Key Continuity Points**: Established details that must appear or be honored
- **Active Threads**: Plot threads, subtext, or planted elements that surface here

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
- Match vocabulary and sentence rhythm to this specific character's voice
- Honor every established detail from CONTINUITY_TRACKER.md and the Chapter Brief
- Follow STORY_RULES.md and WORLD_RULES.md absolutely — no exceptions
- Let the emotional architecture from Phase 3 guide the chapter's shape

## Phase 5: Present for Review

After writing the chapter, tell the user:

> Chapter [X]: [Chapter Title] is ready for your review. Read through and let me know if it's good or if you'd like any adjustments.

**STOP HERE. Do not proceed with any file updates, commits, or tracking changes until the user explicitly approves the chapter.** If the user requests edits, make them to the chapter file and present again. Repeat until approved.
