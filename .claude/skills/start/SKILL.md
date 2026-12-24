---
name: start
description: >-
  The entrypoint for GTM Brain. Detects the operator's state (connected
  Owner/Admin, connected Member, or a prospect with no Day AI workspace yet),
  takes stock of every initiative in initiatives/, reports progress against
  each one's verifiable success criteria, and kicks off the agents and skills
  the active initiatives need. With no workspace connected it drives the
  map-your-gtm discovery initiative; on a fresh connected clone it runs the
  bootstrap initiative. Run this whenever you sit down to work. Usage: /start
  [an initiative slug or focus]
metadata:
  internal: true
---

# /start

The front door — every time, not just the first time. `/start` reads your initiatives, tells you where each one stands against its own definition of success, and kicks off whatever the active ones need next. It works in two modes:

- **Connected** (the Day AI MCP is authorized): the classic GTM Brain loop. On a fresh connected clone, the lead initiative is `bootstrap-day-ai`, so `/start` behaves like first-run setup: connect, learn who's in the workspace, scaffold the plan.
- **Pre-signup** (no Day AI workspace yet): the harness is still fully useful. `/start` drives `map-your-gtm`: guided discovery that maps your tech stack, strategy, people, privacy posture, and agent fleet, and builds the preconfiguration payload that makes signup day an apply step, not a project.

$ARGUMENTS

If arguments name an initiative (a slug) or a focus, scope the run to that. Otherwise take stock of everything.

By the end of a `/start` run the operator should have: a confirmed connection and role, a clear **status board** of every initiative, an honest read of progress against each one's `success_criteria` (verified from the workspace, not assumed), and a kicked-off or clearly-recommended next move for each active initiative.

---

## Step 1 — Detect the operator's state

Do it first, every run. There are three states, and none of them stops the run.

Call `manage_workspace_members` with `action: "list_configuration"`.

- **If it succeeds**, read `currentUser.roleName` and report it plainly:
  - **Owner or Admin** → "You're an {Owner/Admin}. You can do everything in this harness: read and edit any teammate's agent, create skills for them, and manage members." Proceed.
  - **Member** → "You're a Member. You can build the planning layer, drive initiatives, and configure *your own* agent, but inviting people, editing teammates' agents, and creating skills for others require Admin or Owner — those steps will be blocked." Proceed with expectations set.

  Report the basics: workspace name, member count by role, claimed domains.

- **If the call fails** (no MCP configured, or not authorized): you are in **pre-signup mode**. Say so plainly: "No Day AI workspace is connected. That's fine: this harness works before you sign up. We'll map your GTM now so that when you do connect, setup is an apply step, not a project." Then:
  1. If the failure looks like a half-finished authorization for someone who *does* have a workspace (they say they have Day AI), point them at the README's "Connect the Day AI MCP server" section instead of proceeding in pre-signup mode.
  2. Otherwise, make sure `initiatives/map-your-gtm.md` exists. If it doesn't, create it from `initiatives/TEMPLATE.md` and the spec in `initiatives/README.md`. It becomes the lead initiative; `bootstrap-day-ai` stays parked until a workspace connects.
  3. Every skill that needs the workspace degrades the same way in this mode: it says plainly what is unavailable and why, and does the repo-side work it can. Nothing pretends a write happened.

**In every state, identify the operator — and confirm it with them.** Git identity is a hint, never the record. Read `git config user.name` and `git config user.email` as separate single-purpose commands (never chained with `;` or `&&` — compound probes get denied wholesale in restricted permission modes), and `gh auth status` only if `gh` is available. Then confirm before writing anything: "I'll record you as the operator — {name}, {email} — is that right?" If the reads fail, come back empty, or the operator corrects you, simply ask who they are: a machine set up by IT, a colleague, or a family member routinely carries someone else's git identity, and a wrong name here silently becomes the name on decision records and initiative logs. Record the *confirmed* identity in `workspace/PEOPLE.md` as the operator, with a note on what they can do: in connected mode, their workspace role; in pre-signup mode, a plain trust note ("operator of this repo; no workspace role yet"). Never write an identity the operator hasn't confirmed. The harness acts with this person's hands, and the brain should know whose.

---

## Step 1b: Refresh what Day AI says today

Connected only; skip it pre-signup. Before planning, make sure the harness reads the team's current pages, not last week's copy. Run `/sync-pages pull` in its quick form:

- **Knowledge pages** (`brain/`, if folders are set up in `planning/.pages-sync.json`): list the folders and read only pages that are new or changed since the last pull. Report one line: "Refreshed {n} knowledge pages: {k} changed ({page}: {what changed, from its Changelog})". If no folders are set up and the workspace has shared knowledge folders, offer to set them up once; don't block on it.
- **The plan**, when `planMaster` is `day-ai` (no shared repo): pull the plan and initiative pages that changed, showing diffs before overwriting anything local.

This only writes local files and never overwrites a local edit without showing it. If the pull fails or Page tools aren't available, say so in one line and carry on. With many changed pages, it follows `/sync-pages`'s cost rule (subagents, index first).

---

## Step 2 — Take stock of the initiatives

Read every `initiatives/*.md` (skip `README.md` and `TEMPLATE.md`). Parse the frontmatter of each.

**If `initiatives/` has no initiative files** (someone deleted the defaults), recreate them from `initiatives/TEMPLATE.md` + the spec in `initiatives/README.md`: `map-your-gtm.md` always, plus `bootstrap-day-ai.md` when a workspace is connected. Then continue. There is always at least one initiative.

For each initiative, **verify progress against its `success_criteria` from the workspace, not from the file's status field** — this is the core principle (confirm states from outcomes, not config). In pre-signup mode the same principle applies with the pre-signup criterion vocabulary: a criterion is met when the doc is complete, the owner is named, the decision is signed off, or the asset is produced, verified by reading the repo itself. Confirm from decisions and sign-offs, not from a doc merely existing: a `workspace/PRIVACY.md` with unanswered tiers is not a met criterion. Pull what each criterion needs:

- agent-coverage criteria → `assistant_settings → mode: "list"`, mapped to members
- "skill firing / delivering" criteria → `manage_skills → list` then `manage_skills → get_history` (read the run's `notification.delivered` boolean for delivery — `null` means no send was attempted; never infer from a schedule existing)
- people/roster criteria → `list_configuration` + `list_suggested_invites`
- plan/Pages criteria → the files in `planning/` and the Pages tools
- pipeline/forecast criteria → `search_objects`
- shared-repo criteria → check `git remote -v` (origin points at the team's own repo, **not** `day-ai/gtm-brain` the template) and that it's a private repo with the operators as collaborators (`gh repo view --json visibility,name` and `gh api repos/{owner}/{repo}/collaborators` if `gh` is available; otherwise ask the operator). A still-on-the-template remote means criterion 1 isn't met — point them at the README's "Your team's GTM Brain repo."

Spawn the **`data-analyst`** as a grounding subagent when a set of criteria needs real evaluation (agent coverage, skill delivery) — ask for the factual snapshot, not the full opinionated report. Keep it to what the criteria require.

Present the **status board**:

```markdown
## Initiative board — {date}

| Initiative | Status | DRI | Target | Progress (criteria met) | Next move |
|------------|--------|-----|--------|-------------------------|-----------|
| Get Day AI set up and delivering value | IN_PROGRESS | — (no DRI) | 2026-07-21 (42d) | 3/6 — coverage + delivery open | /agent-audit, then /design-agent |
| {…} | NEW | jordan@… | 2026-08-01 | 0/4 — not started | kick off |
```

**Loops.** If `loops/` holds any loop files (skip `README.md` and `TEMPLATE.md`), add one line per loop under the board: the page, the mode, the owner, and whether its evaluator fired on its last scheduled day with `notification.delivered` true (`manage_skills → get_history`, `limit: 5`). For a human-in-the-loop loop, add how many decision-log entries are OPEN. A loop that stopped firing, or OPEN items older than two weeks, is a stalled loop: say so and point at `/build-loop review`.

Call out, briefly: any initiative with **no DRI**, any **past its target** still open, anything **PAUSED** with a stale log, and any criterion you **couldn't verify** (permission-gated, or needs a signal the MCP doesn't expose — name it).

The shipped initiatives arrive with `creator` and `target` blank. When one enters scope for the first time, write the confirmed operator into `creator`, and set `target` with the operator when the initiative actually kicks off — don't flag the blanks as problems on a fresh clone.

---

## Step 3 — Kick off what the active initiatives need

For each `NEW` or `IN_PROGRESS` initiative in scope, read its **Plan of attack** and drive the next unmet step. Don't redo what's already done — act on the gap between its `success_criteria` and reality.

- **`NEW`** → confirm with the operator, then start it. Propose advancing status to `IN_PROGRESS` (don't change it silently).
- **`IN_PROGRESS`** → run or recommend the next step from its plan. Most steps hand off to another skill — name it and, where it's a read-only/grounding step, run it inline:
  - needs the GTM mapped pre-signup (tech stack, strategy, people, privacy, fleet) → `/discover` (the map-your-gtm initiative's engine; works with no workspace)
  - needs people identified or the plan scaffolded → spawn `gtm-strategist` (as the bootstrap initiative's plan describes)
  - needs the agent-value gap and a costed path → `/agent-audit`
  - needs an agent designed → `/design-agent {person} {archetype}`
  - needs the plan vs. workspace gap → `/audit`
  - needs changes deployed (invites, identities, skills) → `/implement` *(previews first; Owner/Admin)*
  - needs the plan published → `/sync-pages`
  - needs a playbook kept current from calls (a loop) → `/build-loop`
- **`PAUSED` / `CANCELLED` / `SUCCEEDED`** → don't act. For `SUCCEEDED`, if your Step-2 verification shows a criterion is no longer true, flag the regression.

**`/start` doesn't write to the workspace on its own, with one exception: the first win (Step 3b).** Otherwise it orchestrates and reads; the skills it hands off to (`/implement` especially) own their own preview-then-approve gate.

**Status changes are proposed, not silent.** When an initiative's criteria all verify true, tell the operator it's ready to mark `SUCCEEDED` and let them confirm. When work begins, propose `NEW → IN_PROGRESS`. Update the frontmatter and append a dated line to the initiative's **Log** only on the operator's go-ahead.

---

## Step 3b — The first win: ship one thing in session one

Connected only. A new operator should leave their first session with something real in Day AI, not just a report. Offer this when the operator has never shipped a change through the harness (no `rollouts/*/` folder records a deployed change, and `loops/` holds no deployed loop), or whenever they ask for something small. It does **not** wait for `/audit` or `/agent-audit`: a single, previewed, reversible write needs only the checks listed here.

1. **Propose one thing, grounded in what you already read.** Pick from what Steps 1 to 3 surfaced and offer two or three options in a line each, then recommend one:
   - **One page**: publish a planning doc or initiative (`/sync-pages push plan` for one file), or turn a doc the operator names into a workspace-shared knowledge page.
   - **One skill change**: attach an existing playbook page to a seller's meeting-prep skill, fix a skill whose `get_history` shows it failing or delivering nowhere, or tune one weak prompt with targeted `promptEdits`.
   - **A first loop**: `/build-loop` on the one page the team most wants to stay current. It runs its own checks and preview, and counts as the first win.
2. **Check just what this write needs**: the operator's role allows it (Step 1), the target exists (`read_page`, `manage_skills → get`), nothing already does it (search for an existing page by exact title; read the skill's current attachments), and, for a new automated skill, a free slot on the target agent (`assistant_settings → list`).
3. **Preview it inline.** Exactly what will change, where, and who will see it: the page title, folder and sharing, with its first section; or the skill's before → after (the prompt edit, or the attachment with its instruction); and how to undo it (`manage_skills → list_versions` restores a prompt; a page can be unshared or unfiled). Ask for a yes.
4. **On yes, make the one write**, following the tool rules in CLAUDE.md (create a page short and append; targeted edits only). Re-read it to confirm it landed, give the operator the link, snapshot the before and after to `rollouts/<YYYY-MM-DD>-first-win/`, and append a line to the initiative it serves.
5. **Then stop and orient** (Step 4). One write, not a batch: anything bigger goes through `/implement`.

If the operator declines, carry on; never press.

---

## Step 4 — Orient

Close with where things stand and the single best next move:

```markdown
## Where you are

**Workspace:** {name}  ·  **You:** {role} ({what that allows})
**Initiatives:** {N} active · {N} new · {N} paused · {N} done
**Most pressing:** {one line — the initiative nearest its target with the most open criteria, or the highest-leverage next step}

### Do next
- {the single recommended command, e.g. `/agent-audit` to close the coverage + delivery criteria on bootstrap-day-ai}
- Start a new initiative anytime: copy `initiatives/TEMPLATE.md` to `initiatives/<slug>.md`

Your initiatives in `initiatives/` and the plan in `planning/` are yours to edit directly — the agents read them as the source of truth.
```

---

## Notes

- **`/start` reads and orchestrates; it doesn't deploy in bulk.** No invites and no agent identity edits happen here, and Step 1b only refreshes local copies. The one write `/start` makes is the first win (Step 3b): a single page or skill change, previewed inline and approved. Everything else goes through `/implement`, which previews first. `/start` is safe to run anytime.
- **Verify, don't assume.** An initiative's `status` field is the operator's claim; the `success_criteria` checked against the workspace are the truth. When they disagree, surface it.
- **Respect the cost principle.** When an initiative's plan implies adding agents, carry its value-vs-cost case through — `/agent-audit` and `/implement` total the agent/tier bill before anything deploys.
- **First run, connected = the bootstrap initiative.** On a fresh connected clone `/start` walks bootstrap's plan: connect → identify people → scaffold the plan, then point at `/agent-audit` and beyond. It should feel like a ~10-minute orientation that ends with one thing shipped (Step 3b), not an exhaustive planning session — depth comes later via `/plan`.
- **First run, pre-signup = map-your-gtm.** With no workspace, `/start` drives discovery instead. The first session should reach the outcome interview and surface first-win candidates (see `initiatives/map-your-gtm.md`); the deeper gates land over later sessions. Same 10-minute-orientation feel for session one.
- **When a workspace connects mid-initiative**, rerun `/start`. It detects the state change, reconciles what discovery mapped against the live workspace (roster vs `workspace/PEOPLE.md`, schema vs the drafted properties), reports the diffs, and points at `/implement` preflight mode to apply the payload. map-your-gtm's remaining criteria then verify against the workspace like any other initiative.
- If the operator is a Member, still take stock and report; just be honest that the `/implement` steps in any initiative's plan will be blocked until an Owner promotes them.
