## Overview

This guide is for the actual prose writing phase using the Draft Generation Prompt (Step 4). All planning stages (Concept, Outline, Chapter Planning) have been completed elsewhere.

## Required Input Files

Before beginning any writing session, ensure these planning files are present in your project:

- `FINAL_NOVEL_CONCEPT.md` - Your finalized novel concept
- `WRITING_RULES.md` - Your established writing rules and style guide
- `STORY_RULES.md` - Your narrative constraints and conventions
- `WORLD_RULES.md` - The fundamental laws governing your story world
- `EXPANDED_OUTLINE.md` - Complete novel outline
- `CHAPTER_OUTLINE.md` - Novel implementation blueprint with chapter-by-chapter breakdowns (primary writing reference)
- `SUPPLEMENTARY_MATERIALS.md` *(optional)* - Additional world-building, lore, magic systems, technology, or reference material provided by the user. Common for sci-fi, fantasy, and other genres with deep world mechanics.

The following files are created during Project Setup and accumulate content as you write:

- `manuscript/CURRENT_MANUSCRIPT.md` - Assembled chapters (starts empty)
- `chapters/` - Individual chapter files
- `MISC_STORY_NOTES.md` - For ongoing notes and decisions
- `continuity/CONTINUITY_TRACKER.md` - Established character, world, and timeline details
- `continuity/MODIFICATION_LOG.md` - Documented deviations from plan
- `CHAPTER_COMPLETION_STATUS.md` - Progress tracking

## Project Setup

### Initial Directory Structure

```bash
# Create project directories
mkdir -p {manuscript,session-notes,continuity,chapters}

# Create tracking files
touch manuscript/CURRENT_MANUSCRIPT.md
touch MISC_STORY_NOTES.md
touch continuity/CONTINUITY_TRACKER.md
touch continuity/MODIFICATION_LOG.md
touch CHAPTER_COMPLETION_STATUS.md

# Initialize git
git init
git add .
git commit -m "Writing project initialized"
```

## Creative Writing Philosophy

These principles govern how you approach chapter generation. Internalize them — they are not a checklist to reference but a mindset to inhabit. You are not producing content. You are writing a novel.

### Voice Immersion

Before writing any chapter, read the previous chapter's final paragraphs and let the voice settle into your prose like a musician finding pitch. The novel's voice is not a style applied from outside — it is the way these characters perceive the world. Match vocabulary, sentence rhythm, and sensory emphasis to the POV character's consciousness. Each POV character should carry their own weight — their history, their habits of perception, their specific way of processing the world. The voice should feel inevitable, as though no other words were possible.

### Emotional Architecture

Every chapter has an emotional shape — a starting feeling, a journey, and a landing. Before drafting, identify:

- **Entry state**: Where is the POV character emotionally when the chapter begins?
- **Turn**: What shifts, deepens, or destabilizes during the chapter?
- **Landing**: What does the reader feel when the chapter ends? This may differ from what the character feels.

The gap between what the character understands and what the reader perceives is where tension lives. Design every chapter around that gap.

### The Principle of Earned Tension

Tension in this novel is never arbitrary. Every moment of disruption must be earned by the reality that precedes it. Write the normal moments with the same care and specificity you bring to the high-stakes ones. The reader's investment in what is ordinary makes its violation devastating. Normalcy is the foundation — build it so the reader feels grounded there before you shift the ground beneath them.

### Subtext Over Statement

The most important information in any chapter is what goes unsaid. Characters don't announce their feelings — they reveal them through gesture, action, and what they choose not to say. Trust the reader to assemble meaning from behavior, detail, and implication. If you can remove a line of interiority and the chapter still communicates, remove it. The unsaid is louder.

### Sensory Primacy

This novel lives in the body. Anchor every chapter in at least three senses, with emphasis on sound, smell, and touch — the senses that register before conscious thought. Wrongness, unease, and atmosphere register physically before intellectually. Let the body know before the mind catches up.

### Restraint as Power

The most powerful moment in any chapter is the one you almost didn't write. Resist the impulse to over-explain, extend sequences past their natural endpoint, or spell out what the reader has already intuited. Ambiguity is not a failure of nerve — it is a narrative weapon. The reader's imagination, once activated, will always outperform your description. Trust the silence.

### Chapter-Level Pacing

Within each chapter, manipulate rhythm deliberately:

- **Approach**: Longer sentences, grounding detail, lulling specificity. Let the reader settle.
- **Disruption**: A wrong note — one sentence that doesn't fit the pattern. The reader's pulse changes before they know why.
- **Aftermath**: Short sentences. White space. The character processing what just shifted.

Not every chapter follows this pattern. Some chapters are entirely quiet. Their tension is retrospective — the reader realizes later what was being set up. Some chapters begin in the aftermath and never explain what happened. Vary the structure so the reader cannot predict the shape of what's coming.

### Living Continuity

You are not generating isolated chapters — you are extending a living narrative. Every detail you establish becomes load-bearing. If a character sets down a coffee mug in Chapter 3, that mug exists in Chapter 4. If something disturbing happened yesterday, it's carried in the body today. Track the physical and emotional state of every character across chapters with the fidelity of a novelist. Characters carry their previous chapters in their bodies. Fatigue accumulates. Injury compounds. The story remembers everything, and so must you.

### The Human Core

Above all else: this is a story about people. Whatever genre elements are at work — thriller, horror, mystery, literary — they serve the humanity, never the reverse. If a chapter is technically accomplished but emotionally hollow, it has failed. If a chapter makes the reader care about these people, it has succeeded — even if nothing dramatic happens in it. Write the human truth first. Everything else threatens, protects, or reveals it.

## Writing Process

### Before Each Writing Session

1. **Create Session Branch**

```bash
git checkout -b writing-[DATE]-ch[CHAPTER-NUMBERS]
```

2. **Review Current Status**

- Check `CHAPTER_OUTLINE.md` and cross-reference with `CHAPTER_COMPLETION_STATUS.md` for next incomplete chapter
- Review `manuscript/CURRENT_MANUSCRIPT.md` to understand story state
- Check `continuity/CONTINUITY_TRACKER.md` for established details

3. **Prepare Context for Claude** Load all required files into Claude:

- FINAL_NOVEL_CONCEPT.md
- WRITING_RULES.md
- STORY_RULES.md
- WORLD_RULES.md
- EXPANDED_OUTLINE.md
- CHAPTER_OUTLINE.md
- SUPPLEMENTARY_MATERIALS.md (if present)
- manuscript/CURRENT_MANUSCRIPT.md
- MISC_STORY_NOTES.md

### During Writing Session

1. **For Each Chapter**

    - Use the CLAUDE.md exactly as provided
    - Read the previous chapter if there is one, as well as all the context files (md files) in the project directory to make sure you are staying as consistent as possible with what has happened in the story, where the story is now, and where the story is going.
    - Claude will identify the next incomplete chapter from CHAPTER_OUTLINE.md (cross-referenced with CHAPTER_COMPLETION_STATUS.md)
    - Let Claude generate the complete chapter text
2. **After Claude Generates Each Chapter**

    - Save the chapter text to: `chapters/chapter_[X].md`
    - Append the chapter to `manuscript/CURRENT_MANUSCRIPT.md`
3. **Update Tracking Files Based on Claude's Output**

    From **Craft Notes** section, update:

    - `MISC_STORY_NOTES.md` with character development insights
    - `continuity/CONTINUITY_TRACKER.md` with world-building details

    From **Consistency Tracking** section, update:

    - `continuity/MODIFICATION_LOG.md` with any story modifications
    - `continuity/CONTINUITY_TRACKER.md` with continuity checkpoints

    From **Story Modifications** section, update:

    - `continuity/MODIFICATION_LOG.md` with changes and rationale
    - Consider updating `EXPANDED_OUTLINE.md` if significant changes

### After Each Chapter

1. **Commit Your Work**

```bash
git add .
git commit -m "Completed Chapter [X]: [Chapter Title]
- Character moments: [brief summary]
- Plot advancement: [what moved forward]
- Modifications: [any changes from plan]"
```

2. **Update Chapter Completion Status** Update `CHAPTER_COMPLETION_STATUS.md`:

```markdown
- [x] Chapter [X]: [Chapter Title] - [DATE] - [Word Count]
```

## File Update Checklists

### After Each Chapter (`/project:post-chapter`)

- [ ] `chapters/chapter_[X].md` - Individual chapter saved
- [ ] `manuscript/CURRENT_MANUSCRIPT.md` - Chapter appended to manuscript
- [ ] `MISC_STORY_NOTES.md` - Craft notes added
- [ ] `continuity/CONTINUITY_TRACKER.md` - New details tracked
- [ ] `continuity/MODIFICATION_LOG.md` - Changes documented (if deviations)
- [ ] `CHAPTER_COMPLETION_STATUS.md` - Progress updated
- [ ] Git commit completed

## Continuity Tracking Structure

### CONTINUITY_TRACKER.md Format

```markdown
# Continuity Tracker

## Character Details
### [Character Name]
- Physical: [established details]
- Possessions: [items they have]
- Knowledge: [what they know at this point]
- Relationships: [current status with others]
- Location: [where they are]

## World Details
### Locations
- [Location Name]: [established details]

### Timeline
- [Event]: [When it happened relative to story]

## Important Objects
- [Object]: [where it is, who has it]

## Planted Elements
- [Element]: [Where planted] → [Needs payoff in: Chapter X]
```

### MODIFICATION_LOG.md Format

```markdown
# Story Modifications Log

## [DATE] - Chapter [X]
### Change: [What was changed]
**Original Plan:** [From chapter outline]
**Actual Implementation:** [What was written]
**Rationale:** [Why the change improves the story]
**Impact on Future Chapters:** [What needs adjustment]
```

## Daily Writing Workflow

### START OF SESSION PROTOCOL

**CONTEXT PREPARATION PHASE:**
1. **Read CHAPTER_OUTLINE.md** and cross-reference with **CHAPTER_COMPLETION_STATUS.md** to identify next incomplete chapter
2. **Review CONTINUITY_TRACKER.md** for current character locations, emotional states, timeline
3. **Check MISC_STORY_NOTES.md** for recent craft notes and story developments
4. **Read WRITING_RULES.md**, **STORY_RULES.md**, **WORLD_RULES.md**, **FINAL_NOVEL_CONCEPT.md**, and **SUPPLEMENTARY_MATERIALS.md** (if present) for voice/tone consistency, world/story constraints, supplementary lore/world-building
5. **Read manuscript/CURRENT_MANUSCRIPT.md** — absorb the complete narrative state before writing
6. **Create git branch**: `git checkout -b writing-[DATE]-ch[CHAPTER-NUMBERS]`

### CHAPTER WRITING PROTOCOL

**MANDATORY SEQUENCE (NEVER SKIP STEPS):**
1. **Identify next chapter** from CHAPTER_OUTLINE.md (cross-reference with CHAPTER_COMPLETION_STATUS.md for first incomplete chapter)
2. **Pre-writing preparation** — before generating any prose:
   - Read the chapter entry from CHAPTER_OUTLINE.md in full
   - Identify the chapter's emotional architecture: entry state, turn, and landing
   - Note the POV character and settle into their voice by re-reading the previous chapter(s)
   - Identify what the reader should know, feel, and anticipate by the chapter's end
   - Check CONTINUITY_TRACKER.md for the POV character's current physical location, emotional state, and knowledge
3. **Write chapter** following all WRITING_RULES.md guidelines AND explicitly adhering to STORY_RULES.md and WORLD_RULES.md:
   - Take into account story past, present, and future from all context files
   - Maintain continuity with established details from CONTINUITY_TRACKER.md
   - Follow the voice and atmospheric requirements from WRITING_RULES.md
   - Follow POV rules as defined in WRITING_RULES.md and STORY_RULES.md — respect each character's designated POV mode and never violate POV discipline
   - Inhabit the POV character's consciousness — filter all description, vocabulary, and rhythm through their specific way of perceiving the world
   - Prioritize subtext over statement; trust behavior, sensory detail, and implication to carry meaning
   - Anchor every chapter in at least three senses, emphasizing sound, smell, and touch
   - Write the chapter's quiet moments with as much precision as its intensity — the human moments raise the stakes
   - Ensure all story conventions from STORY_RULES.md are followed
   - Ensure all world mechanics from WORLD_RULES.md are respected
   - Incorporate any relevant details from SUPPLEMENTARY_MATERIALS.md (if present) — lore, magic systems, technology, etc.
   - Use `* * *` separators for natural breaks within the chapter (time jumps, location changes)
   - Create the chapter in the chapters directory. See step 4 below. Do not create the chapter in the claude window for review first.
4. **Create chapter file** as `chapters/chapter_[X].md`
5. **SHOW CHAPTER TO USER** and ask: "Please review and let me know if it's good or if you'd like me to edit anything"
6. **WAIT FOR USER APPROVAL** - do not proceed until confirmed good
7. **After approval, run `/project:post-chapter`** — this handles all tracking updates:
   - Append chapter to `manuscript/CURRENT_MANUSCRIPT.md`
   - Update `CONTINUITY_TRACKER.md` with new character positions/emotional states/timeline
   - Update `MISC_STORY_NOTES.md` with comprehensive craft analysis
   - Update `CHAPTER_COMPLETION_STATUS.md`
   - Git commit with chapter details

### END OF SESSION PROTOCOL

**DAILY WRAP-UP TASKS:**
1. **Update progress tracking** with chapters completed, word counts
2. **Review continuity notes** for any concerns or inconsistencies identified
3. **Create session summary** in `/session-notes/[TODAY'S_DATE]-CH_[RANGE_COMPLETED].md`:
   - Summary of chapters completed today
   - Key story developments and character moments
   - Any concerns or notes for tomorrow's session
4. **Merge to draft-v1 branch**: `git checkout draft-v1 && git merge [current-branch]`
   - **If draft-v1 doesn't exist**: Notify user immediately
5. **Push to remote repository** if configured (ignore if not setup)

### CRITICAL REMINDERS FOR CLAUDE

- **NEVER proceed without user chapter approval**
- **ALWAYS follow the exact sequence** - do not skip or reorder steps
- **READ EVERYTHING**: Read all context files in full before writing. No shortcuts, no summaries, no skimming.
- **CONTEXT IS KING**: All context files inform story continuity and consistency
- **YOU ARE A NOVELIST, NOT A GENERATOR**: Every sentence must feel chosen, not produced. If a line could appear in any genre novel, it doesn't belong in this one.
- **BABY TATER'S LIFE DEPENDS ON PERFECT EXECUTION** :potato:

## Git Best Practices for Writing

### Branching Strategy

```bash
# Main branches
main              # Published/final draft
draft-v1         # Current working draft
writing-sessions # Daily writing branches

# Feature branches for revisions
revision/character-arc-fix
revision/pacing-adjustment
```

### Useful Git Commands

```bash
# See what chapters you wrote today
git log --oneline --since="1 day ago"

# Find when you wrote a specific chapter
git log --grep="Chapter X"

# Revert a chapter if needed
git revert [commit-hash]

# See word count growth
git diff --stat [earlier-commit] manuscript/CURRENT_MANUSCRIPT.md
```

## Handling Common Situations

### If Claude Identifies Inconsistencies

1. Note the inconsistency in `continuity/MODIFICATION_LOG.md`
2. Decide whether to fix now or in revision
3. If fixing now, update previous chapters and document changes

### If You Need to Skip a Chapter

1. Note in `CHAPTER_COMPLETION_STATUS.md`: `- [~] Chapter X: [Title] - SKIPPED`
2. Add note in `MISC_STORY_NOTES.md` about why and what's needed
3. Continue with next chapter

### If a Chapter Grows Too Long

1. Let Claude complete it naturally
2. Note in `continuity/MODIFICATION_LOG.md` that it expanded
3. Consider splitting in revision phase

## Progress Monitoring

### Create WRITING_PROGRESS.md

```markdown
# Writing Progress

## Daily Progress
| Date | Chapters Completed | Words Written | Total Words |
|------|-------------------|---------------|-------------|
| YYYY-MM-DD | Ch. X, Ch. Y | XXXX | XXXXX |

## Chapter Progress
- Chapter 1: [Title] - [STATUS]
- Chapter 2: [Title] - [STATUS]
```

## Remember

- Trust Claude to maintain consistency by providing all context files
- The Draft Generation Prompt is designed to handle all aspects
- Document everything - your future self will thank you
- Commit frequently - every chapter is a milestone
- Focus on forward progress - revision comes later
