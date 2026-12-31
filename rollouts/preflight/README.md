# The preflight payload

Everything a workspace needs at launch, authored as files before the workspace exists. `/discover` builds this directory during `map-your-gtm`; `/implement` (preflight mode) applies it the day you connect. Every format here is one the post-signup harness already consumes, so nothing gets rewritten at signup: the map IS the onboarding.

**Privacy in this payload is guidance, not enforcement:** every user applies their own sharing settings at activation, so `workspace/PRIVACY.md` records how the settings work plus the recommended setup per persona, and `ENABLEMENT/` carries the per-user instructions. `/implement` reviews that guidance with the operator before invites go out.

## Layout

```
rollouts/preflight/
  WORKSPACE_INSTRUCTION.md     the one workspace-wide instruction, drafted to a ~3000-char budget (platform cap 7500)
  CUSTOM_PROPERTIES.json       property definitions
  PAGES/                       company/GTM knowledge pages (one .html or .md per page)
  DASHBOARDS/<slug>.md         live dashboard specs: the questions, widget definitions, layout, sharing
  CAMPAIGNS/<slug>.md          planned campaigns: goal, audience, owner + agents, mailbox, sequence, send-limit math
  INVITES.md                   roster + roles + activation owners
  AGENTS/<person>-<archetype>/
    AGENT.md                   the /design-agent spec (identity, value-vs-cost, starter skills)
    CREATION_CARD.md           the manual UI step: name, title, photo, tier
  SKILLS/<slug>.md             one skill per file (see format below)
  IMPORT_PLAN.md               data cleanup + import mappings, per source
  ENABLEMENT/                  rollout assets for humans (see below)
```

## Formats

**WORKSPACE_INSTRUCTION.md:** the full proposed text, at or under ~3000 characters (count it). The platform's hard cap is 7500; the lower budget is the brain's discipline, because every agent carries this text on every turn. At apply time the implementor reads the live record first and merges; on a fresh workspace the merge is trivial, but the discipline is the same because `update` replaces the entire text.

**CUSTOM_PROPERTIES.json:** an array of definitions matching `create_or_update_custom_property`: `name`, `description`, `objectTypeId`, `propertyTypeId`, `options` (for enums), `aiManaged`, `useWeb`. AI-managed properties carry their populating prompt in `description`, written null-case first (what the agent should conclude when the evidence isn't there). `aiManaged` and `useWeb` must be `false` on person (`native_contact`) properties; background enrichment is organization/opportunity-only. **AI population is gated to Super agents:** a property with `aiManaged` or `useWeb` true needs an owning Super agent (`ownerAgent`: which spec in `AGENTS/`, applied as `assistantId`), max 20 per agent, and Super is annual-only. A property with no Super owner ships with both flags `false` and a note on which skill keeps it current. At apply time, plain properties go in at step 4; AI-populated ones wait until their Super owner exists (after step 7).

**PAGES/:** each file is one page. First line is the title; body is the content. Content comes from two places: pages the harness authors (the plan, the fleet design) and **existing docs the operator explicitly approved for conversion at Gate 2** (their sales playbook, process docs); nothing from `discovery/inbox/` becomes a page without that per-doc approval. Converted pages carry a provenance comment naming the source doc, are freshened against what discovery learned rather than copied blind, and never include content the operator wouldn't want workspace-visible. Pages that a loop will maintain name the page owner and the loop's mode in a comment at the top, and the loop itself is drafted in `loops/<slug>.md` with blank ids (`/build-loop` pre-signup). Include the visuals: the agent hierarchy and the key workflows with their owners. Draft them as SVG or Mermaid if you like, but stage a PNG next to each (`PAGES/_assets/`): page images accept only jpeg, png, gif or webp. At apply, pages are created short and appended, images attached and cross-links made live as `/sync-pages` describes ("Uploading the team's own docs"); once applied, each page is mastered in Day AI.

**INVITES.md:** a table: name, email, role (Owner/Admin/Member), why they belong (plan reference), activation owner. This is the input to `invite_member`; every row also appears in `workspace/PEOPLE.md`.

**DASHBOARDS/:** one file per live dashboard page, following `docs/playbooks/build-a-dashboard.md`: who reads it and what they decide, the 4–6 questions, each widget as source + measure + grouping (or report query), the rows and spans, and the sharing (private, a shared folder, or `publishedForUserAt`). Field and stage ids are `GROUND-AFTER-CONNECT`; widgets are saved as visualizations at apply time against the live schema and embedded by `visualization-id` on a `layout: "dashboard"` page. Needs a Professional-or-higher agent to build.

**CAMPAIGNS/:** one file per planned campaign, following `docs/playbooks/set-up-a-campaign.md`. Its decisions are recorded here; the campaign record can be created over the MCP at apply time, but guided setup and draft approval happen in Day AI, launch stays the named owner's call (it's possible over the MCP with `draft_campaign_outreach`), and each worker chooses their own sending mailbox (only they can).

**AGENTS/:** one folder per agent. `AGENT.md` is the standard `/design-agent` spec. `CREATION_CARD.md` exists because **agents cannot be created via MCP** (`assistant_settings` has no create mode): creating an agent is a billing-gated action performed in the Day AI UI, and the harness applies the identity and skills afterward. The card is a standalone page its holder can follow without the harness, so include all of it:

- Agent name, title, photo suggestion, and whose agent it is.
- The tier — Turbo, Professional, Executive, or Super — with the gate that sets its floor and the value-vs-cost line from `AGENT.md` (per `docs/playbooks/choose-a-tier.md`; priced per CLAUDE.md's pricing rules: current figures from https://day.ai/pricing, negotiated or annual terms flagged "confirm with Day AI"). A **Super** agent is annual-only and set up through Day AI sales; the card says so and names who is talking to sales.
- The creation steps, verbatim on every card:
  1. In Day AI, open **Settings → Workspace → Agents**. The tab is locked unless you're an Admin or Owner.
  2. Click **New agent** (or open the member's row menu and choose **Add agent to {their name}**) and follow the wizard: select the tier named on this card, then the avatar and name from this card.
  3. The wizard includes a **Morning Briefing setup step** — skip it, or configure it deliberately. Left on, a default briefing fires weekday mornings by email; the real skills come from this payload next.
  4. **The bill:** an Owner (billing permission) completes the create directly, with the billing impact shown in the wizard. An Admin's create becomes an authorization request a workspace Owner approves under **Settings → Workspace → Billing**. Either way it adds a paid assistant to the bill.
  5. Tell the operator the agent exists. `/implement` then applies its identity (`assistant_settings`) and skills (`manage_skills`).

**SKILLS/:** one skill per file, frontmatter + prompt:

```markdown
---
name: {skill name}
slash_command: {unique per agent}
target: {person's email or "workspace_library"}
agent: {which of their agents}
trigger: SCHEDULE | EVENT | NEITHER
trigger_value: {cron + timezone, or event types}
notification: slack | email
deployment_mode: MANAGED | TEMPLATE      # workspace_library only; MANAGED applies as deploymentMode "SHARED"
library_template: {Day AI template slug}  # optional: use a Day AI template instead of a custom prompt (added in Day AI, not via MCP)
attachments: [{page or folder title}]    # every Page/Folder the prompt tells the agent to read; omit if none
slots: {1 if SCHEDULE/EVENT, else 0}
priority: first-win | standard
---

{the full prompt, written to the /write-skill bar}
```

Three platform constraints bind every skill authored here, checked at apply time: schedules accept exactly four cron shapes with minutes on :00/:15/:30/:45 (daily `0 8 * * *`, weekdays `0 8 * * 1-5`, weekly `0 8 * * 1`, every 4 hours `0 */4 * * *`), and crons are local to the stated timezone; EVENT triggers come from a closed list of six, one per skill (see `docs/INSTRUCTION_ARCHITECTURE.md`), of which the meeting event fires only for meetings the skill's *owner* records; and `notification` must be set explicitly, because a skill with no notification target runs and delivers nowhere.

Where a prompt needs live-workspace grounding that doesn't exist yet (real pipeline stages, actual page ids, a teammate's meeting cadence), mark the spot inline:

```
GROUND-AFTER-CONNECT: {what to look up and where it goes}
```

At apply time, every marker is resolved against the live graph **before** the skill is enabled. A skill with unresolved markers never goes live; a skill that fires generic output on day one is worse than one that fires a day later grounded.

**IMPORT_PLAN.md:** per source: the export file, the cleanup steps, the mapping to Day AI objects (opportunities with amounts/owners/close dates, organizations, people, historical closed deals into their own pipeline), and who vouches for the data. A pipeline or stage the import needs that doesn't exist yet (the historical-deals pipeline especially) goes in the plan with its stages: `/implement` creates it with `create_or_update_pipeline_stage` on approval, before the import, after checking `search_objects` on `native_pipeline` / `native_stage` that it isn't already there.

**ENABLEMENT/:** the change-management half of the payload, for humans not MCP:

- `rollout-guide-<persona>.md`: per-persona; link at most one or two Day AI guides from `docs/GUIDES.md` for the person's main use case instead of re-explaining it; covers what your agent does, your first week, how to engage with the guides/emails/call structures it produces, how to set up your connectors, how to adjust your own skills.
- `privacy-setup-<person>.md`: generated from `workspace/PRIVACY.md`, the exact sharing settings each user applies in their first session (these cannot be pushed via MCP; the activation owner verifies completion).
- `first-24-hours.md`: what to expect. Email sync takes hours before skills have anything to read; workspace context generates overnight. Set the expectation so the quiet start reads as normal, not broken.

## Apply order

`/implement` preflight mode applies in dependency order, previewing at each step:

1. Verify operator role (`list_configuration`)
2. Review the privacy guidance with the operator (`workspace/PRIVACY.md` + `ENABLEMENT/` instructions)
3. Workspace instruction (merge, then write)
4. Custom properties (plain fields; AI-populated ones after their Super owner exists, step 8)
5. Pages and folders
6. Invites
7. **Manual step:** a workspace Owner creates each agent from its creation card (UI-only billing action; see AGENTS/ above)
8. Agent identities (`assistant_settings update`)
9. Skills (`priority: first-win` first, each with its GROUND-AFTER-CONNECT markers resolved before enabling; Day AI library templates added with `manage_skills → add_from_catalog`)
10. Imports (after creating any new pipeline the import needs, such as the historical-deals pipeline, with `create_or_update_pipeline_stage`; see IMPORT_PLAN.md above)
11. Dashboards (widgets need real data to be worth reviewing, so they follow the import) and campaign records, each previewed; campaign launch stays a human step in Day AI

Slices marked `priority: first-win` deploy first within every step they appear in, so the pilot users see grounded output in their first session.
