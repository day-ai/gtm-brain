# Loops

A **loop** keeps one brain page improving from the team's own outcomes: an evaluator skill reads new calls, the page changes (or a change is proposed and an owner decides), and the skills that prep the next calls read the page. This folder is the registry of the loops this team runs: one file per loop, so `/start`, `/brain-health` and `/agent-audit` can check that each one is actually turning.

`/build-loop` is the only way in. It checks what's already there, picks the mode, sets the loop up, tests it, and writes the file here. `/build-loop review <loop>` runs the deeper pass from Claude Code.

## The three modes

| Mode | The page changes by | Default for |
|---|---|---|
| `library` | A Day AI Skill Library Loop, within its own fixed rules | Discovery, objections, messaging, competitive, when weekly suits |
| `self-updating` | Bounded automatic edits: targeted, evidence-cited, logged in the page's Changelog | Additive content where a wrong line is cheap to undo |
| `human-in-the-loop` | Proposals on a separate decision log; an owner decides, a person edits the page | Anything a call can't settle: pricing, terms, positioning claims, product status |

When unsure, start human in the loop. Changing a loop's mode or its bounds is a reviewed skill update through `/build-loop`, never a silent edit.

## Loops vs. initiatives

An initiative (`initiatives/`) is **bounded**: it has a target date and finishes. A loop is **standing**: it runs for as long as the team sells. Standing up a loop is often an initiative's success criterion ("discovery playbook self-updating by Q1"); the file here is what remains after that initiative succeeds.

## Loops and `/sync-pages`

**Day AI is the master for a loop's page.** `/sync-pages pull brain` copies it into `brain/` like any knowledge page; a hand edit goes back with `/sync-pages push brain` as targeted edits that never touch evidence, item ids, statuses an owner set, or past change-log entries, and add one dated line saying a person made the change. The evaluator re-reads each section right before it edits, so a person's edit and a loop's edit don't overwrite each other.

This file holds the loop's **configuration** (owner, ids, bounds, cadence), never the page's content.

## Who reads this folder

- `/build-loop` writes it, and reads it first so it never builds a second loop on the same page.
- `/start` lists the loops with the initiatives, so a stalled one is visible every session.
- `/brain-health` checks each loop: the skill still on its owner's agent and firing, writes only on the allowed page, decisions being made, consumers still attached.
- `/agent-audit` scores whether each loop delivers (`manage_skills → get_history`), not whether it's configured.

Copy [`TEMPLATE.md`](./TEMPLATE.md). The two production-shaped examples are in [`.claude/skills/build-loop/examples/`](../.claude/skills/build-loop/examples/).
