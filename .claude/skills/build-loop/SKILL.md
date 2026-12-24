---
name: build-loop
description: >-
  Build a loop around a brain page: make a team playbook page (discovery,
  objections, messaging, competitive, positioning, an FAQ) improve itself
  from real calls, and make the team's agents read it. The one entry point
  for loops: it picks the mode (a Skill Library Loop, a self-updating page
  with bounded automatic edits, or a human-in-the-loop decision log an owner
  approves), then sets up the page owner, the evaluator skill (trigger, slot,
  attachments, connectors), the edit bounds, the evidence rule, the
  notification path, the change log and the review cadence, previews it,
  tests it, and records it in loops/. `review` runs a deeper pass from
  Claude Code. Use when someone says "build a loop", "make this page update
  itself", "keep our playbook current from calls". Not Claude Code's /loop.
  Usage: /build-loop [topic or page] | /build-loop review <loop>
metadata:
  internal: true
---

# /build-loop

A **loop** is an agent that improves the team's work from its own outcomes. It has three parts, and it isn't a loop without all three:

1. **Outcome.** Something the team's work produces that can be judged: a call where a question opened the buyer up or fell flat, an objection answered or not, a deal that moved.
2. **Living page.** A workspace-shared Day AI page that records what those outcomes taught, kept current by an **evaluator skill** that reads new calls and edits the page (self-updating) or proposes edits a person decides (human in the loop).
3. **Steering.** The page is **attached** to the skills that produce the next outcomes (meeting prep, deal coaching, follow-up drafting), so every run reads the current version.

A scheduled report is not a loop: findings that stop in someone's inbox change nothing. A page no skill reads is not a loop either: it's a playbook going stale. If you can't trace the full circle (calls → page updated → skills read it → next calls), it isn't one; say so.

$ARGUMENTS

- **A topic or page** → build (Steps 1 to 7). If neither is given, ask which playbook the team most wants to stay current, and suggest discovery: every seller runs it, the calls are recorded, and what happens next is visible.
- **`review <loop>`** → the deeper pass from Claude Code (Review, below), for a loop already recorded in `loops/`.

**Operator state.** Connected Owner/Admin: the whole flow. Connected Member: you can build a loop on an agent you own and attach pages to your own skills; adding to a teammate's agent, or reading their skills, needs Admin or Owner, so say what's blocked. Pre-signup: design the loop into `rollouts/preflight/` (the page into `PAGES/`, the evaluator into `SKILLS/` with `GROUND-AFTER-CONNECT` for page ids, the owner's agent and the recording check) and write its `loops/<slug>.md` with blank ids; nothing is checked live.

**First loop in session one.** A loop on one page can be the operator's first win (`/start`, Step 3b). It doesn't need a prior `/audit` or `/agent-audit`: Steps 1 and 2 are its audit, and Step 5's inline preview is the approval. Keep it to one page and one evaluator skill.

---

## Step 1: Check what's there

Do all of this before recommending anything. Each check has a wrong answer that breaks the loop later.

1. **The page.** Read `brain/INDEX.md` if it exists (`/sync-pages pull brain` keeps it current), then `search_objects` on `native_page` for the topic and `read_page` the candidates. (`search_page` searches *inside* one page you already have; it doesn't find pages.) A team that already has a "First Call Guide" keeps it: the loop adopts that page, it doesn't start a second one. Note the page's owner and whether it's shared with the workspace (`get_share_url`).
2. **A loop already running.** Read `loops/` first. Then list skills across the workspace (`assistant_settings → list`, then `manage_skills → list` per agent; Admin/Owner sees every agent). Look for a library Loop on the same topic (its slash command, e.g. `loop-discovery`) and for any skill that attaches the page and edits it. **If someone already runs this loop, don't add a second one**: two evaluators read the same calls and count them twice. Offer to attach the page to more skills instead, or to move the loop to the right owner.
3. **Calls it can see.** A loop that writes a shared page reads only **recordings shared with the workspace**, so nothing private ends up on the page. `search_objects` on `native_meetingrecording` with `timeframeStart` 30 days back and `status/latest/code` eq `READY` (only READY recordings have a transcript), and estimate how many on-topic calls are shared. Under about 5 a week, say the loop will be quiet most weeks and point to the fix (recording and sharing settings: `workspace/TECH_STACK.md`, `workspace/PRIVACY.md`) before building it.
4. **A free slot.** The evaluator runs on the page owner's agent and takes one automated slot on it (`assistant_settings → list` returns each agent's tier and `automatedSkillSlots` with `max`, `used` and `free`). A Professional agent has five: the four library Loops plus a daily briefing fill it. If the owner's agent is full, say which skill would have to give way, or recommend a different host, with the cost (`docs/playbooks/choose-a-tier.md`). Loops need Professional or higher.

Report the four findings in four lines before going on.

## Step 2: Pick the mode

There are three ways to run a loop. Pick one, say why in a sentence, and let the operator overrule it.

| Mode | The page changes by | Use it when | Reference |
|---|---|---|---|
| **Library Loop** | The Loop edits it within Day AI's fixed rules, weekly | The topic is one the Skill Library covers (discovery, objections, messaging, competitive) and weekly suits the team | [`docs/SKILL_LIBRARY.md`](../../../docs/SKILL_LIBRARY.md), Step 3a |
| **Self-updating** | The evaluator makes **bounded automatic edits**: targeted, evidence-cited, logged | The content is additive and a wrong line is cheap to undo: discovery questions, talk tracks, what's working, objection answers | [`examples/self-updating.md`](examples/self-updating.md) |
| **Human in the loop** | The evaluator **proposes** on a separate decision log; an owner accepts or rejects; a person edits the page | A call can't settle it: pricing, packaging, terms, positioning claims, legal or security answers, what's live vs. in beta, anything sourced from another system of record | [`examples/human-in-the-loop.md`](examples/human-in-the-loop.md) |

**Prefer the library Loop** when it fits: it's maintained by Day AI and needs nothing else. Confirm what's available with `manage_skills → list_catalog` on the owner's agent (the live catalog wins over `docs/SKILL_LIBRARY.md`). Build a custom loop only when none fits: a topic the library doesn't cover, a page that needs an owner to approve every change, a lookup the library can't do (a CRM connector for segment or persona), or a different cadence or channel (weekday mornings, a team Slack channel with the owners tagged).

**When unsure between the two custom modes, start human in the loop.** Move to self-updating once the owner has accepted most proposals for a few weeks; the switch is a reviewed skill update (Step 5), never a silent drift.

## Step 3a: Add the library Loop

This is the path in [`docs/playbooks/deploy-library-skills.md`](../../../docs/playbooks/deploy-library-skills.md). Preview, then on approval:

1. **Add it to the page owner's agent**: `manage_skills → list_catalog` with `targetAssistantId`, then `add_from_catalog` with `skillId` set to the Loop's catalog `id` (e.g. `day-library-template-loop-discovery`). One owner per loop.
2. **Attach the team's page before the first run.** `manage_skills → get` the new skill, then `update` with `attachmentChanges` upsert of the page id and the instruction `Enablement Loop page: the page this loop maintains.` An attached page is the first place a Loop looks, so it adopts that page, adds only the sections its template lacks, and never creates a second one. Without it, the Loop makes its own page and the team ends up with two playbooks.
3. **Read its settings** (`manage_skills → get`): the folder, schedule and channel it names. Don't assume them; they change between versions. Point the channel where the owner will see it.
4. If there's no page yet, let the Loop create one on its first run (it backfills 30 days), and attach it to the consumers afterwards (Step 6).

Then go to Step 6.

## Step 3b: Write the loop spec (custom loops)

A custom loop is eight decisions. Make each one explicitly, ground it in the team's real page and people, and write it into `loops/<slug>.md` (from [`loops/TEMPLATE.md`](../../../loops/TEMPLATE.md)). The preview in Step 5 shows all eight.

1. **Page ownership.** One named human owns the page: they decide what's core, read the first week of changes, and own the evaluator skill on their agent. For human in the loop, also name the **decision makers** (often the same person) who change statuses on the log. A loop with no owner is a document going stale with extra steps.
2. **The evaluator skill.** On the owner's agent (one automated slot). `triggerType: "SCHEDULE"`, `triggerValue` in 15-minute steps only (`15 7 * * 1-5` weekday mornings, `15 7 * * 1` weekly; `0` is also a 15-minute step), and an IANA `timezone`. Stagger it from other skills on the same agent and from any skill that uses the same connector (7:00 vs 7:15). Give it a `slashCommand` so the owner can run it on demand with a date range. **Attachments** (up to 10): the page it maintains, the decision log (human in the loop), and read-only guardrail pages (pricing and what not to promise, positioning). **Connectors** (`mcpProviders`) only if the ranking needs one, read-only.
3. **Bounds for automatic edits** (self-updating only). Write them into the prompt verbatim:
   - `auto_apply`: narrow, additive categories ("add an evidence bullet", "add an item to Emerging", "promote an Emerging item to What's working").
   - `never_auto`: always proposals or flags: locked sections (the core playbook, the qualification framework), removals, renumbering, pricing and positioning language.
   - `max_edits_per_run` (3 to 5 is typical); anything beyond waits for the next run.
   - Edits are targeted `update_page` calls only: never a full replace, never deleting evidence, never renumbering items.
4. **The evidence and citation rule.** One call is a signal, not a finding: it goes on **Watching** (or Emerging). An item is promoted or proposed when distinct calls back it **across days** (self-updating: 3 or more calls from 3 or more accounts; human in the loop: 2 or more calls). A contradiction is flagged with both quotes, never edited over; one call is enough to flag it. Every claim cites a verbatim transcript quote with speaker role, account, date and a call link from `get_share_url`. A summary is never a quote, and a rep's own claim is never evidence that something worked.
5. **The notification path.** `send_notification` email and DM reach **only the skill's owner**; it can't email or DM anyone else. Everyone else hears through a **Slack channel** set in the skill's `slackNotificationChannels` (a Day AI SlackChannel UUID; the Day AI Slack app must be in the channel; a Slack Connect channel only when explicitly configured), with the people to tag in `slackMentions` by email. If one mention can't be resolved, the whole post fails, so the prompt says to resend without that person. Post only when something changed or needs a decision, plus a Monday roll-up; a quiet day sends nothing, or one untagged line to the owner.
6. **The change log.** Self-updating: a Changelog section on the page itself. Human in the loop: Run history on the decision log. Every run writes one dated line, quiet days included, ending `Calls checked: {ids}`. That line is the loop's memory: the next run's window starts at its `Window end` and skips those ids, so no call is counted twice.
7. **Private Data Access off.** A skill created over the MCP starts with Private Data Access on, and the MCP can't change it. The owner switches it off in Day AI before the first scheduled run; the prompt's first step refuses to edit until it's off. They also connect any connector the skill names: a scheduled run can't ask for sign-in.
8. **The review cadence.** Who reads what, how often: the owner reads the Changelog (or the log) daily for the first week, then weekly; for human in the loop, decision makers change statuses at least weekly or OPEN items pile up (the Monday roll-up is the prompt); and a `/build-loop review` monthly or after a structural change.

Then write the prompt from [`custom-loop.md`](custom-loop.md): the rules every custom loop keeps, the prompt skeleton for both modes, and the decision-log page for human in the loop. Read `/write-skill` first and hold it to that bar, including its rules on exact property ids and call content.

## Step 4: Get the page ready

The page is infrastructure: it exists, with its sections, before the evaluator.

- **Self-updating**: the page carries the sections the evaluator edits by id (for discovery: Playbook (locked), What's working W1…, Changelog, Emerging E1…, Open questions Q1…) and a goal line at the top.
- **Human in the loop**: the target page stays as it is; create the **decision log** page from `custom-loop.md`, workspace-shared, filed next to the page, owned by the loop's owner. Seed items the team already raised as OPEN entries.

Create pages short (headings and a first section), then append each further section with `update_page` `insertContentHtml`: inline HTML over about 8,000 characters is cut off over the MCP. Share it deliberately (a workspace-shared folder, or `publishedForUserAt`).

## Step 5: Preview, approve, deploy

Show the operator, in one preview: the mode and why; the page and its owner; the full evaluator config (name, slash command, trigger, timezone, slot math on the owner's agent, attachments with their instructions, connectors, notification channel and who gets tagged); the bounds and evidence rule as they appear in the prompt; the full prompt; and what the owner must do in Day AI (Private Data Access off, connectors connected, Slack app in the channel). Get one yes.

On approval: create the page or decision log (Step 4), then `manage_skills → create` on the owner's agent (`targetAssistantId`) with the config and attachments, then fill any placeholders that needed ids (page ids, the SlackChannel UUID, mention emails) with a targeted `promptEdits` update. Larger change sets go through `/implement`. Snapshot the skill's `get` output to `rollouts/<YYYY-MM-DD>-loop-<slug>/`.

## Step 6: Close the loop

Attach the page to every skill that should act on it, with an instruction that says how ("Read before prepping a first call: ask the questions under What's working; avoid what's under Not working"):

- the reps' meeting prep, deal coaching and follow-up drafting skills (`manage_skills → update` with `attachmentChanges`, per agent; a Managed library skill is attached once, at its source);
- if those skills reach the reps as **team skills** in the Admin console, attach the page at the Managed skill's source as above, and check the team's coverage (`read_workspace_teams` → `get_team`, when it's in the tool list) so every rep on the team actually has the skill; giving it to the ones missing it is the operator's step in the console ([`docs/playbooks/set-up-teams-in-the-admin-console.md`](../../../docs/playbooks/set-up-teams-in-the-admin-console.md));
- if a rep's skill already has 10 attachments, attach the page's folder instead of the page;
- optionally, one routing line in the workspace instruction for chat ("For discovery prep, follow the Discovery Playbook page") merged into the live text (`manage_workspace_instructions`, `list_configuration` first).

A human-in-the-loop decision log is attached only to its evaluator; consumers read the target page.

List what now reads the page. If nothing does, the loop isn't closed: say so and don't call it done.

## Step 7: Test before trusting it

1. **A run over a past window.** Ask the owner to run it in chat with an explicit range (`/{slash} for calls from Nov 2 to Nov 13`), or run it yourself when the operator owns the agent: `activate_skill` loads the skill's prompt, attached pages and data scope into this session, and you follow it with the same tools. Compare what it found with what the team knows happened on those calls. Wrong calls picked, invented quotes, an edit outside the bounds or a page rewrite are stop-and-fix findings.
2. **A second run over the next window**: it starts where the first ended, no call id appears in both change-log lines, a one-call finding moved from Watching only when a second call backed it, and anything rejected on the decision log stays gone.
3. **The first scheduled run.** After it should have fired, `manage_skills → get_history` on the skill: it fired; the output is substantive (or the one-line quiet note); writes landed only on the allowed page id; the change log has a line with `Calls checked`; no evidence was removed; no tool errors (an unknown property, a `search_page` with no query, an `update_page` anchor error); and `notification.delivered` is true. Don't call the loop live because a schedule exists.

Fill in `loops/<slug>.md` (ids, test results, consumers, goal and baseline) and link it from the initiative it serves. `/brain-health` checks every loop from there.

---

## Review: the deeper pass from Claude Code

`/build-loop review <loop>` reads more than one evaluator run can: a first baseline, a monthly check, or before a structural change (a new section, a variant by segment, a framework change). It writes nothing to Day AI without the usual preview.

1. **Gather.** Read `loops/<slug>.md`, the live page (`read_page` until `hasMore` is false) and its change log, and the evaluator's last 20 runs (`manage_skills → get_history`, `limit: 20`). Pull the window's on-topic calls (default 30 days) with `search_objects`, then `get_meeting_recording_context` per call; tie each call to its opportunity and that opportunity's outcome (`read_crm_schema` for the real stage names; never guess one). For many calls, hand batches to subagents and collect structured notes.
2. **Compare cohorts, not calls against the page.** Calls on deals that advanced vs. deals that stalled, or by segment. What does the better-outcome group do that the page doesn't ask for? What does the page ask for that nobody does, without penalty? Name small cohorts and confounders; correlation is not proof.
3. **Check the loop itself.** Did it fire every scheduled day? Are its edits inside the bounds? Did any call get counted twice? Were OPEN items decided, or are they piling up? Is anything reading the page (`get_history` on the consumers)?
4. **Report** to `rollouts/<YYYY-MM-DD>-loop-<slug>-review/REPORT.md`: coverage (calls, reps, deals read; what couldn't be measured), up to five proposed page edits (section, before → after, the calls behind each), loop health, and any change to the loop (bounds, mode, cadence). Rep names and cohort membership stay in this private report, never on the shared page: the page never ranks the team.
5. **Apply** accepted page edits as targeted `update_page` calls with a dated Changelog line saying they came from a review, and changes to the evaluator through Step 5's preview.

---

## Notes

- **One owner per loop.** Check before adding; two copies double-count.
- **Attach the page first.** It's what makes a library Loop adopt the team's page.
- **The page is the product.** Skills reference the page, never paste it, so every improvement reaches every rep's next prep without a redeploy.
- **Day AI is the master for a loop's page.** `/sync-pages pull brain` copies it into `brain/`; a hand edit goes back through `/sync-pages push brain` as targeted edits that leave evidence, item ids, statuses and the change log alone, and add one dated line saying a person made the change.
- **A recovery for every `update_page` refusal** is in CLAUDE.md ("Editing pages safely"). Write the relevant lines into the evaluator's prompt: most loop failures in production were anchor errors.
