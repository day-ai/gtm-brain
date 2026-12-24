# Worked example: human-in-the-loop recommendations

Generalized from a loop that has run every weekday since December 2026 at a B2B software company. Names are fictional. Use it as the shape for any **human-in-the-loop** loop: the target page's facts come from somewhere a call can't settle, so the evaluator proposes and an owner decides.

## The spec

| Decision | This loop |
|---|---|
| Target page | "Data Capture Paths and Positioning": how each product feature collects data, and how reps should position it. Its facts come from a monthly field reference owned by product, so **the loop never edits it** |
| Decision log | "Data Capture Paths and Positioning: Decision Log", workspace-shared, next to the target page. The only page the loop writes |
| Owner | RevOps. The evaluator runs on their agent; decision makers are RevOps and the product marketing lead |
| Evaluator | "Playbook Loop: Capture Paths (recommendations)". `triggerType: SCHEDULE`, `15 7 * * 1-5` (staggered from the 7:00 loop that shares the CRM connector), slash command for on-demand runs |
| Attachments | The decision log ("The decision ledger this skill maintains. Never change an owner's decision."), the target page ("The page proposals target. Read only; never edit."), a related watch-list page (read only), the pricing page (read only) |
| Connectors | The CRM, read-only, one batched query per run to tag attendees |
| Evidence | RISK (a rep contradicted the page on a call): one call is enough. GAP, WORKS, ESCALATE: 2 or more calls, counted across days. STALE?: always "verify in the field reference", never settled as fact |
| Notification | The team Slack channel, only when there is a new proposal: at most 5, tagging the page's decision makers (`slackMentions`). The skill owner also gets the email (`send_notification` reaches only them). Monday roll-up always |
| Change log | Run history on the decision log |
| Review | Decision makers change statuses on the log at least weekly, or OPEN items pile up; the Monday roll-up is the prompt |

## The decision log entry

```
CP-012 · [GAP] No answer for prospects who block browser extensions · Status: OPEN · First proposed: Dec 18 · Section: Capture paths
Proposed: "{one paste-ready sentence for the target page}"
Evidence: Contoso (Dec 16, call link): "{verbatim quote}" · Fabrikam (Dec 18, call link): "{verbatim quote}"
Decision: none yet
```

Statuses: OPEN, VERIFYING, APPROVED, APPLIED, REJECTED. The full page template is in [`../custom-loop.md`](../custom-loop.md).

Run history lines: `Dec 21: 1 new proposal (CP-012), 3 Watching, 4 open. Window: Dec 20 07:15 to Dec 21 07:15. 14 read, 6 triaged. Calls checked: {ids}`.

## What each run does

1. Read the decision log fully: every entry, every status, Watching, the newest Run history line.
2. Read the target page; `search_page` (1 to 5 short queries) for the exact current lines a proposal would change.
3. Read the watch-list page, read-only.
4. Find candidate calls: `search_objects` on `native_meetingrecording` in the window, `status/latest/code` eq `READY`, with `content` contains searches for the topic's words. Drop ids already checked.
5. One batched read-only CRM query to tag attendees, then rank: RISK signals, prospects with an open opportunity, topics not yet on the log, second calls for Watching items, newest.
6. Pull transcripts for the top ~5, noting "M of N relevant lines"; if lines were dropped, one narrower second pull.
7. Classify each finding: RISK, GAP, WORKS, ESCALATE or STALE?, applying the evidence bar above.
8. Dedupe against the log: REJECTED is never re-proposed; OPEN gets the new evidence appended; APPROVED becomes APPLIED once the target page says it.
9. Targeted `update_page` edits on the **decision log only**, re-reading each section right before the edit.
10. Slack post (at most 5 new proposals, owners tagged) only when there's a new proposal, plus the email to the skill owner. If a mention can't be resolved, the post fails as a whole: resend without that person and say so.
11. Monday roll-up regardless.

## Guardrails written into the prompt

- Quotes are verbatim; a summary is never a quote.
- Customer names appear only in evidence, never in proposed wording.
- No pricing or terms proposals beyond the pricing page: raise a RISK and route it to the owners instead.
- Never write to customer records.

## The human side, written into the deploy notes

The loop is only as good as its decisions. Owners change statuses at least weekly; an approved item is copied onto the target page by a person (or through `/sync-pages push brain`), and the next run marks it APPLIED. If OPEN items pile up for two weeks, the loop is a report, not a loop: raise it at the review.

## Verify

As for the self-updating example, plus: writes landed only on the decision log's page id (never the target page), a rejected entry between two test runs wasn't re-sent, and a one-call finding sat in Watching until a second call backed it.
