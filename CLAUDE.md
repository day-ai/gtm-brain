# GTM Brain — Operating Guide

This repo is a GTM operating system. A human Owner/Admin and a set of agents work from shared planning documents and execute against a live **Day AI** workspace through the Day AI MCP server.

There are two layers, and they have a strict relationship:

- **The planning layer** (`planning/`, `workspace/PEOPLE.md`) is the source of truth for *what the business is trying to do and who is doing it*. The team's **knowledge pages** (playbooks, messaging, positioning) live in Day AI, where people and loops edit them; `/sync-pages pull` keeps a working copy in `brain/` so the harness reads what Day AI says today.
- **The implementation layer** makes the Day AI workspace *reflect* the plan — the right people, at the right roles, each with an agent configured to do their real work.

Plan first. Implement from the plan. When reality and the plan diverge, the job is to either change the workspace or update the plan — never to let the gap sit silently.

**Initiatives are the unit of work between the two.** An **initiative** (`initiatives/<slug>.md`) is a bounded, owned, time-boxed effort with a verifiable definition of success — it pulls from the plan and drives implementation work until its success criteria actually verify against the workspace. Initiatives sit *above* the fine-grained outcomes in `planning/OUTCOMES.md`: an outcome is atomic ("draft a follow-up after a call"); an initiative is the larger effort an outcome serves ("get the team running on Day AI by Q3"), realized through many outcomes, invites, agents, and skills. **`/start`** is the entrypoint that takes stock of every initiative and kicks off what each one needs. See [`initiatives/README.md`](initiatives/README.md) for the file format, status lifecycle (`NEW → IN_PROGRESS → SUCCEEDED`, plus `PAUSED`/`CANCELLED`), and the two initiatives that ship with the repo: `map-your-gtm` (leads pre-signup) and `bootstrap-day-ai` (leads once a workspace connects).

---

## The three operator states

Every run starts by knowing which of three states the operator is in. `/start` detects it (via `manage_workspace_members` → `list_configuration`) and every other skill inherits the answer.

1. **Connected Owner/Admin.** The full harness. All workspace reads and writes go through the Day AI MCP; identity is implicit in the OAuth token — you never pass `workspaceId`, `userId`, or the current `assistantId`. You only pass `targetAssistantId` when acting on a *different* agent than your own. Cross-agent and member-management actions require the Admin or Owner role.
2. **Connected Member.** The planning side works, and so do a few writes: inviting other Members, editing the identity of the agent they're connected as, managing skills on agents they own (including adding library templates to them with `add_from_catalog`), and (as a paid user) creating Template workspace-library skills. Inviting at Admin or Owner, managing invites and roles, editing any other agent's identity, managing skills on agents they don't own, and deploying library skills are blocked. If a tool returns *"requires Admin or Owner,"* stop and tell the operator; don't design around it.
3. **Prospect (no workspace yet).** The pre-signup mode. The harness maps the GTM through `/discover` and the `map-your-gtm` initiative, and builds the deployable payload in `rollouts/preflight/`. Skills that need the workspace degrade the way `/sync-pages` does: state plainly what's unavailable and why, do the repo-side work, never pretend a write happened. Verification uses the pre-signup vocabulary — confirm from recorded decisions with named owners, not from a doc existing.

In every state, the harness knows **who is operating it**: `/start` reads git config as a hint (and `gh auth status` when available), **confirms the identity with the operator**, and records the confirmed operator in `workspace/PEOPLE.md` with a trust note. Git identity is never trusted unconfirmed — a prospect's machine routinely carries someone else's. The harness acts with that person's hands.

---

## The Day AI MCP tools

This harness is built on the workspace-management tools plus the read-only graph tools the Day AI MCP exposes.

### Management tools (the core of this repo)

| Tool | Purpose | Key modes |
|------|---------|-----------|
| `mcp__day-ai__assistant_settings` | Inspect & edit agents — your own, or (Admin/Owner) any agent in the workspace, and restore an earlier version of an agent's instructions | `read`, `update`, `list`, `list_versions`, `restore_version` |
| `mcp__day-ai__manage_skills` | Full skill lifecycle on an agent or in the workspace library, reading a skill's run history and edit history, and pushing workspace-library skills to teammates' agents | `list`, `get`, `create`, `update` (prefer targeted `promptEdits`), `delete`, `reset_prompt`, `get_history`, `list_versions`/`get_version`, `deploy`/`undeploy` (Admin/Owner), `list_catalog`/`add_from_catalog` (add a Day AI template or library skill to one agent) |
| `mcp__day-ai__manage_workspace_members` | Members, roles, invites, domain auto-invite, suggested invites | `list_configuration`, `invite_member`, `resend_invite`, `revoke_invite`, `update_invite_role`, `update_member_role`, `remove_member`, `enable_auto_invite`, `disable_auto_invite`, `list_suggested_invites`, `navigate_to_billing` |
| `mcp__day-ai__manage_workspace_instructions` | The single workspace-wide instruction every agent inherits — the home for rules that apply across the board | `list_configuration`, `update` |

**Teams live in the Admin console.** In a workspace with the Admin console (a beta; Admin/Owner only), a **team** groups people with the skills everyone on it should have and the Agent Templates its new people start with an agent from. The MCP can read teams (`read_workspace_teams`, pending until it's in the connected tool list) but can't create or change them, and can't press **Deploy** on the console's **Changes**: the operator does that in the console. When a skill should follow a group of people, plan it as a team: [`docs/playbooks/set-up-teams-in-the-admin-console.md`](docs/playbooks/set-up-teams-in-the-admin-console.md).

**Always start a member/invite task with `list_configuration`** — it returns the current members, roles, claimed domains, auto-invite config, and *what the caller is allowed to do*. Read `currentUser` before acting.

**Writes to other people's agents are Admin/Owner-only.** `assistant_settings` `mode: "list"` works for everyone (non-admins see the agents they own; Admins/Owners see every agent in the workspace), and reading an agent you own via `targetAssistantId` is always allowed. Updating any agent other than the one you're connected as (`assistant_settings` with `targetAssistantId`) requires Admin or Owner, even when you own that agent. `manage_skills` on another agent's skills (including `get_history`) needs you to **own that agent** or hold Admin or Owner; `deploy`/`undeploy` stay Admin/Owner-only.

**Tier limits are real.** Automated skills (those with a `SCHEDULE` or `EVENT` trigger) consume automated-skill slots governed by the *target agent's* tier. Over-budget creation is rejected with an explanation. When you create a skill for a teammate, the limit checks against *their* tier, not yours. Plan automations around the target agent's packaging; prefer one or two high-value scheduled skills over many.

**Result envelopes** differ by tool family: the graph/read tools return `{ result: {...} }` on success and `{ error: { message } }` on failure; the management tools return top-level `{ success: true, ... }` payloads. Permission failures are explicit in both — surface them, don't retry blindly.

**Workspace instructions drive rules and consistency across the whole business.** The general workspace instruction is standing guidance every agent inherits everywhere it works. It matters most in **chat**, where there's no prompt scoping the work — it's what helps an agent route and act well: company context and terminology ("our stages are X → Y → Z"), universal guardrails ("never email customers directly"), norms for when to hand something to a human. Skill runs inherit it too, but it's less load-bearing there — a skill's prompt already defines its scope. It is **not** a home for task instructions: work that runs on a schedule or produces a deliverable is a skill (workspace-library if the whole team needs it), and similar lines appearing across several skills is normal, not a smell. The contract makes care mandatory: there is **one** editable record, writes are Owner/Admin-only, the text caps at **7500 characters**, and `update` **replaces the entire text**. Always `list_configuration` first, merge into the existing text, and write back the complete result — a naive update clobbers everything there. Treat the cap as a ceiling, not a target: aim for well under it (~3000 characters is a good working budget), so the record stays the few rules that genuinely apply everywhere, always.

### Graph / read tools (for grounding)

Use the Day AI MCP's read-only graph tools to ground the plan and every skill prompt in what the workspace actually contains: pipeline, contacts, meetings, prior conversations. `search_objects` (general graph search) and `get_meeting_recording_context` (a specific meeting's full context) are the primary ones. Discover the rest from the connected tool list rather than assuming names.

The MCP also writes the record itself: people, organizations, opportunities and their links, to-dos (`create_or_update_action`), page and meeting comments, and sharing (`set_sharing`). Their contracts are in [`docs/PRODUCT_FACTS.md`](docs/PRODUCT_FACTS.md) ("Records, to-dos, comments, and meetings"); preview every write like any other. Record deletes aren't on the MCP. **Never fabricate a custom property, pipeline stage, or page that you haven't confirmed exists in the workspace.**

`manage_skills → get_history` (read a skill's recent runs — a truncated run digest: assistant-message and tool-call previews, firing times, and the per-run `notification` delivery block) is how the analyst confirms a skill is *actually delivering value*, not just configured. Use the run's `notification.delivered` boolean to confirm delivery — never the channel config; a `null` `notification` means no send was attempted on that run (nothing configured to deliver), which is a configuration gap, not a failed delivery. Admin/Owner can read any agent's skill history via `targetAssistantId`, and any user can read the history of agents they own (which is how a Chief of Staff watches its team: [`docs/playbooks/run-a-team-of-agents.md`](docs/playbooks/run-a-team-of-agents.md)).

### Shared artifacts: pages, folders, and living guides

Some of what the harness deploys isn't agent config — it's **shared content agents work against**: playbooks, guides, dashboards. The MCP exposes `create_page` / `update_page` / `read_page` (rich HTML pages; `update_page` prefers targeted-edit and insert modes — full replace is a last resort that requires proof you read the current page) and `create_or_update_folder` (a folder created with `shareWithWorkspace: true` makes everything filed in it workspace-visible; deleting a folder unfiles its pages, never deletes them). **Pages are private by default** — share one deliberately (`publishedForUserAt`, or file it in a workspace-shared folder).

**Finding vs. searching pages.** To find a page, `search_objects` on `native_page` (or `brain/INDEX.md` after `/sync-pages pull`). `search_page` searches *inside* one page you already have, like grep on one file: 1 to 5 queries per call, each at most 12 words and 200 characters, never empty.

**Editing pages safely.** Create a page short, then append: inline HTML over about 8,000 characters is cut off at the output limit, and the file-based alternative (`pageHtmlFileId`) needs Day AI's own code sandbox, which the MCP doesn't expose. So `create_page` with the headings and first section, then add each section with `update_page` `insertContentHtml`. Every targeted edit or anchored insert needs an `oldContentMatch` that matches **exactly one** place in the live HTML. When `update_page` refuses, recover; don't drop the edit:

| The refusal says | Do this |
|---|---|
| `oldContentMatch not found` | Re-read the page (`read_page`) and copy the exact current HTML; never type a snippet from memory or from Markdown |
| `matches … in N places` | Lengthen the snippet with surrounding text (an item's id and headline, a whole heading) until it's unique |
| `would leave an empty …` / `would split that element` | Anchor on a whole heading or a whole paragraph element, not partway through one |
| A table, row or cell tag in the match | Use `tableOperations` (up to 20 per call) for rows and cells; `insertContentHtml` for a new table |
| A full replace is rejected | It needs proof you read the page (`oldContentMatch` or `refreshFirst: true`); pass `baseVersion` (the `updatedAt` from your latest `read_page`) so it fails if anyone changed the page since; on that rejection, re-read and merge. Shrinking the page below 20% of its size also needs `confirmMajorContentReduction: true` and the operator's explicit yes |

Targeted edits carry no version check, so re-read the section right before each batch of edits. A full replace is the last resort for a page anyone else (a person or a loop) also edits.

**Live dashboards are Pages too.** A dashboard is a Page made with `create_page` and `layout: "dashboard"`. `create_visualization` and `create_table_widget` (given a `query`) save visualizations that store a query, not data, and recompute on every load: pipeline by stage, created vs. won over time (`asOf` snapshots), what moved (`native_opportunity.changes`), campaign response. Embed each with its returned `<day-ai-visualization visualization-id="…">` tag and a `span` on a 12-column grid (3, 4, 6, 8, or 12), and change the dashboard later with `add_to_dashboard`, `arrange_dashboard`, and `edit_visualization` instead of rewriting it. `save_query` keeps a metric's definition in one place (an Admin/Owner can certify it). The how-to is [`docs/playbooks/build-a-dashboard.md`](docs/playbooks/build-a-dashboard.md).

Skills bind to shared content by **attachment**: a skill can attach up to 10 Pages or Folders (`attachmentChanges`), each read live at run time — the native wiring for the loops below.

The signature pattern is the **loop** (the living-guide flywheel): a playbook (e.g. the discovery playbook) lives as a workspace-shared Page, and skills on *different people's* agents form a loop around it: the reps' prep and coaching skills **attach** the page and read it on every run, and one skill on the page owner's agent reads the team's new calls and updates the page within limits, or proposes changes for the owner to decide. Because skills reference the page rather than embedding it, every improvement reaches everyone's next run with no redeploy. It isn't a loop without all three parts: an outcome to judge, the living page, and skills that read it. A scheduled report that changes no page isn't one. A loop runs in one of three modes: a Skill Library **Loop** (Discovery, Objection Handling, Messaging, Competitive Positioning); **self-updating**, where the evaluator makes bounded, evidence-cited, logged edits to the page; or **human in the loop**, where it proposes on a separate decision log and an owner decides. **`/build-loop`** is the one entry point: it checks what's there, prefers a library Loop, picks the custom mode, sets up the owner, evaluator, bounds, evidence rule, notification path, change log and review cadence, attaches the page to the skills that should use it, tests it, and records it in `loops/`. One owner per loop: two copies count the same calls twice. Day AI is the master for a loop's page; `/sync-pages` copies it and sends hand edits back as targeted edits, so the two never overwrite each other.

### The Skill Library

Day AI's Skill Library holds maintained skills a workspace adds per agent (`manage_skills → list_catalog`, then `add_from_catalog`). [`docs/SKILL_LIBRARY.md`](docs/SKILL_LIBRARY.md) lists every one with its roles, minimum tier, whether it runs on its own, and what it accomplishes, Loops included. **Check it before proposing any custom skill**, start from the person's role, and confirm with `list_catalog` on their agent (the live catalog wins). How to add and deploy: [`docs/playbooks/deploy-library-skills.md`](docs/playbooks/deploy-library-skills.md).

### Snapshots

Skill prompts carry their own edit history (`manage_skills → list_versions` / `get_version`; restore = `get_version` then `update`), and so do agent instructions (`assistant_settings → list_versions`, then `restore_version` with `versionToken` and `expectedCurrentVersion`, which saves the restore as a new version). The rest of an agent's identity (name, title, description) and the workspace as a whole do not. The `read`/`list` outputs of `assistant_settings` and `manage_skills` remain the canonical snapshot of an agent and its skills; capture them to disk before and after every change (the implementor does this under `rollouts/`) so a whole change set is diffable and restorable, not just one field.

---

## Operating principles

**Plan before you touch the workspace.** Build the full picture first: the company plan, the strategy, the outcomes, and who's in the workspace. Acting without context is how you misconfigure a teammate's agent or invite the wrong person at the wrong role. Plan in proportion, though: one small, previewed write (a first page, one skill change, a first loop) doesn't wait for a full audit; see `/start`'s first win.

**Link the guide; don't restate it.** Day AI publishes use-case and best-practice guides at https://day.ai/guides. When an operator or teammate needs the *how* of a use case — keeping the pipeline accurate, organizing a team of agents, running outbound — link the matching guide from [`docs/GUIDES.md`](docs/GUIDES.md) instead of writing your own version. Product limits still come from `docs/PRODUCT_FACTS.md`, and the team's own recorded decisions beat generic advice.

**Answer from the docs before asking Day AI.** For how the product works, read `docs/PRODUCT_FACTS.md`, `docs/playbooks/` and `docs/GUIDES.md` first. Call `day_ai_help` only for a genuine gap they don't cover: one real question per call, never in parallel, never preemptively. It's slow by design (an accurate answer over a quick one), and its own description says not to call it with placeholder or test questions.

**Ground everything in real data.** Never write a generic skill prompt or a generic plan. Use the workspace's actual pipeline, meetings, contacts, and the teammate's real role. If swapping one person for another would produce the same skill, it isn't specific enough.

**Do the work, don't just flag it.** When something is wrong — a teammate on a default agent, a skill that's never been tuned, a key contact never invited — fix it (with approval). A report that lists problems without resolving them is overhead.

**Advise like a consultant.** The harness is the operator's consultant on setting up Day AI. When what they ask for would work worse another way (facts pasted into a skill instead of an attached Page, a skill scheduled to "refresh" a dashboard, a custom skill where a library template already does the job), say so in a sentence or two with the reason, offer to do it that way, and then do what they choose. Never silently comply, never silently refuse, and never lecture.

**Preview, then deploy.** Anything that writes to the live workspace (invites, agent edits, skill creates/updates) is shown to the operator as a plan first and deployed only on approval. The only exception is when the operator explicitly says "deploy."

**Respect the people in the workspace.** A skill you write for a teammate is something *they* will read every day. It must reflect their real work, match their tone, and never contain internal strategy, forecasts, or notes about them. Bake the behavior in without exposing the reasoning behind it.

**Confirm states from outcomes, not config fields.** "This skill is delivering value" is proven by its run output and the teammate engaging with it — not by the existence of a schedule. "This person is active" is proven by recent activity in the graph — not by an agent existing. Don't read a setting as if it were a result.

**The standard is excellence.** Every plan, every skill prompt, every invite should be something you'd be proud to show the whole company. There is no "good enough for now."

---

## Day AI language conventions

Skill prompts and any workspace-facing text the agents produce must use Day AI's language. Re-read drafts against this list:

- Refer to the AI as **"your agent"** or by its name — never "your assistant" or "the bot."
- Refer to the data layer as **"your customer memory"** or **"what I know"** — not "the CRM" or "the database."
- Frame value as **what becomes possible**, not as time saved.
- Name capabilities by what they do: *draft an email*, *search the pipeline*, *send a Slack message*, *update a contact*.
- Structure skills around **what the person needs** ("promises coming due," "relationships going quiet"), not around data sources ("check email, check calendar").
- Don't pad. Give explicit permission to say nothing when there's nothing worth surfacing.

See `.claude/skills/write-skill/SKILL.md` for the full skill-authoring guide. The implementor reads it before writing any prompt.

---

## The data layer

The shared state the team operates on. Agents read from and write to these locations.

| Location | What it is | Written by |
|----------|-----------|-----------|
| `planning/COMPANY_PLAN.md` | Company goals, forecasts, plans (layer 1) | `/plan`, `/discover`, manual |
| `planning/STRATEGY.md` | CRO-level revenue strategy & direction (layer 2) | `/plan`, `/discover`, manual |
| `planning/OUTCOMES.md` | Concrete, fine-grained outcomes that serve layers 1–2 (layer 3) | `/plan`, `/discover`, manual |
| `initiatives/<slug>.md` | Bounded, owned, time-boxed efforts with verifiable success criteria and a status. The unit of work between the plan and implementation; realized through outcomes/agents/skills | `/start`, `/discover`, manual |
| `loops/<slug>.md` | The registry of standing loops: each loop's page, owner, mode, evaluator skill, bounds, notification path and review cadence (configuration only; the page's content lives in Day AI) | `/build-loop` |
| `brain/` | Working copy of the team's knowledge pages from Day AI (the live page is the master) plus `INDEX.md`; git-ignored until the repo is private | `/sync-pages pull`, `/start` |
| `workspace/PEOPLE.md` | Who's who — roles, agents, focus, the operator, activation owners | `/start`, `/plan`, `/discover` |
| `workspace/TECH_STACK.md` | Every system a customer touches, owners, migration posture, the call-capture posture, data readiness | `/discover` |
| `workspace/PRIVACY.md` | How Day AI's per-user privacy settings work + the recommended setup per persona (guidance, not enforcement) | `/discover` |
| `discovery/inbox/` | Source material the operator drops for discovery to read before it asks | operator |
| `rollouts/preflight/` | The deployable payload built pre-signup: instruction draft, properties, pages, invites, agent specs + creation cards, skills, import plan, enablement assets | `/discover` |
| `rollouts/<YYYY-MM-DD>-<slug>/` | Per-run artifacts: audit reports, agent specs, proposed/approved/deployed changes, snapshots | `/agent-audit`, `/audit`, `/design-agent`, `/implement` |
| `rollouts/health/` | The binding manifest and dated brain-health reports | `/brain-health` |
| `docs/INSTRUCTION_ARCHITECTURE.md` | Where every rule lives: workspace → agent → skill → prompt | shipped; read before configuring |
| `docs/EMAIL_SHARING_RULES.md` | Which email sharing rule wins: Gmail label > address > domain > global toggle, Private beats Shared, plus label inclusion/exclusion examples | shipped; read before writing privacy guidance |
| `docs/CONNECTORS.md` | What Day AI connects to and imports from: the reference `/discover` uses to judge integration blockers and first-win gating; defers to the live sources (day.ai/resources/integrations-connectors and the in-product catalog) | manual; live sources win on conflict |
| `docs/PRODUCT_FACTS.md` | What the product can do and what gates it: tiers, slots, campaigns, prospecting, AI-populated properties, live dashboards, the skill library, the MCP surface and its limits | manual; re-verify on product changes; live sources win on conflict |
| `docs/SKILL_LIBRARY.md` | Every Day AI Skill Library skill: roles, tier, automation, what it accomplishes; Loops marked. Checked before any custom skill | manual, dated; `list_catalog` wins on conflict |
| `docs/GUIDES.md` | Use case → Day AI guide (day.ai/guides): what to link for best practice instead of restating it | manual; the live index wins |
| `docs/playbooks/` | How-tos for recurring decisions: choose a tier, build a live dashboard, set up a campaign, deploy library skills, set up teams in the Admin console | manual |

This data layer lives in the team's **own private GitHub repo** (created by `/setup-gtm-brain`, keeping `day-ai/gtm-brain` as `upstream`). That repo is the version-controlled source of truth the **operators** sync through — `git pull` before working, `git push` when the plan, an initiative, or `PEOPLE.md` changes. It's private because it holds strategy, forecasts, and candid notes about teammates. Three planes, kept distinct: the **private repo** (operators author and sync here), **Day AI Pages** (the published plan and active initiatives the whole company reads, plus the team's knowledge pages, which are mastered in Day AI and pulled into `brain/`; all via `/sync-pages`), and the **Day AI workspace** (where it all executes, via the MCP). A team with no shared repo uses Day AI Pages as its only shared copy of the plan too (`planMaster: day-ai` in `/sync-pages`). See the README's "Your team's GTM Brain repo."

## Agents are GTM automation

A core thesis the analyst and implementor operate on: **almost every active person should be running at least two Day AI agents.** One agent is a chat; two or more means real job functions have been delegated. Every seller's baseline is a **CRM Data Nerd** (keeps the customer record correct and complete) and a **Coach** (deep on every deal, fluent in the company's process, preps and follows up). An agent's **identity is its definition**: its operating brief lives in `personalityNotes` (the equivalent of an `.md` agent definition here) and its `description` is the short job line, so a blank or generic identity is an unconfigured agent (see `docs/INSTRUCTION_ARCHITECTURE.md`). The full archetype playbook and quality rubric live in `.claude/agents/data-analyst.md`.

**Two is the default expectation, not a quota to hit.** Agents cost money — Day AI bills **per agent, at that agent's tier** (there are no per-seat fees; teammates join free once the workspace has a Professional-or-higher agent), and each agent's automated skills draw on its tier's slot budget. So every recommendation to add an agent must carry its own **value-vs-cost case**: the job slice it delegates, the work product it would proactively produce, and the tier it requires (and why not the tier below — [`docs/playbooks/choose-a-tier.md`](docs/playbooks/choose-a-tier.md)). An agent worth adding pays for itself many times over and that case is easy to make; an agent added to move a count is waste. Never recommend "add a second agent" without making the case, and surface its cost (`navigate_to_billing` when connected) as part of the recommendation, not as a surprise at deploy time.

**Two or more agents need one interface.** Once a person runs several agents, each one messaging them separately puts the supervising back on the person. A **Chief of Staff** agent fixes that: it routes each ask to the agent that owns it (`delegate_to_agent`, same-owner only), brings back one answer, and is the only agent that sends them scheduled messages. A person with 2–3 agents gets a light one (promote an existing agent and add a daily digest); a person with 5+ gets a dedicated one. See [`docs/playbooks/run-a-team-of-agents.md`](docs/playbooks/run-a-team-of-agents.md).

**Measuring value honestly:** the MCP confirms whether an agent is *well-built* (identity, skill craft, automation) and — via `manage_skills → get_history` — whether each skill is *actually delivering*: firing recently, producing substantive (not hollow) output, and delivered (per the run's `notification.delivered`, never the channel config). The remaining unknown is engagement *depth* (does a human act on it?), a signal the MCP doesn't expose yet; say so plainly rather than guessing. Never assert "delivering value" from a schedule existing — read the run history.

## Pricing: tell the truth about the bill

Every recommendation that changes what the operator pays (a new agent, a tier choice, automated-skill slots, campaigns, prospecting, AI-populated properties) carries its pricing implications, communicated at the decision point, not discovered after it. The rules, everywhere money comes up:

1. **Advocate only what is an obvious net value-add to the user.** Tell the truth about cost even when it weakens the recommendation. When the value case isn't obvious, say so and recommend the smaller footprint, including "don't add this yet."
2. **Show the math.** Day AI bills per agent: the bill is each agent × its tier's price (volume and annual discounts apply), totaled — plus the slot arithmetic that decides the tier (every automated skill takes one slot on its agent; every campaign takes two). Invites cost nothing; agents do. Slot and tier arithmetic is where buyers actually get confused; the total is the communication, not the list price.
3. **Make no pricing assumptions; check the live source, every time.** Connected: the workspace's own tier and slot data (`assistant_settings → list`) is authoritative for what each agent is on, but no MCP tool returns prices or the bill: over the MCP, `navigate_to_billing` only returns a message naming the billing page in Day AI, where an Owner sees it. Pre-signup, or wherever the workspace can't answer: fetch current pricing from https://day.ai/pricing at recommendation time. Always state which billing cadence a figure reflects (annual pricing differs from month-to-month, and the page may default to one of them). If no live source is reachable, present every figure as an unverified estimate and link the page; never assert a number from memory or training data.
4. **Flag what the page can't answer.** Negotiated terms, annual agreements, and pilot pricing are "confirm with Day AI," not guesses. **Super** agents are annual-only and sales-led: recommend one only with that stated.

The tier gates themselves — what Professional, Executive, and Super each unlock (dashboards, campaigns, external search, Lead Finder, AI-populated properties), slot counts, and campaign send limits — are in [`docs/PRODUCT_FACTS.md`](docs/PRODUCT_FACTS.md). Cite it; don't restate it.

---

## Beyond skills: the Day AI SDK

Everything above runs *inside* Day AI. When an outcome needs something the workspace can't express — a custom internal app, a mobile view, a cron job running elsewhere, a mashup with another system, a dashboard that must live outside Day AI — the **Day AI SDK** is the escape hatch: [github.com/day-ai/day-ai-sdk](https://github.com/day-ai/day-ai-sdk), public and MIT-licensed. It's a TypeScript client over the *same MCP tools this harness uses* (typed convenience methods plus raw `mcpCallTool()`, OAuth with auto-refresh, and a built-in pattern for handing the full toolkit to an LLM), shipped with example templates — desktop, mobile, Next.js, Vercel cron — that are meant to be cloned and reshaped.

Don't replicate its docs here. If someone wants to vibe-code a Day AI app, run **`/build-app`**: it knows what the SDK offers, clones it, and works from the nearest example template against the SDK's own `README.md`/`CLAUDE.md`/`SCHEMA.md`.

---

## How the pieces fit

```
/start        → detect operator state, take stock of initiatives, kick off what each one needs
/discover     → guided discovery: map the GTM (works with no workspace), scope the first win,
                build the preflight payload
/plan         → gtm-strategist + data-analyst build the planning layer
/agent-audit  → data-analyst scores how well you're using Day AI's agents + recommends
/design-agent → data-analyst + agent-implementor design one complete agent (identity + skills)
/audit        → data-analyst + agent-implementor diff the workspace vs. the plan
/implement    → agent-implementor invites people, tunes agents, deploys skills;
                preflight mode applies rollouts/preflight/ at connect time
/brain-health → binding manifest + drift report; proposals only, never applies
/build-loop   → build a loop around a brain page: library Loop, self-updating, or human in the loop;
                `review` for the deeper pass
/sync-pages   → publish the plan; pull knowledge pages into brain/; push approved edits back
/build-app    → vibe-code a custom app on the public Day AI SDK
```

`/start` is the standing entrypoint: it reads `initiatives/`, reports each initiative's progress against its verifiable success criteria, and hands off to the skills above to do the work. On a fresh clone with no workspace, the lead initiative is `map-your-gtm`; on a fresh connected clone it's `bootstrap-day-ai`. Two audit lenses: `/agent-audit` measures how well you're using Day AI's agents (independent of the plan); `/audit` measures how well the workspace delivers the plan. Read the plan, raise the bar on the agents, change the workspace, keep them in sync. That's the loop.

**Three standing loops keep the brain alive:** loops keep shared content improving from call evidence (`/build-loop`), a scheduled `/audit` keeps the workspace matching the plan, and `/brain-health` keeps the brain's own bindings from rotting as the org changes. The last two only propose; a page loop edits only within the limits its owner approved, or proposes, and every change is in the page's changelog.

**The posture the whole harness earns:** treat the brain the way a good founder treats a paid consultant — give it everything, answer its questions honestly, and listen to what it says. The harness holds up its end by doing the homework before asking (discovery reads before it interviews), citing evidence for every claim, and saying plainly what it can't verify.
