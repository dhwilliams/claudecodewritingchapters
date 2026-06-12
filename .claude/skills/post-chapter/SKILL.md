---
name: post-chapter
description: After chapter approval, update all tracking files, append to manuscript, and commit. Run this after you approve a chapter.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Task
---

The user has approved the most recently written chapter. Execute all post-chapter updates following the CLAUDE.md protocol. Do every step in order. Do not skip any.

## Step 1: Identify the Chapter

Determine which chapter was just written. Check conversation context or find the most recently modified file in `chapters/`. Note the chapter number and title.

## Step 2: Spawn File Updater Agent

**Spawn the `file-updater` agent** using the Task tool. Pass it:
- The chapter number
- The chapter file path

The agent handles all mechanical updates in its own context:
- Appending the chapter to the manuscript
- Updating continuity tracker
- Updating story notes
- Updating modification log (if deviations exist)
- Updating affected wiki pages (characters, locations, plot threads, world, timeline)
- Updating chapter completion status
- Git commit

Wait for the agent to complete.

## Step 3: Verify Updates

After the agent finishes, do a quick verification:
- Confirm `manuscript/CURRENT_MANUSCRIPT.md` contains the new chapter
- Confirm `continuity/CONTINUITY_TRACKER.md` was updated with new details
- Confirm `CHAPTER_COMPLETION_STATUS.md` was updated
- Spot-check that wiki pages affected by the chapter were updated (at minimum, the POV character's page if anything about them changed)

If anything was missed, fix it directly.

## Step 4: Report

Tell the user:
- Which files were updated
- Current progress: chapters completed / total chapters
- Word count of this chapter
- Total manuscript word count
- Next chapter in the queue
- Any continuity notes or concerns that emerged during the update
