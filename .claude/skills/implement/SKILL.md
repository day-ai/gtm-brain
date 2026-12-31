---
name: implement
description: >-
  Turn the plan and audit into real configuration in Day AI — invite the right
  people at the right roles, tune each teammate's agent identity, and deploy
  role-specific skills. Always previews before it writes. Requires Owner/Admin.
  In preflight mode it applies the rollouts/preflight/ payload built during
  map-your-gtm, in dependency order, first-win slice first. Usage: /implement
  [scope: a person, team, outcome, "preflight", or "the high-priority audit
  items"]
metadata:
  internal: true
---

# /implement

Make the workspace reflect the plan. This is the only skill that writes to your live Day AI workspace — it invites real people, edits teammates' agents, and deploys skills that will email and Slack them. It **always previews the full change set and waits for your approval** before writing.

$ARGUMENTS

Scope the run to what the argument names (a person, a team, an outcome, or "the high-priority items from the last audit"). If no scope is given, propose one from the latest audit and confirm it before proceeding.

**Preflight routing.** If the argument is `preflight`, run Preflight mode (below). Otherwise, auto-enter Preflight mode only when all three are true: `rollouts/preflight/` contains payload files beyond its own README.md, no applied record exists (no `rollouts/<date>-preflight/` folder), and the operator didn't name a scope of their own. An explicit non-preflight scope always gets the standard flow; mention the pending preflight payload in the preview instead of overriding what was asked. On a fresh clone, `rollouts/preflight/` holds only its README.md and there is nothing to apply: never enter Preflight mode from that state. If there's also no plan or audit to implement from, don't push ahead blind; stop and send the operator to `/start`, which detects their state and kicks off what actually comes next.

---

## Step 1 — Confirm role and read the inputs

1. Call `manage_workspace_members` → `list_configuration` and check `currentUser.roleName`.
   - **Not Owner/Admin** → stop for anything cross-agent or member-related. Tell the operator what a Member can still do (CLAUDE.md, "Connected Member"): invite other Members, edit the identity of the agent they're connected as, manage skills on agents they own, and (as a paid user) create Template library skills. Everything else needs Admin/Owner. Offer to proceed with just that, or to stop.
2. Read the plan (`planning/*.md`, `workspace/PEOPLE.md`), any **initiative(s)** the scope serves (`initiatives/*.md` — most changes advance the success criteria of one), and the relevant recommendations in `rollouts/`:
   - `<date>-agent-audit/REPORT.md` — recommended invites (and the draft nudge emails), missing agents, and weak skills/identities from `/agent-audit`.
   - `<date>-audit/REPORT.md` — plan-vs-workspace gaps from `/audit`.
   - `<date>-<person>-<archetype>/AGENT.md` — deployment-ready agent specs from `/design-agent`.

   If there's no recent audit or spec for the scope, run `/agent-audit` or `/audit` first (or spawn one inline) — don't implement blind. **Exception: a single small change** (one page, one skill edit or attachment, one loop) needs no prior audit: check just what that write needs (the target exists, nothing already does it, a free slot if it's automated), preview it, and go. That's how `/start`'s first win and `/build-loop` ship in session one. Note which initiative's criteria this change set moves; you'll report progress against it at the end.

---

## Step 2 — Draft the full change set

Spawn the **`agent-implementor`** subagent in implement-mode-draft (no writes yet):

```
Implement task — DRAFT ONLY, do not deploy. Scope: {scope}.

Here is the plan (planning/*.md, workspace/PEOPLE.md) and the latest audit:

{paste audit REPORT.md or the relevant gaps}

Draft the complete change set for this scope: the invite list (who, role, why), agent identity edits
(from → to), and full skill prompts written to write-skill quality (read .claude/skills/write-skill/SKILL.md
first). Ground every skill in the teammate's real role and the workspace's actual data. Respect each
target agent's tier budget for automated skills. Return the full proposed change set in your report
format. Make NO calls that write — propose only.
```

---

## Step 3 — Preview and approve

Present the full change set to the operator, organized as:

- **Invites** — table of email, role, and the plan reference justifying each.
- **Agent identity edits** — per person, the from → to for each field.
- **Skills** — for each: target agent, scope (agent vs. workspace_library), trigger, channel, attachments (every page or folder the prompt reads, with its sharing), the plan outcome it serves, and the **full prompt text**. Show enough that the operator can read what their teammate will actually receive.
- **Pages, dashboards & folders** — any guide pages, live dashboard pages, or shared folders the set creates or edits: title, folder + sharing (pages are private unless shared), and for updates the targeted before → after. For dashboards, each widget's question, source/measure/grouping, and the field ids it uses (`docs/playbooks/build-a-dashboard.md`). Flywheel deploys create the folder and guide page before the skills that attach them.
- **Library skills** (`docs/SKILL_LIBRARY.md`): any Day AI library skills the set relies on, Loops included, as a list of which template goes on which agent, with its schedule and channel; on approval each is added with `manage_skills → add_from_catalog` (`docs/playbooks/deploy-library-skills.md`).
- **Teams** (only in a workspace with the Admin console): when a skill or an agent setup should follow a group of people rather than a fixed list of agents, the team as it should be (name, people, team skills, Agent Templates) and the agents its **Deploy** would create, with their cost. The MCP can't create or change teams or press Deploy, so this item is **operator steps in the console**, not tool calls: list them from `docs/playbooks/set-up-teams-in-the-admin-console.md`, and don't also `manage_skills → deploy` the same skill to the same people.
- **Workspace instructions** — the full **current text → proposed text**. It's one shared record (7500-char platform cap; keep it near ~3000) and `update` replaces the whole thing, so the operator must see exactly what survives.
- **Cost** — what this change set costs: new agents and their tiers, any tier change required to fit the automated skills (slots per agent before → after) or a tool the work needs, and which items are free (invites, re-engages, identity rewrites, skills within an existing agent's slots). Surface `navigate_to_billing` if a new agent or tier change is needed. Price per CLAUDE.md's pricing rules: tier and slot reads from the workspace when connected (no MCP tool returns prices; `navigate_to_billing` only names the billing page), https://day.ai/pricing for figures, and the full agents × tier total is shown, never a unit price. The operator should see the bill before approving, not discover it at deploy time.

Then stop and ask for approval. Make the stakes explicit: invites send email to real people; skills will deliver to teammates on a schedule; new agents and tier changes are billed, and automated skills consume tier slots. Let the operator approve all, approve a subset, or send back edits. **Do not write anything until they approve.**

---

## Step 4 — Deploy

On approval, spawn the **`agent-implementor`** to execute the approved set:

```
Deploy the approved change set below. Use invite_member for invites, assistant_settings update for
identity, manage_skills create/update for skills (with targetAssistantId for teammates' agents),
create_or_update_folder / create_page / update_page for shared guides (folders and pages before the
skills that reference them), and manage_workspace_instructions update for workspace-wide rules
(list_configuration first, merge into the existing text, write back the complete record).
Confirm each call succeeded, and that every page or folder a skill's prompt tells it to read is attached
(manage_skills get) and, for a library skill, shared with the workspace. After deploying, capture the resulting assistant_settings read and
manage_skills list snapshots to rollouts/{date}-{slug}/ so the change is diffable and restorable.
Return the deployed table with results and snapshot paths.

Approved change set:
{the approved subset}
```

Deploy invites and agent/skill changes. Confirm each result; if any call fails (permission, tier budget, validation), report it and continue with the rest rather than aborting the whole run.

---

## Step 5 — Confirm and record

Save the rollout record to `rollouts/<YYYY-MM-DD>-<slug>/` (proposed set, approved set, deployed results, and the post-deploy snapshots). Then summarize:

```markdown
## Rollout complete — {date}

### Deployed
| Change | Target | Result |
|--------|--------|--------|
| invite | grace@acme.com (Member) | sent |
| skill: daily follow-up | Pici's agent | created — first fires Mon 8am ET |

### When skills first fire
{For each scheduled skill: the next fire time.}

### Not deployed
| Item | Reason |
|------|--------|
| ... | over tier budget / permission / sent back for edits |

### Gaps skills can't solve
- {missing integrations, new agents or tier changes needed (navigate_to_billing), onboarding for new invitees}

### Initiative progress
- {Which initiative(s) this advanced, and how its success criteria stand now — e.g. "bootstrap-day-ai: criterion 4 (agent coverage) now met for 5/6 sellers." Don't mark an initiative SUCCEEDED here — that's verified in `/start`, where criteria are checked against the workspace, not assumed from a deploy.}

Snapshots saved to rollouts/{date}-{slug}/. Re-run `/start` to re-take-stock and update initiative status, or `/audit` to re-check plan ↔ workspace alignment.
```

---

## Preflight mode — applying the map-your-gtm payload

The connect-day flow: everything discovery authored in `rollouts/preflight/` gets applied to the newly connected workspace, in dependency order, with the same preview-then-approve gate at every step. This is the change-management moment; walk it deliberately. The payload formats and full apply order live in `rollouts/preflight/README.md`.

1. **Verify role.** `list_configuration` → `currentUser.roleName` must be Owner or Admin; the payload touches everything. Stop otherwise.
2. **Review the privacy guidance.** Open `workspace/PRIVACY.md` with the operator: confirm the recommended per-persona setup still matches the roster about to be invited, resolve what's resolvable (point them at https://day.ai/trust for Day AI-posture questions), and check each invitee's `ENABLEMENT/privacy-setup-*.md` instructions match the guidance. There is no signature to collect — every user applies their own settings at activation. This step exists so invitees arrive to clear guidance, not a shrug.
3. **Reconcile the map against reality.** The workspace may not be empty (trial data, auto-joined teammates). Diff `INVITES.md` against the live roster, `CUSTOM_PROPERTIES.json` against `read_crm_schema`, and report divergences before proposing anything.
4. **Apply in dependency order, one preview per step:** workspace instruction (merge into the live record, then write back the whole text) → custom properties (plain fields) → pages and folders → invites → **pause for the manual step**: the operator creates each agent in the Day AI UI from its `CREATION_CARD.md`, and you verify each exists (and is on the tier its card names) via `assistant_settings → list` before continuing → agent identities → AI-populated properties on their Super owner → skills (custom skills via MCP; Day AI library templates with `add_from_catalog`) → imports (first create any new pipeline the import needs, such as the historical-deals pipeline, with `create_or_update_pipeline_stage`, after confirming it doesn't already exist) → dashboards and campaign records (launch stays with the campaign owner in Day AI).
5. **First-win first.** Within every step, items marked `priority: first-win` deploy before the rest. The pilot users' experience on day one is the whole point of having mapped early.
6. **Resolve every `GROUND-AFTER-CONNECT` marker before enabling its skill.** Look up the live value (real stage names, page ids, actual meeting cadence) in the graph and write it into the prompt. A skill with an unresolved marker does not go live; generic first output is the failure mode we mapped early to avoid.
7. **Hand out the human steps.** Per-user privacy setup instructions and rollout guides from `ENABLEMENT/` go to each person (their activation owner in `PEOPLE.md` verifies completion). These cannot be applied via MCP by design.
8. **Snapshot and record** to `rollouts/<date>-preflight/` exactly like a standard run, and report initiative progress against `map-your-gtm` and `first-win`. Then point at `/start` to verify criteria the normal way.

---

## Notes

- **Preview is mandatory.** Never write to the workspace before the operator approves the change set. The only exception is if the operator explicitly says "deploy without preview."
- **Invites are outward-facing.** They email real people. Treat the invite list with the same care as the skill prompts — confirm role and rationale for each.
- **Respect tier budgets.** Automated skills consume the target agent's slots; over-budget creates are rejected. Prefer one excellent scheduled skill over several thin ones, and prefer a single MANAGED workspace-library skill when a whole team needs the same capability.
- **Don't touch Actions or Opportunity-automation skills** unless the scope explicitly includes them.
- **Chief of Staff rollouts deploy bottom-up** (`docs/playbooks/run-a-team-of-agents.md` Step 7): specialist descriptions, Team Brief pages and folder, specialist publish skills (with their direct deliveries to the person switched off), then the CoS description with its routing table regenerated from the live agents and skills, then the CoS briefing or digest. A briefing deployed before the sections it reads exist opens with nothing but MISSING.
- **Always snapshot after deploying.** The `read`/`list` output is the only before/after record an agent has.
- If the operator is a Member, the only writes available are inviting other Members, the identity of the agent they're connected as, skills on agents they own, and (as a paid user) Template library skills. Be clear about that rather than letting calls fail one by one.
