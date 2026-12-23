---
name: build-loop
description: >-
  Build a loop: make a team playbook page improve itself from real calls, and
  make the team's agents read it. Use when someone says "build a loop", "set
  up a Loop", "make our discovery playbook (objection handling, messaging,
  competitive) improve itself", or "keep this page current from our calls".
  Checks what's already there (the page, a loop someone already runs, shared
  recordings, a free slot), prefers the Day AI Skill Library's Loops, builds a
  custom loop from a proven template only when none fits, attaches the page
  to the skills that should use it, names the human's part, and tests before
  trusting it. Not Claude Code's /loop (which repeats a prompt on an
  interval). Usage: /build-loop [topic or page]
metadata:
  internal: true
---

# /build-loop

A **loop** is an agent that improves the team's work from its own outcomes. It has three parts, and it isn't a loop without all three:

1. **Outcome.** Something the team's work produces that can be judged: a call where a question opened the buyer up or fell flat, an objection answered or not, a deal that moved.
2. **Living page.** A workspace-shared Day AI page that records what those outcomes taught, kept current by a skill that reads new calls and updates it (or proposes updates).
3. **Steering.** The page is **attached** to the skills that produce the next outcomes (meeting prep, deal coaching, follow-up drafting), so every run reads the current version.

A scheduled report is not a loop: findings that stop in someone's inbox change nothing. A page no skill reads is not a loop either: it's a playbook going stale. If you can't trace a full circle (calls → page updated → skills read it → next calls), it isn't one; say so.

$ARGUMENTS

Name the topic (discovery, objections, messaging, competitive, or something else) or the page. If neither is given, ask which playbook the team most wants to stay current, and suggest discovery: every seller runs it, the calls are recorded, and what happens next is visible.

**Operator state.** Connected Owner/Admin: the whole flow. Connected Member: you can add a Loop to an agent you own and attach pages to your own skills; adding to a teammate's agent, or reading their skills, needs Admin or Owner, so say what's blocked. Pre-signup: design the loop into `rollouts/preflight/` (the page into `PAGES/`, the skill choice into `SKILLS/` with `GROUND-AFTER-CONNECT` for page ids and the owner's agent) and stop; nothing is checked live.

---

## Step 1: Check what's there

Do all of this before recommending anything. Each check has a wrong answer that breaks the loop later.

1. **The page.** Read `brain/INDEX.md` if it exists (`/sync-pages pull brain` keeps it current), then `search_objects` on `native_page` for the topic and `read_page` the candidates. A team that already has a "First Call Guide" should keep it: the loop adopts that page, it doesn't start a second one. Note the page's owner and whether it's shared with the workspace (`get_share_url`).
2. **A loop already running.** List skills across the workspace (`assistant_settings → list`, then `manage_skills → list` per agent; Admin/Owner sees every agent). Look for a library Loop on the same topic (its slash command, e.g. `loop-discovery`) and for any skill that attaches the page and edits it. **If someone already runs this loop, don't add a second one**: two owners running the same Loop read the same calls and count them twice. Offer to attach the page to more skills instead, or to move the loop to the right owner.
3. **Calls it can see.** Loops that write a shared page read only **recordings shared with the workspace**, so nothing private ends up on the page. `search_objects` on `native_meetingrecording` for the last 30 days and estimate how many on-topic calls are shared. Under about 5 a week, say the loop will be quiet most weeks, and point to the fix (recording and sharing settings: `workspace/TECH_STACK.md`, `workspace/PRIVACY.md`) before building it.
4. **A free slot.** The loop runs on the page owner's agent and takes one automated slot on it (`assistant_settings → list` returns each agent's tier and `automatedSkillSlots` with `max`, `used` and `free`). A Professional agent has five: the four library Loops plus a daily briefing fill it. If the owner's agent is full, say which skill would have to give way, or recommend a different host, with the cost (`docs/playbooks/choose-a-tier.md`). Loops need Professional or higher.

Report the four findings in four lines before going on.

## Step 2: Prefer the Skill Library's Loops

Read the **Loops** section of [`docs/SKILL_LIBRARY.md`](../../../docs/SKILL_LIBRARY.md) for what's available today, and confirm it with `manage_skills → list_catalog` on the owner's agent (the live catalog wins if they disagree).

A library Loop **fits** when the topic is one it covers and its rules suit the page: it edits the page itself within fixed limits (an item is promoted only with evidence from 3 or more calls at 3 or more accounts; a core change needs outcome evidence; contradictions are flagged with both quotes, never edited over; owner-only sections are never edited), runs weekly, and notifies its owner. It's maintained by Day AI, ships with Private Data Access off, and needs nothing else.

Build a **custom** loop (Step 3b) only when none fits:
- a topic the library doesn't cover (an FAQ, implementation questions, a pricing page, a product-status page);
- the page needs a person to approve every change (below);
- it needs a lookup the library can't do (a CRM connector for segment or persona);
- it needs a different cadence (weekday mornings rather than weekly) or a different channel (a team Slack channel with the owners tagged).

**Which mode.** Every custom loop either **edits the page itself, within limits**, or **proposes, and a person decides**:

| Page | Mode | Why |
|---|---|---|
| Discovery questions, objection handling, talk tracks, messaging that worked | Edits within limits | Changes are additive and evidence-backed; a wrong line is cheap to undo and the changelog shows it |
| Pricing, packaging, terms, positioning claims, legal or security answers, what's live vs. in beta | **Proposes** | A call can't settle these. One rep's wrong answer must never become the page's answer |

When unsure, start with proposes; move to edits once the owner trusts the proposals.

## Step 3a: Add the library Loop

This is the existing path in [`docs/playbooks/deploy-library-skills.md`](../../../docs/playbooks/deploy-library-skills.md). Preview, then on approval:

1. **Add it to the page owner's agent**: `manage_skills → list_catalog` with `targetAssistantId`, then `add_from_catalog` with `skillId` set to the Loop's catalog `id` (e.g. `day-library-template-loop-discovery`). One owner per loop.
2. **Attach the team's page before the first run.** `manage_skills → get` the new skill, then `update` with `attachmentChanges` upsert of the page id and the instruction `Enablement Loop page: the page this loop maintains.` An attached page is the first place a Loop looks, so it adopts that page, adds only the sections its template lacks, and never creates a second one. Without it, the Loop makes its own page in the folder its settings name, and the team ends up with two playbooks.
3. **Read its settings** (`manage_skills → get`): the folder, schedule and channel it names. Don't assume them; they change between versions. Point the channel where the owner will see it.
4. If there's no page yet, let the Loop create one on its first run (it backfills 30 days), and attach it to the consumers afterwards (Step 4).

## Step 3b: Build a custom loop

Use the template in [`custom-loop.md`](custom-loop.md): the prompt skeleton, the decision-log page for proposes mode, and the rules every custom loop keeps. Write it to the `/write-skill` bar, grounded in the team's real page, sections, stages and terms, and preview it through `/implement` like any skill. Two things only the owner can do, in Day AI:

- **Turn Private Data Access off** on the new skill. A skill created over the MCP starts with it on, and the MCP can't change it. With it on, the loop can read private recordings and quote them on a shared page. The template's first step refuses to edit until it's off.
- **Connect any connector** the skill names (a CRM): a scheduled run can't ask for sign-in.

Schedules use 15-minute steps (e.g. `15 7 * * 1-5` for weekday mornings). Stagger it from other skills on the same agent.

## Step 4: Close the loop

Attach the page to every skill that should act on it, with an instruction that says how ("Read before prepping a first call: ask the Recommended questions; avoid what's under Not working"):

- the reps' meeting prep, deal coaching and follow-up drafting skills (`manage_skills → update` with `attachmentChanges`, per agent; a Managed library skill is attached once, at its source);
- if a rep's skill already has 10 attachments, attach the page's folder instead of the page.

List what now reads the page. If nothing does, the loop isn't closed: say so and don't call it done.

## Step 5: Name the human's part

A loop needs a person, and the setup names them:

- **The page owner**: reads the first two changelog entries (or proposals) before reps are pointed at the page, and decides what's core.
- **The goal and baseline**: what "better" means for this page, and where it stands today ("first calls that end with a dated next step: 9 of 20 last month"). Put it at the top of the page and, if the loop serves an initiative, in its success criteria.
- **Approvals**: for proposes mode, who changes statuses on the decision log and how often (weekly at least, or open items pile up). For edits mode, who reviews the weekly note and undoes a wrong change.

## Step 6: Test before trusting it

1. **A run over a past window.** Ask the owner to run it in chat with an explicit range ("`/loop-discovery` for calls from Nov 2 to Nov 13"), or run it yourself when the operator owns the agent: `activate_skill` loads the skill's prompt, its attached pages and its data scope into this session, and you follow it with the same tools. Compare what it found with what the team knows happened on those calls. Wrong calls picked, invented quotes or a page rewrite are stop-and-fix findings.
2. **A second run over the next window** for a custom loop: no call counted twice, and anything rejected on the decision log stays gone.
3. **The first scheduled run.** After it should have fired, `manage_skills → get_history` on the skill: it fired, the output is substantive (or the one-line quiet note), the page changed only as its rules allow, and `notification.delivered` is true. Don't call the loop live from the schedule existing.

Record the loop (page, owner, skill and agent, mode, goal and baseline, consumers, test results) in `rollouts/<YYYY-MM-DD>-loop-<topic>/LOOP.md`, and in the initiative it serves. `/brain-health` checks it from there.

---

## Notes

- **One owner per loop.** Check before adding; two copies double-count.
- **Attach the page first.** It's what makes a library Loop adopt the team's page in every version.
- **The page is the product.** Skills reference the page, never paste it, so every improvement reaches every rep's next prep without a redeploy.
- **Editing a loop's page by hand** goes through `/sync-pages push brain`, which leaves the evidence, item ids and changelog alone.
