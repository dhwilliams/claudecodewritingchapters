# CCWriting — Claude Code Novel Writing System

A structured workflow for writing a novel with Claude Code, designed to maintain perfect continuity as your manuscript grows beyond what fits in a single context window.

## How It Works

You write one chapter at a time. Before each chapter, agents analyze the full manuscript for continuity and voice consistency. After writing, a validator catches errors before you review. Once approved, tracking files are updated automatically and the chapter is appended to the manuscript. Specialized agents run in separate context windows — keeping the main writing session focused on craft.

```
write chapter → validate → approve → update tracking + wiki → append to manuscript → (repeat)
```

A **story wiki** — a set of compiled, cross-referenced knowledge pages — sits alongside the tracking files and serves as persistent memory for characters, locations, plot threads, world mechanics, and timeline. It's built once from your planning files and kept current automatically after each chapter.

## Getting Your Planning Files from [BookWeaverAI](https://bookweaver.ai)

The planning files used by this writing system come from the **[BookWeaverAI](https://bookweaver.ai)** web app. [BookWeaverAI](https://bookweaver.ai) guides you through 5 AI-powered steps to develop your story from initial concept to a detailed scene-by-scene plan. Once all 5 steps are complete, you export everything and bring it here.

### Export from [BookWeaverAI](https://bookweaver.ai)

1. Complete all 5 steps in the [BookWeaverAI](https://bookweaver.ai) app:
   - **Step 1**: Novel Concept
   - **Step 2**: Starter Template
   - **Step 3**: Expanded Outline
   - **Step 4**: Chapter Outline
   - **Step 5**: Scene Plan

2. Go to your project's **Export** page

3. Click **"Download All as ZIP"** — this downloads a `.zip` file named `{YourProjectTitle}_BookWeaver_Export.zip`

4. The ZIP contains these markdown files:

| File in ZIP | Source | Used By CCWriting |
|-------------|--------|-------------------|
| `FINAL_NOVEL_CONCEPT.md` | Step 1 — Novel Concept | Story reference |
| `STARTER_TEMPLATE.md` | Step 2 — Starter Template | Background reference |
| `EXPANDED_OUTLINE.md` | Step 3 — Expanded Outline | Full outline |
| `CHAPTER_OUTLINE.md` | Step 4 — Chapter Outline | Chapter titles, scene context |
| `SCENE_PLAN.md` | Step 5 — Scene Plan | Reference (not used directly in chapter-based workflow) |
| `WRITING_RULES.md` | Project Settings | Prose style guide, voice rules |
| `STORY_RULES.md` | Project Inputs | Narrative constraints and conventions |
| `WORLD_RULES.md` | Project Inputs | World mechanics and laws |
| `START_HERE.md` | Export package readme | Orientation |
| `wiki/` | Story Wiki page — optional | Pre-built story wiki, drops straight into `wiki/` |
| `WIKI_REBUILD_PROMPT.md` | Story Wiki page | Rebuild or extend the wiki with any AI |

The ZIP includes the 5 step files, the 3 rules files, `START_HERE.md`, `WIKI_REBUILD_PROMPT.md`, and (if you built one) the pre-built `wiki/` folder. You can also download the 5 step files individually from the export page.

### Supplementary Materials (Optional)

If your story involves deep world-building — magic systems, future technology, alien species, detailed histories, constructed languages, or other lore — create a `SUPPLEMENTARY_MATERIALS.md` file and place it in the project root alongside your other planning files. This is a free-form reference document that Claude reads during every writing session, just like the rules files. It's especially useful for sci-fi, fantasy, and other genres where the world has mechanics or details that go beyond what fits in `WORLD_RULES.md`.

This template ships with an **example** `SUPPLEMENTARY_MATERIALS.md` (a fictional series bible) showing the kind of content that belongs here — replace it with your own materials, or delete it if you don't need one.

## Setup

### Prerequisites

- [Claude Code](https://claude.com/claude-code) CLI installed
- A completed planning phase (all 5 [BookWeaverAI](https://bookweaver.ai) steps done and exported)

### Clone the Template

The fastest way to get started is to clone the template repository. This gives you the full project structure, CLAUDE.md, agent configurations, and all slash commands — ready to go.

```bash
git clone https://github.com/dhwilliams/claudecodewritingchapters.git YourNovelTitle
cd YourNovelTitle
```

Then drop in your [BookWeaverAI](https://bookweaver.ai) export:

```bash
# Unzip the BookWeaverAI (https://bookweaver.ai) export
unzip ~/Downloads/Your_Project_BookWeaver_Export.zip -d .

# Commit with your planning files
git add .
git commit -m "Writing project initialized with planning files"
```

You're ready to write. Skip ahead to [Commands](#commands).

### Initialize Manually (Alternative)

If you prefer to set things up from scratch instead of cloning:

1. **Unzip your export** into your project directory:

```bash
mkdir YourNovelTitle && cd YourNovelTitle

# Unzip the BookWeaverAI (https://bookweaver.ai) export
unzip ~/Downloads/Your_Project_BookWeaver_Export.zip -d .
```

This extracts all 8 planning files (5 steps + 3 rules files) into the directory.

2. **Create the writing directories and tracking files**:

```bash
# Create directories
mkdir -p {manuscript,chapters,session-notes,continuity,wiki/{characters,locations,plot-threads,world}}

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

3. **Build the story wiki** (see [Story Wiki](#story-wiki) section below) (skip if your export already included a `wiki/` folder — it's pre-built)

You will also need to copy the `CLAUDE.md`, `.claude/` directory, and any skill/agent configurations from the [template repository](https://github.com/dhwilliams/claudecodewritingchapters.git) for the slash commands and agents to work.

### Required Planning Files

After setup, these files must all be present before you start writing. All come from the [BookWeaverAI](https://bookweaver.ai) ZIP export:

| File | Purpose |
|------|---------|
| `FINAL_NOVEL_CONCEPT.md` | Finalized novel concept |
| `STARTER_TEMPLATE.md` | Character/world reference |
| `EXPANDED_OUTLINE.md` | Complete novel outline |
| `CHAPTER_OUTLINE.md` | Chapter breakdown with titles |
| `SCENE_PLAN.md` | Reference (optional in chapter-based workflow) |
| `WRITING_RULES.md` | Prose style guide, voice rules |
| `STORY_RULES.md` | Narrative constraints and conventions |
| `WORLD_RULES.md` | World mechanics and laws |
| `SUPPLEMENTARY_MATERIALS.md` | *(Optional)* Additional lore, magic systems, tech specs, etc. |

## Commands

### `/project:write-chapter [chapter_number]`

Your primary writing command. Handles everything from continuity analysis to chapter generation.

```
/project:write-chapter 4
```

What happens:
1. Spawns the **continuity-precheck** and **voice-profiler** agents in parallel — one produces a Chapter Brief, the other a Voice Profile for the POV character
2. Loads all rules files, chapter outline, Chapter Brief, and Voice Profile
3. Reads the previous 1-2 chapters for voice continuity
4. States the emotional architecture (entry state, turn, landing) and voice anchors before writing
5. Writes the chapter directly to `chapters/chapter_X.md`
6. Spawns the **chapter-validator** agent to check for continuity errors and rule violations — auto-fixes minor issues, flags major ones
7. Presents for your review with validation results — **waits for approval before anything else happens**

If no chapter number is given, it picks up the next incomplete chapter from `CHAPTER_OUTLINE.md`.

### `/project:post-chapter`

Run after you approve a chapter. Handles all mechanical file updates.

```
/project:post-chapter
```

What happens:
1. Spawns the **file-updater** agent to update all tracking files and wiki pages
2. Appends the chapter to `manuscript/CURRENT_MANUSCRIPT.md`
3. Updates `continuity/CONTINUITY_TRACKER.md` with every new detail
4. Updates `MISC_STORY_NOTES.md` with craft analysis
5. Documents any deviations in `continuity/MODIFICATION_LOG.md`
6. Updates relevant `wiki/` pages (characters, locations, plot threads, timeline)
7. Updates `CHAPTER_COMPLETION_STATUS.md`
8. Git commits all changes
9. Reports progress and next chapter in the queue

You can combine approval and post-chapter in one message:
```
This is good. /project:post-chapter
```

### `/project:continuity-audit`

Run every 2-3 chapters, at act breaks, or whenever something feels off.

```
/project:continuity-audit
```

What happens:
1. Spawns the **manuscript-auditor** agent to read the entire manuscript plus all tracking files
2. Audits character consistency, timeline integrity, object tracking, location details, POV discipline, voice drift, rules compliance, planted elements, and manuscript integrity
3. Analyzes **outline drift** — compares manuscript trajectory against the original plan
4. Presents findings sorted by severity: Critical > Minor > Recommendations

Good times to run an audit:
- End of Act 1
- Midpoint
- End of Act 2
- Before the climax
- After any major revelation or plot twist

### `/project:end-session`

Run when you're done writing for the day. Handles all wrap-up tasks automatically.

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

These run in **separate context windows** so they can load the full manuscript without crowding your writing session.

| Agent | Model | Purpose | Spawned By |
|-------|-------|---------|------------|
| `continuity-precheck` | Opus | Reads full manuscript + wiki pages, produces compressed Chapter Brief | `write-chapter` |
| `voice-profiler` | Opus | Analyzes POV character's voice across all their chapters, produces Voice Profile | `write-chapter` |
| `chapter-validator` | Sonnet | Checks written chapter for continuity errors and rule violations. Auto-fixes minor, flags major | `write-chapter` |
| `file-updater` | Sonnet | Updates all tracking files and wiki pages after chapter approval | `post-chapter` |
| `manuscript-auditor` | Opus | Deep continuity, consistency, and outline drift audit | `continuity-audit` |
| `session-closer` | Sonnet | Produces session summary and creates session notes file | `end-session` |

## Writing Session Workflow

### Start

```
/project:write-chapter 4
```

That's it. The skill handles context loading, continuity precheck, voice profiling, writing, validation, and presentation.

### Review and Iterate

After Claude presents the chapter (with validation results), read through carefully. Request edits:

> Make the dialogue in paragraph 5 more clipped — she's angry but hiding it.

Iterate until you're satisfied.

### Approve and Update

```
/project:post-chapter
```

### Audit Periodically

Every 2-3 chapters (or at act breaks):

```
/project:continuity-audit
```

### End of Session

```
/project:end-session
```

Handles everything: creates session notes in `session-notes/`, merges to draft-v1, pushes if a remote is configured.

## File Structure

```
CCWritingChapters/
├── manuscript/
│   └── CURRENT_MANUSCRIPT.md        # The growing novel (all chapters)
├── chapters/
│   ├── chapter_1.md                  # Individual chapter files
│   ├── chapter_2.md
│   └── ...
├── wiki/                             # Compiled story knowledge base
│   ├── characters/                   # One page per major character
│   ├── locations/                    # One page per significant location
│   ├── plot-threads/                 # One page per major plot thread
│   ├── world/                        # World mechanics (magic, politics, tech, etc.)
│   ├── themes.md                     # Core themes and manifestations
│   └── timeline.md                   # Chronological event sequence
├── continuity/
│   ├── CONTINUITY_TRACKER.md         # Character states, objects, timeline
│   └── MODIFICATION_LOG.md           # Deviations from plan
├── session-notes/                    # Session summaries
├── FINAL_NOVEL_CONCEPT.md            # Story concept
├── WRITING_RULES.md                  # Prose style guide
├── STORY_RULES.md                    # Narrative constraints
├── WORLD_RULES.md                    # World mechanics
├── EXPANDED_OUTLINE.md               # Full outline
├── CHAPTER_OUTLINE.md                # Chapter breakdown with titles
├── SUPPLEMENTARY_MATERIALS.md        # (Optional) Additional lore and world-building
├── CHAPTER_COMPLETION_STATUS.md      # Progress tracking
├── MISC_STORY_NOTES.md               # Craft notes and decisions
├── CLAUDE.md                         # Writing philosophy and protocols
└── PROMPTS.md                        # Command reference and workflow guide
```

### How Files Flow

```
Planning files (read-only reference)
    ↓
chapters/chapter_X.md             ← written one at a time
    ↓
manuscript/CURRENT_MANUSCRIPT.md  ← chapters appended after approval
```

Tracking files (`CONTINUITY_TRACKER.md`, `MISC_STORY_NOTES.md`, `MODIFICATION_LOG.md`, `CHAPTER_COMPLETION_STATUS.md`) and `wiki/` pages are updated after every chapter and serve as persistent memory across sessions.

## Manuscript Format

Chapters are separated by `---`. Use `* * *` within a chapter for natural breaks (time jumps, location changes).

```markdown
# Chapter 1: [Title]

[Chapter prose...]

* * *

[After a natural break...]

---

# Chapter 2: [Title]

[Chapter prose...]
```

## Creating a Synopsis / Book Jacket Blurb

To generate a synopsis or book jacket blurb at any point during or after writing, prompt Claude with:

```
Read FINAL_NOVEL_CONCEPT.md, EXPANDED_OUTLINE.md, CHAPTER_OUTLINE.md, STORY_RULES.md,
and WORLD_RULES.md. If writing is in progress, also read manuscript/CURRENT_MANUSCRIPT.md
for tone reference.

Write a book jacket blurb (150-200 words) that:
- Opens with a hook that captures the core tension
- Introduces the protagonist and their situation without naming the antagonist
- Escalates to the central conflict
- Ends with a question or unresolved tension that makes the reader need to know more
- Matches the novel's tone and voice
- Never reveals the ending or major twists
- Avoids cliches like "nothing is as it seems" or "will they survive?"

Then write a longer synopsis (500-800 words) suitable for query letters that:
- Covers the full arc including the ending
- Highlights the emotional journey, not just plot events
- Names all major characters and their roles
- Identifies the genre, comparable titles, and target audience
- Includes word count and genre classification

Save the blurb to SYNOPSIS_BLURB.md and the full synopsis to SYNOPSIS_FULL.md.
```

You can also ask for variations:

- **Back cover copy**: More atmospheric, focuses on mood and premise
- **Query letter synopsis**: Includes the ending, aimed at agents/editors
- **Elevator pitch**: 1-2 sentences capturing the core hook
- **Comparative pitch**: "X meets Y" format with comp titles

Example prompt for a quick elevator pitch:

```
Read FINAL_NOVEL_CONCEPT.md. Write a one-sentence elevator pitch and a
two-sentence version. Save to SYNOPSIS_PITCH.md.
```

## Manual Prompting (Fallback)

If you prefer not to use the slash commands, these prompts replicate the workflow:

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

## Tips

- **The tracker is everything.** `CONTINUITY_TRACKER.md` is the compressed memory of your novel. The more detailed it is, the better your continuity.
- **Review the Chapter Brief.** The write-chapter skill shows you the Chapter Brief before writing. If something critical is missing, mention it.
- **Flag issues immediately.** Fixing a continuity error during review costs one edit. Fixing it later costs reading back through many chapters.
- **Don't skip post-chapter.** Every skipped update is compounding debt. The tracking files keep future chapters accurate.
- **Run audits at story beats.** Act breaks, midpoints, and major revelations are natural checkpoints.
- **Chapter files are your archive.** Individual chapter files in `chapters/` are kept alongside the assembled manuscript. If you need to check a specific chapter, it's there.
- **The wiki compounds.** Each chapter makes the wiki richer. By chapter 10, character pages have detailed relationship histories, plot thread pages track every escalation, and the timeline is comprehensive — all without you maintaining it manually.

## Story Wiki

The story wiki is a set of compiled, cross-referenced markdown pages in `wiki/` that break your monolithic planning files into focused, lookupable knowledge. Think of it as a fan wiki for your novel — but maintained by Claude as you write.

### What's In It

| Directory | Content | Example Pages |
|-----------|---------|---------------|
| `wiki/characters/` | One page per major character | `elena-vasquez.md`, `marcus-chen.md` |
| `wiki/locations/` | One page per significant location | `the-observatory.md`, `district-7.md` |
| `wiki/plot-threads/` | One page per major thread | `missing-artifact.md`, `elena-marcus-rivalry.md` |
| `wiki/world/` | World mechanics by type | `magic-system.md`, `political-factions.md` |
| `wiki/themes.md` | Core themes and how they manifest | — |
| `wiki/timeline.md` | Chronological event sequence | — |

### How It's Built

> **Skip this if your BookWeaverAI export included a `wiki/` folder.** The wiki is already built — do a quick review pass of the pages instead. `WIKI_REBUILD_PROMPT.md` from your export rebuilds or extends the wiki any time, with any AI.

After setup, before your first writing session, ask Claude to build the wiki from your planning files:

```
Read all planning files and build the story wiki in wiki/ following the structure
and formats described in CLAUDE.md. Cross-reference between pages.
```

Claude reads your BookWeaverAI exports and creates 10-30+ pages depending on your story's complexity.

### Adding the Wiki Later (Already Set Up or Mid-Draft)

You can add a wiki to an existing project at any time — even after you've started writing. There's nothing to configure: the agents use the wiki automatically the moment a `wiki/` folder is present at your project root. No re-clone, no setup edits.

**If you have a wiki from BookWeaverAI** (it was in your export, or you built it on the Story Wiki page and re-exported), copy just that folder in — it won't touch your manuscript or tracking files:

```bash
# run from your project root
unzip -o ~/Downloads/Your_Project_BookWeaver_Export.zip -d /tmp/bwa-export
cp -R /tmp/bwa-export/wiki ./wiki
git add wiki && git commit -m "Add Story Wiki"
```

**No wiki to copy?** Run `WIKI_REBUILD_PROMPT.md` from your export in Claude Code, or just ask Claude to build it (see *How It's Built* above).

**One extra step if you've already drafted chapters:** the wiki is built from your *planning* files, so it won't yet reflect what actually happened on the page. Bring it current once — after that it maintains itself:

```
I just added the wiki/ folder. Read the manuscript so far and update the wiki pages
to match what's actually been written — relationships, revealed details, plot-thread
advancement, and timeline.
```

Or run `/project:continuity-audit` — the auditor checks the wiki against your manuscript and flags anything stale. From here on, `post-chapter` keeps it current automatically.

### How It Stays Current

After every chapter, the `post-chapter` workflow updates any wiki pages affected by what happened. Character relationships shifted? Character page updated. New location details established? Location page updated. Plot thread advanced? Thread page updated. Timeline event occurred? Timeline updated.

You don't maintain the wiki manually — it grows with your manuscript.

### How It Helps Writing

The `continuity-precheck` agent reads relevant wiki pages when building the Chapter Brief. Instead of scanning 60K+ tokens of raw planning output to find a character detail, it reads the 500-word character page directly. This means:

- **Faster, more accurate prechecks** — the agent finds what it needs without scanning everything
- **Better continuity** — compiled knowledge doesn't get lost in long documents
- **Smaller writing context** — more room for the actual chapter in the context window

### Wiki vs. Continuity Tracker

These serve different purposes and both are needed:

| | Continuity Tracker | Story Wiki |
|---|---|---|
| **Tracks** | Current state (where is everyone now?) | Permanent knowledge (who is everyone?) |
| **Changes** | Overwrites with latest state | Accumulates history |
| **Scope** | Characters, objects, timeline at this moment | Full reference: arcs, relationships, world systems, themes |
| **Used for** | "Where did we leave Character A?" | "What are Character A's speech patterns?" |
