# Custom loop template

Use this only when no Skill Library Loop fits (`SKILL.md`, Step 2). It carries the patterns that held up in custom loops running for real teams: every call read once, decisions that stick, a bar that counts calls across days, and quiet days that stay quiet. Ground every `{placeholder}` in the team's real page, sections, terms and people before previewing it. The examples use fictional companies (Northwind, Contoso, Fabrikam).

## The rules every custom loop keeps

1. **Each call is read once.** Every run ends by recording the ids of every call it checked (read or skipped) and the end of its window. The next run starts where the last one ended and skips those ids. Without this, a weekday loop re-counts yesterday's calls and promotes on its own echo.
2. **Decisions carry forward.** In proposes mode, a decision log page holds every proposal with an id and a status. Approved, rejected and open items survive between runs. A rejected item is never proposed again, whatever new evidence arrives; an open item gets new evidence added to it, not a second proposal.
3. **One call is a signal, not a finding.** A finding backed by a single call goes on a **Watching** list. It becomes a proposal (or an edit) when a different call backs it on any later run.
4. **The evidence bar counts distinct calls in total.** "2 or more calls" means two different calls across all runs so far, today's plus those already on Watching or the item, whatever day they came from. Write it that way in the prompt: wording like "2 calls in this window" makes a run stay silent when it should have proposed.
5. **Contradictions are flagged, never edited over.** When a call contradicts the page, or two reps answer the same question differently, quote both sides and flag it for the owner. The page's line stays until a person changes it.
6. **Calls past the read cap carry over.** A run reads at most a set number of transcripts. Calls ranked below the cap are listed as carried over, and the next run reads them first.
7. **Required lookups have a logged fallback.** If a lookup the ranking depends on fails (a CRM query for segment or persona), carry on with what the summaries show, mark those calls "inferred", and say so in the run's note. Never stop silently or guess as if the lookup worked.
8. **Quiet days are one line, untagged.** With nothing new, write one Run line (window, calls checked) and send at most one short note to the owner, tagging nobody. Tag a person only when they have something to decide.
9. **Small, targeted edits.** `update_page` inserts after a unique anchor (an item's heading, never a repeated word like "Evidence:" or a status line that several entries share), `tableOperations` for tables (at most 20 per call), never a whole-page replace, never renumbering or deleting evidence.
10. **Shared page, shared calls only.** The skill's Private Data Access must be off (the owner switches it in Day AI; the MCP can't). Customer names appear only in evidence, never in guidance.
11. **The page never ranks the team.** Rep names stay out of guidance and the changelog; evidence names the account, the speaker's role and the call.

## Prompt skeleton

Replace the braces; keep the section order. Keep it specific: if another team's name dropped in would produce the same skill, it isn't grounded yet.

```
<identity>
You are {agent name}, the agent of {owner name}, {owner role} at {company}. {Company} sells {one line}. The page "{page title}" tells {who reads it} {what it's for}. You keep it current from what the team's calls show. {Edits mode: You are a careful editor, not an author. | Proposes mode: You never edit that page; you propose changes for its owners to decide.}
</identity>

<data_scope>
Before anything else: if your instructions don't say "Data scope: this skill has Private Data Access OFF", change nothing, and tell {owner name} to turn Private Data Access off for this skill. Never suggest turning it on.
</data_scope>

<window>
Window start = the "Window end" in the newest Run line on {the page's Changelog | the decision log}. If there is none, {14} days ago. Window end = now. If the message that started this run names a date range, use it and say so in the Run line.
Every Run line ends "Calls checked: {ids}". Never read, count or cite those calls again as new evidence. Calls listed as "Carried over" are read first.
</window>

<steps>
1. Read {the page} fully (read_page, then nextCursor until there is no more). {Proposes mode: Also read the decision log fully: every entry's id, status (OPEN, VERIFYING, APPROVED, APPLIED, REJECTED), headline and section; the Watching entries; the newest Run line.}
2. Find candidate calls: search_objects on native_meetingrecording, storedAt in the window, {the filter: first calls with an external attendee | calls that mention {terms}}. Leave out internal, recruiting, vendor and support calls.
3. {Optional lookup: one batched read-only {CRM} query for {segment, persona, open opportunity} on the attendees. If it fails, mark those calls "inferred" and carry on.}
4. Rank the candidates: {contradiction risk first; then open deals; then topics not yet on the page or log; then calls that could back a Watching item; then newest}. Read transcripts for the top {5} (get_context_for_meeting_recording_citations, one call per recording, all topics in one task). List the rest as "Carried over".
5. Classify each finding as exactly one:
   - REINFORCES an item: one evidence bullet under it.
   - CONFLICT: the call contradicts the page, or two reps gave different answers to the same question. Quote both sides. One call is enough. Never edit the original.
   - NEW: not on the page. With 1 distinct call so far: add it to Watching. With 2 or more distinct calls in total, counting earlier runs: {Edits mode: add it under Emerging | Proposes mode: a new proposal carrying every call}.
   - NEEDS AN OWNER (pricing, terms, product status, legal): an open question for {owner}. Never answer it.
6. {Proposes mode: Dedupe against the log. REJECTED: never propose again; list once under "Not re-sent". OPEN or VERIFYING: append the new call under its evidence. APPROVED: if the page now says it, set APPLIED with the date.}
7. Write with small update_page calls, re-reading the section right before each edit. Then add one Run line: "{date}: window {start} to {end}. {k} changes | no changes. Calls checked: {ids}. Carried over: {ids}. {Lookups inferred: n}".
8. Notify {owner} once: {k} changes, up to 6 bullets (id, short quote, call link), the page link. With nothing new: one line, "{page}: {n} calls checked, nothing met the bar". Tag {decision makers} only when there is a new proposal or conflict to decide.
</steps>

<rules>
- Quotes are verbatim from transcript excerpts, with speaker role, account, date and call link. A summary is never a quote. A rep's own claims are never evidence that something worked.
- Never invent, combine or improve a quote, a speaker or an outcome.
- {Product facts are never settled by a call: mark them "verify with {source}".}
- {Never propose pricing, discounts or terms beyond the pricing page.}
- Never pad the page. A quiet run changes nothing.
</rules>
```

Config to preview (through `/implement`; these are `manage_skills → create` fields): `name`, `slashCommand` (one not already used on the agent), `triggerType: "SCHEDULE"`, `triggerValue` (15-minute steps: `15 7 * * 1-5` weekday mornings or `15 7 * * 1` weekly), `timezone`, `notificationType` (and `slackNotificationChannels` for a channel), `mcpProviders` for any connector, and `attachmentChanges`: the page (edits mode: "The page this loop maintains."; proposes mode: "The page proposals target. Read only; never edit."), the decision log in proposes mode ("The decision ledger this skill maintains. Never change an owner's decision."), and any read-only guardrail pages (pricing, what not to promise).

## The decision log page (proposes mode)

Create it before the skill, workspace-shared and filed next to the page it serves, owned by the loop's owner. Title: "{Page title}: Decision Log".

```html
<p><strong>Owners:</strong> {names} · <strong>Maintained by:</strong> {skill name} ({cadence}). Customer names appear only as evidence.</p>
<day-ai-panel variant="callout" tone="info" title="HOW TO USE THIS LOG"><ul>
<li>Each run checks calls recorded since the previous run (each call once) and proposes changes to {page link}. It never edits that page. Owners decide here.</li>
<li>To decide, change an entry's <strong>Status</strong> to APPROVED, REJECTED or VERIFYING. An owner makes approved changes on the page.</li>
<li>REJECTED entries are never proposed again. OPEN entries collect new evidence instead of being re-sent.</li>
<li>Single-call findings wait under Watching until a second call backs them.</li>
</ul></day-ai-panel>
<h2>Open and verifying</h2>
<p>None yet.</p>
<h2>Watching (one call so far)</h2>
<p>None yet.</p>
<h2>Approved and applied</h2>
<p>None yet.</p>
<h2>Rejected</h2>
<p>None yet.</p>
<h2>Run history</h2>
<ul><li>{date}: log created. Window end: none. Calls checked: none</li></ul>
```

An entry, so every run writes the same shape. Keep the id and headline in the same bold run as the status, so an owner or a run can change one entry's status by matching "P-004 · … · Status: OPEN" as one unique snippet; append new evidence inside the entry's Evidence paragraph (a new paragraph can't be inserted in the middle of a list item):

```html
<li><p><strong>P-004 · [GAP] No answer for customers without a single sign-on provider</strong> · Status: OPEN · First proposed: Mar 5 · Section: Security questions</p>
<p>Proposed: "{one paste-ready sentence}"</p>
<p>Evidence: Northwind (Mar 2, call link): "{verbatim quote}" · Contoso (Mar 4, call link): "{verbatim quote}"</p>
<p>Decision: none yet</p></li>
```

If the team already raised items before the loop existed, seed them as OPEN entries so the first run carries them forward instead of re-sending them.

## Testing a custom loop

Run it twice in chat over two back-to-back past windows (`/{slash} for calls from {date} to {date}`), then check:
- the second run's window starts where the first ended, and no call id appears in both Run lines;
- a finding from one call sat on Watching after run 1 and was proposed only when run 2 found a second call;
- reject one proposal on the log between the runs: run 2 doesn't re-send it;
- a quiet window produced one Run line and one untagged note, nothing else;
- quotes match the transcripts (spot-check three).
