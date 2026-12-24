---
id: <slug-matching-filename>
title: <the page this loop keeps current, e.g. "Discovery Playbook">
mode: human-in-the-loop          # library | self-updating | human-in-the-loop
owner: <email>                   # owns the page and the evaluator skill; must appear in workspace/PEOPLE.md
decision_makers: []              # human-in-the-loop: who changes statuses on the decision log
page: { id: , title: , folder: } # Day AI ids; blank until /build-loop deploys
decision_log: { id: }            # human-in-the-loop only
evaluator:
  skill_id:
  agent_id:                      # the owner's agent; one automated slot
  slash:                         # for on-demand runs with a date range
  trigger: "15 7 * * 1-5"        # minutes 0/15/30/45 only
  timezone: <IANA, e.g. America/New_York>
  attachments: []                # page, decision log, read-only guardrail pages (max 10)
  connectors: []                 # mcpProviders, read-only; must be connected by the owner
  private_data_access: off       # the owner switches it off in Day AI; the MCP can't
bounds:                          # self-updating only
  auto_apply: []                 # narrow, additive edit categories
  never_auto: []                 # locked sections, removals, renumbering, pricing/positioning
  max_edits_per_run: 5
evidence: <e.g. "promote at 3+ calls from 3+ accounts, across days; conflicts flagged with both quotes">
notify:
  slack_channel:                 # Day AI SlackChannel UUID; the Day AI app must be in it
  mentions: []                   # emails tagged only when there is something to decide
  when: <e.g. "only when the page changed; Monday roll-up always">
change_log: <"page Changelog" | "decision log Run history">
review: <who reads what, how often; /build-loop review cadence>
consumers: []                    # skill ids (and agents) that attach the page
goal: <what "better" means for this page>
baseline: <where it stands today, with a date>
initiative: <slug, if a loop serves one>
---

# <title>

## Why this loop
<What outcome it learns from, why this page, why this mode.>

## Tests
<The two past-window runs and the first scheduled run: dates, what was checked, what was fixed.>

## Changelog
<!-- append-only: date — what changed in the loop's config (mode, bounds, cadence, owner) — approved by -->
- <YYYY-MM-DD> — created.
