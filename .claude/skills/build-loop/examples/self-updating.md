# Worked example: a self-updating discovery page

Generalized from a loop that has run every weekday since December 2026 at a B2B software company. Names are fictional (Northwind sells the product; Contoso and Fabrikam are prospects). Use it as the shape for any **self-updating** loop; ground every detail in the team's own page and calls.

## The spec

| Decision | This loop |
|---|---|
| Page | "Discovery Playbook", workspace-shared, in the Sales Playbook folder |
| Owner | The GTM leader who owns discovery. The evaluator runs on their agent (Professional; one of its five automated slots) |
| Evaluator | "Playbook Loop: Discovery". `triggerType: SCHEDULE`, `0 7 * * 1-5`, `America/New_York`, slash command `/loop-discovery-daily` for on-demand runs with a date range |
| Attachments | The playbook ("The page this loop maintains"), plus read-only guardrails: pricing and what not to promise, positioning, the team's learnings page, the current deck notes, the deal card template |
| Connectors | The CRM, read-only, for one batched lookup of segment and open opportunity. Scheduled at 7:00; the other loop sharing the connector runs at 7:15 |
| Bounds | `auto_apply`: add an evidence bullet, add an Emerging item, promote an Emerging item to What's working, add an Open question. `never_auto`: the Playbook section, deleting evidence, renumbering items, pricing or positioning language. At most 5 edits per run |
| Evidence | A new pattern parks in Emerging until 3 or more calls from 3 or more accounts back it, counted across days; then it's promoted. A conflict with the page is flagged with both quotes, never replaced |
| Notification | A team Slack channel (`slackNotificationChannels`: its SlackChannel UUID; the Day AI app is a member), only when the page changed: what changed and why, quotes, call links from `get_share_url`. Monday roll-up always. The email via `send_notification` reaches only the owner, so the team hears through Slack |
| Change log | The page's Changelog section: one dated entry every run, quiet days included, ending `Calls checked: {ids}` |
| Review | The owner reads the Changelog daily for the first week before reps are pointed at the page, then weekly; a `/build-loop review` monthly |

## The page

```
Discovery Playbook
  Goal: first calls that end with a dated next step (baseline 9 of 20, Nov)
  1. Playbook            ← locked: changed by the owner only
  2. What's working      ← W1, W2, … each with its evidence bullets
  3. Changelog           ← one entry per run
  4. Emerging themes     ← E1, E2, … patterns with 1-2 calls so far
  5. Open questions      ← Q1, Q2, … for the owner to answer
```

Item ids are never reused or renumbered, so an edit can anchor on "W4 ·" plus the headline and match exactly one place.

## What each run does

1. `read_page` the playbook, following `nextCursor` until `hasMore` is false.
2. Read the guardrail pages; for one section of a long page, `search_page` with a short, non-empty query.
3. Window start = the `Window end` of the newest Changelog entry (first run: 24 hours, or 72 on a Monday). Collect every id from past `Calls checked` lines.
4. `search_objects` on `native_meetingrecording`: `timeframeStart` at the window start, `status/latest/code` eq `READY`, returning only `title`, `topic`, `description`, `descriptionBullets`. Never `attendees`: that property doesn't exist on recordings, and asking for it failed three of four runs on a sibling skill.
5. Keep first and discovery calls; skip internal calls, no-shows and syncs, and any id already checked.
6. `get_context_for_meeting_recording_citations` for up to 4 calls, one call per recording with all topics in it.
7. Merge: reinforce an item (evidence bullet), flag a conflict, add to Emerging, or promote an Emerging item that now has 3 calls from 3 accounts.
8. Targeted `update_page` edits only, each anchored on a whole heading or an item's id and headline, re-reading the section right before the edit.
9. A dated Changelog entry, even on a quiet day: `Dec 21: window Dec 20 07:00 to Dec 21 07:00. 2 changes (W4 evidence, E7 added). Calls checked: {ids}`.
10. Slack post only if the page changed; Monday roll-up regardless.

## The trade-off, written into the spec

Automatic edits mean the page changes without anyone clicking. The mitigations: targeted edits only, no evidence ever deleted, conflicts flagged rather than resolved, the Playbook section locked, and every change in the Changelog with its calls. The owner reads the first week of the Changelog before reps are pointed at the page.

## What went wrong in production, and the fix now in the template

- `search_objects` asked for `attendees` and `summary`: not properties of a recording. Fixed by requesting only real fields (`read_crm_schema`) and using the `attendee` relationship.
- `update_page` refused edits: "oldContentMatch not found" (copied from memory, not the live HTML), "matches in 3 places" (anchored on "Evidence:"), "would leave an empty `<p>`" (anchored partway through a paragraph). Fixed by the recovery lines in the prompt (CLAUDE.md, "Editing pages safely").
- `search_page` called with more than 5 queries, or an empty one. Fixed by "1 to 5 short queries, never empty".

## Verify

Trigger one manual run (`/loop-discovery-daily for calls stored since yesterday 7:00am ET`), then let the next scheduled run start where it ended. Check with `get_history`: the run completed; no unknown-property error; every `search_page` had a non-empty query; writes landed only on the playbook's page id; there is a Changelog line with `Calls checked`; no evidence was removed; `notification.delivered` is true.
