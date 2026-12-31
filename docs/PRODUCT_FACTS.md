# Day AI Product Facts

> **What this is:** the brain's reference for what the Day AI product can do
> and what each capability is gated on: agent tiers, automated-skill slots,
> campaigns, prospecting, AI-populated properties, live dashboards, the skill
> library, and the Day AI MCP surface this harness drives. Skills and agents
> in this repo cite this file instead of restating facts, so a product change
> is a one-file edit.
>
> **The live sources win.** For prices, always fetch https://day.ai/pricing
> at recommendation time (CLAUDE.md's pricing rules); connected, the
> workspace's own billing and tier data is authoritative. For tools, the
> connected MCP tool list is authoritative: if a tool named here is missing
> or has changed shape, trust the tool list, say so, and update this file.
> Never assert a figure from this file that a live source contradicts.

For *how* to run a use case well (best practice, not limits), link the
matching Day AI guide from [`GUIDES.md`](GUIDES.md).

**Last verified:** 2026-11-18, against the Day AI product source and
https://day.ai/pricing. Delegation and cross-agent reads were verified
2026-11-22. Page editing limits, `search_page`, meeting-recording
fields, skill delivery and agent instruction versions were verified
2026-12-24 against daydotai main, and so were teams and the Admin console.

---

## Billing model: per agent, not per seat

- **Day AI bills per agent.** Each agent is billed at its tier's flat monthly
  rate. There are no per-seat fees and no usage-based pricing. Human
  teammates join free once the workspace has at least one Professional (or
  higher) agent.
- **The bill is agents × tier price.** Volume discounts apply automatically
  as the agent count grows, and annual billing is discounted. Read the
  current tiers, discounts, and cadence from https://day.ai/pricing (and
  say which cadence a figure reflects).
- **Free members** can search, view, and share, and their meetings and
  email are captured. They have no agent and run no skills.
- So the cost of a recommendation is always **which agents, at which tier**:
  never "a seat." An invite on its own costs nothing.

## Agent tiers

There are four customer tiers, ranked cheapest to most capable, plus Free
(no paid agent). Each tier includes everything in the tiers below it.

| Tier | What it adds | Automated-skill slots | Schedules allowed |
|------|--------------|-----------------------|-------------------|
| **Free** | Capture, search, view, share; no agent tools | 0 | none |
| **Turbo** | Task management, email drafts, web search, Pages and notifications | 2 | daily, weekdays, weekly |
| **Professional** | Pipeline and opportunity management, custom properties and views, pipeline analytics, analytics and code execution, **live dashboard widgets**, working campaigns (drafting, approving, sending); can create a workspace | 5 | daily, weekdays, weekly |
| **Executive** | **Creating and launching campaigns**, custom campaign instructions, contact identification and external people/organization search | 10 | adds every 4 hours |
| **Super** | **Lead Finder** (agentic web prospecting, lookalikes of your best customers), campaigns that prospect their own leads, multiplayer campaigns, and **up to 20 AI-populated custom properties** per agent | 10 | adds every 4 hours |

- **Super is sold on annual plans only**, sales-led ("talk to sales"). It
  isn't offered in self-serve onboarding, which offers only Professional and
  Executive.
- **Partner** is a staff-only $0 tier that Day AI deploys for Partner
  Program members: chat only, no automated skills, no premium tools. It
  never appears in customer tier pickers. Never recommend it.
- The tier gates **tools**. An agent's tools come from its tier's tool list,
  so a skill that needs a tool the target agent's tier lacks simply can't
  call it, whatever the prompt says.

### Automated-skill slots, precisely

- A skill uses a slot when it is **enabled** and has a **SCHEDULE or EVENT**
  trigger. On-demand skills (`NEITHER`) are free. Default and system skills
  don't count; **Day AI library templates do**, once automated.
- The limit is checked against the **target agent's** tier when an
  automated skill is created or assigned (including library deploys and
  campaign provisioning).
- **On a tier downgrade, skills over the new limit, or on a schedule the new
  tier doesn't allow (every 4 hours), are switched off.** Read the agent's
  skills before recommending a downgrade.
- **Each campaign uses two of its agent's automated slots** (the drafting
  skill and the status skill). A Professional agent with five slots that
  works two campaigns has one slot left.

### Who needs which tier (the gates the product enforces)

| To… | Needs | Checked against |
|-----|-------|-----------------|
| Run any scheduled or event skill | Turbo or higher | the target agent |
| Build live dashboard widgets | Professional or higher | the agent doing the build |
| View, work, approve, and send a campaign's drafts | Professional | the user's highest-tier agent |
| Be the agent that works a campaign | Professional | that agent |
| Create, set up, or launch a campaign | Executive | the user's highest-tier agent |
| Search external people and organizations | Executive | the agent |
| Prospect net-new accounts (Lead Finder) | Super | the user's highest-tier agent |
| Turn on AI population (`aiManaged` / `useWeb`) for a custom property | **a Super agent that owns the property, with a free slot (max 20)** | the owning agent |

The AI-property gate has one exception: a small set of workspaces that were
already using AI-managed properties when Super launched keep that ability on
any agent, as long as they are billed annually. Don't assume a workspace is
in that set; if a property create is refused, read the error.

See [`playbooks/choose-a-tier.md`](playbooks/choose-a-tier.md) for how to
turn these gates into a recommendation.

## Campaigns (generally available)

A campaign is an agent-worked outbound sequence: an audience is enrolled
(from a CSV, from customer memory, or from prospecting on Super), the agent
drafts each touch, a human approves the drafts, and the drafts send from a
teammate's Gmail mailbox. Follow-ups stop when someone replies, unsubscribes,
or bounces.

- **Sequence:** email touches. Default 3 per member (1 to 5; 1 is a single
  send with no follow-ups), at least 3 days apart by default (1 to 30).
  Plan campaigns as email sequences.
- **Review is mandatory today:** every draft lands in a review queue.
  Approving sends nothing: **Approve all** approves every pending draft, and
  **Send all approved** is the separate step that sends the approved ones
  (or **Send now** on a single draft). Auto-send trust levels exist in the
  schema but aren't enforced yet; don't promise them.
- **Sending mailbox:** each person who works the campaign sends from one of
  their own connected Gmail accounts, and only that person can choose it
  (no one else, Admins included): on the campaign page in Day AI, or over
  the MCP with `select_campaign_worker_inbox` when they're the one
  connected. That tool is offered over the MCP and in skill runs, not in
  chat. A worker's mailbox is fixed once they choose it, and follow-ups stay on
  the first touch's thread.
- **Send limits:** each mailbox sends at most **50 emails per rolling 24
  hours by default**. A workspace Owner can raise this to a hard maximum of
  **250** (Settings → Sending) after accepting a sender-reputation warning.
  The limit counts every campaign and one-off send from that mailbox.
- **Cost:** see the tier gates above, plus **two automated slots per
  campaign** on the agent that works it.
- **Via the MCP:** the harness can read campaigns (`list_campaigns`,
  `get_campaign_details`, `get_campaign_drafts_in_flight`) and manage them
  (`create_or_update_campaign`, `add_campaign_members`, `populate_campaign`,
  `draft_campaign_outreach`, `refine_campaign_drafting`, …). **Launch is on
  the MCP too:** `draft_campaign_outreach` with `mode: "sample"` drafts a
  small sample batch for review, and `mode: "launch"` (the default) drafts
  every undrafted member. **Guided setup** (an in-app card flow) and
  **draft approval** (the review queue) run in Day AI itself; every draft
  still lands in the review queue above.

See [`playbooks/set-up-a-campaign.md`](playbooks/set-up-a-campaign.md).

## Live dashboards on Pages

A **dashboard** is a Page made with `create_page` and `layout: "dashboard"`.
It holds saved visualizations that store a query, not data, and recompute
every time it opens, so relative windows like "last 30 days" slide
automatically and it never needs a schedule. A plain page holds static
charts only and refuses live ones; a page can link to a dashboard but not
embed it.

- **`create_visualization`** builds a chart from customer memory. It can
  count, sum, average, take a ratio (e.g. win rate), make a stage-history
  funnel, or give a weighted forecast. It can group by stage, owner, date,
  relative date, relationship, or campaign member status, and add up to three
  viewer filter dropdowns. It picks the chart (KPI tiles, bars, lines,
  funnels, heatmaps, …) from the question you put in `chart.title`.
- **`create_table_widget`** builds a live table: a flat list, a grouped
  list, or a pivot (1,000 rows by default). A table is the appendix of a
  dashboard, not its lead.
- **For a dashboard, pass `query` (or a saved `queryId`).** The tool saves a
  visualization and returns its `visualizationId` and an embed tag,
  `<day-ai-visualization visualization-id="…">`. Saved visualizations are
  **shared with the workspace by default**; `private: true` keeps one to the
  user. Look first: `search_objects` on `native_query` and
  `native_visualization`, and reuse a fit (pass `widgetId` to put an existing
  visualization on another dashboard) before building a new one.
- **Report queries** (`query`) cover history and movement:
  - `asOf` snapshots of the pipeline: one point in time (`{at}`) or a series
    (`{every: week|month|quarter}`), with `createdInPeriod`, `wonInPeriod`,
    and `closesInPeriod`.
  - **`native_opportunity.changes`**: one row per deal movement in a window
    (New, Advanced, Close date pushed, Slipped, Increased, Decreased, Won,
    Lost).
  - **`native_opportunity.bridge`**: start-to-end pipeline walk; the signed
    steps sum exactly.
  - property and stage history, and an `activity` dataset (email, events,
    meetings, calls, tasks).
  - calculations: running totals, rank, percent of total, period-over-period
    change, and moving averages.
- **Layout** is rows on a 12-column grid. Each embed takes a `span`: `3` (a
  quarter: KPI tiles), `4` (a third), `6` (a half: most charts), `8` (two
  thirds), `12` (the full row: tables, wide charts). Put 2–4 side by side in
  a `<day-ai-dashboardgrid>` whose spans add up to 12; a widget alone is a
  full row. Headings make sections. Other blocks show as text tiles, so keep
  long notes on a separate page. Default Date and Owner filters go in one
  `<day-ai-dashboardfilters>` tag under the title.
- **Changing a dashboard without rewriting it:**
  - `add_to_dashboard`: put saved visualizations (up to 24 per call) on an
    existing dashboard, optionally with a `span` and a `section`.
  - `arrange_dashboard`: move, resize, or remove tiles; add, rename, or
    remove sections; set the default Date and Owner filters.
  - `edit_visualization`: change a visualization's title, look, or query in
    place. It's one shared object, so the change shows everywhere it's used.
  - `share_visualizations`: visualizations keep their own sharing, so
    sharing a dashboard doesn't share its tiles. Run it with `dryRun` (the
    default) to see who can't see what, then `dryRun: false` when the
    operator agrees.
  - `archive_visualization`: archive a visualization or saved query
    (restorable), only when the operator asked; needs `confirmed: true`.
  - `migrate_dashboard_widgets`: move an older page's live widgets onto a
    new dashboard (dry run first).
  - `read_dashboard`: read a dashboard's tiles and numbers as the user sees
    them.
- **Saved queries and certification.** `save_query` saves a named query
  that visualizations draw from (shared with the workspace unless
  `private: true`). Changing one changes every visualization that follows
  it, so the first call returns the dependents and changes nothing until
  `confirmed: true`. An Admin/Owner can **certify** a query
  (`certified: true`) as the workspace's agreed definition of a metric; only
  an admin can then change it. Prefer a certified query when one fits.
- **Gates:** Professional or higher for the visualization tools (the
  dashboard tools come with them). A viewer needs access to the page and
  to each visualization on it, and each viewer's query runs with their own
  access.
- Custom-property ids used in a widget must be copied verbatim from
  `read_crm_schema`; a wrong id is rejected rather than charting $0.

## Pages, sharing, and folders

- `create_page` makes a page **private by default.** Share it with the whole
  workspace by passing `publishedForUserAt` (an ISO timestamp) on create or
  update, or file it in a folder created with `shareWithWorkspace: true`.
  `""` unshares it. `madeExternalAt` makes a public link: an outward-facing
  act, so always confirm it with the operator.
- Over the MCP, send page HTML inline as `pageHtmlContent`. `pageHtmlFileId`
  takes a file from Day AI's own code sandbox, and `execute_code` isn't on the
  MCP. Inline HTML over about **8,000 characters** is cut off at the output
  token limit and the call is discarded, so create a long page short (its
  headings and first section) and append each further section with
  `update_page` `insertContentHtml`.
- **Finding vs. searching.** `search_objects` on `native_page` finds pages.
  `search_page` searches inside one page you already have (like grep on one
  file): **1 to 5 queries** per call, each at most **12 words and 200
  characters**, never empty; unquoted words must all appear in the same
  block, and "double quotes" match an exact phrase. It returns snippets with
  `read_page` cursors, and a no-match result is definitive.
- `get_share_url` returns a page's link. `read_folder` and `move_to_folder`
  manage filing.
- `set_sharing` switches a page, dashboard, visualization, or saved query
  between `workspace` and `private`, only when the operator asked
  (`confirmed: true`). Making a page private can detach it from workspace
  skills that attach it: the first call then changes nothing and lists those
  skills; call again with its `impactRevision` once the operator agrees.
  Public links stay in Day AI's Share popover.
- **Reading pages for a sync.** `read_folder` lists a folder's pages with
  each page's `updatedAt` and `isDashboard`, and with `depth` (up to 5) the
  nested folders too, in one call of at most 200 entries in total (`hasMore`
  says when there are more). `read_page` returns the body in chunks
  (`nextCursor` until `hasMore` is false) and the page's `updatedAt`, which
  serves as its version.
- **Editing safely.** `update_page` has targeted modes (`oldContentMatch` +
  `newContentReplace`; `insertContentHtml` with `after_match` or
  `before_match`; `tableOperations`) and a full replace. `oldContentMatch`
  must match exactly one place on the page (a snippet found in several
  places is refused), so anchor on a unique snippet. An insert can't put a
  paragraph in the middle of a list item, and a block insert anchored
  partway through an element (or one that would leave an empty element) is
  refused: anchor on a whole heading or paragraph. Table, row and cell tags
  are refused in a match; change tables with `tableOperations` (up to 20 per
  call). The recovery for each refusal is in CLAUDE.md ("Editing pages
  safely").
  A full replace needs proof you read the page (`oldContentMatch` or
  `refreshFirst`) and accepts `baseVersion` (the `updatedAt` from your
  latest `read_page`): it is rejected if the page changed since; targeted edits
  have no version check, so re-read right before editing. A replace that
  shrinks the page below 20% of its size also needs
  `confirmMajorContentReduction: true`.
- **A skill created over the MCP starts with Private Data Access on** (it
  can read the owner's private calls and email), and the MCP can't change
  that. A skill that writes a shared page should have it turned off by its
  owner in Day AI.
- `get_member_sharing_settings` (Admin/Owner) reads every member's email and
  meeting sharing setup, the Sharing column of the Members tab.

## Records, to-dos, comments, and meetings

All on the MCP. Call `read_crm_schema` before writing a record, and find the
record with `search_objects` first; never guess an id.

- **People and organizations:** `create_or_update_person_organization`
  (or `batch_create_or_update_people_organizations`). Omit `objectId` to
  create (Day AI assigns the id; email and domain are stored as
  properties); pass the exact `objectId` to update. An organization's domain
  can't be changed.
- **Opportunities:** `create_or_update_opportunity`, or
  `batch_create_or_update_opportunities` for many. A create that matches an
  existing open opportunity on the same organization is blocked and returns
  that one's id: update it instead. Pass `allowDuplicate` only after the
  operator confirms it's a separate deal.
- **Links between records:** `create_or_update_relationship` (a person to
  an organization or a deal, a record or meeting to a page, and so on).
- **History:** `read_object_history` (who changed what on one record) and
  `read_property_history` (one field across a set of records).
- **To-dos (actions):** `create_or_update_action`. On create, omit
  `actionId` and set `title` and `assignedToAssistant`: `true` makes it the
  agent's own task, run at `executeAt`; `false` needs the person's
  `ownerEmail`. Optional `dueDate`, `priority`, and links (`people`,
  `domains`, `opportunityIds`). On update, pass `actionId` plus
  `expectedTitle` (its current title) so a wrong id is refused. Close one
  with `status: "COMPLETED"` or `"DISMISSED"`. New actions are visible to
  the workspace; only the action's owner can make it `private`.
  `add_to_action_queue` puts actions in the user's focus queue.
- **Comments:** `read_page_comments`, `create_page_comment`,
  `update_page_comment` on pages, and the same three for meetings
  (`read_meeting_comments`, `create_meeting_comment`,
  `update_meeting_comment`, by `meetingRecordingId`). A new thread can anchor
  to an exact `quote`; reply with `threadId`; plain text, up to 5,000
  characters. Update edits your own message or resolves and reopens a
  thread.
- **Meetings:** `get_meeting_recording_context` reads a meeting's summary,
  notes, and transcript; `get_context_for_meeting_recording_citations`
  returns transcript excerpts to quote. In `search_objects` on
  `native_meetingrecording`, only recordings with `status/latest/code` eq
  `READY` have a transcript; always pass `timeframeStart` (it filters on
  `storedAt`); find attendees through the `attendee` relationship. There is
  no `attendees` or `summary` property on a recording (those belong to
  calendar events): use `title`, `topic`, `description`,
  `descriptionBullets`, `summaryShort` or `summaryLong`, and read any other
  field id from `read_crm_schema`. `create_meeting_recording_clip` makes a clip with a
  **public, view-only link**: confirm with the operator first.
  `create_calendar_event` adds a hold to the authorizing user's own Google
  Calendar. Importing recordings from another recorder
  (`get_meeting_import_format`, `import_meeting_recordings`) is Owner/Admin
  only, a dry run first, and recordings land private.

## Skills: what the platform supports now

- **Triggers:** `SCHEDULE` (daily, weekdays, weekly, every 4 hours; the
  minute must be 0, 15, 30 or 45, e.g. `15 7 * * 1-5`; a timezone is required; every 4 hours needs Executive or higher), `EVENT` (six
  selectable events, listed in `INSTRUCTION_ARCHITECTURE.md`; one event per
  skill, so a second event means a second skill), or `NEITHER`. Notes no
  longer trigger skills.
- **Delivery:** set `notificationType` explicitly. A skill created without it
  delivers nowhere; there is no email default. Email and Slack DM reach
  **only the skill's owner**: `send_notification` can't email or DM anyone
  else. To reach a team, configure a Slack channel in
  `slackNotificationChannels` (its Day AI SlackChannel UUID; the Day AI
  Slack app must be in it; scheduled runs can post only to configured
  channels, and a Slack Connect channel only when explicitly configured;
  add `__dm` to keep the owner's DM). People are tagged by email
  (`slackMentions`); if one can't be found in Slack, nothing is sent.
- **Attachments:** a skill can attach up to **10 Pages or Folders**, each
  with an instruction of up to 500 characters (`attachmentChanges`). The run
  reads them live (a folder includes pages added later). This is the
  preferred way to bind a skill to a living guide. Only Pages and Folders
  attach, not email templates. Library skills accept only workspace-shared
  ones, and unsharing one detaches it for good. Managed copies read the
  source's attachments; a Template's copies keep the list they were made
  with. A deleted page drops off silently, and nothing checks that a page
  the prompt names is attached.
- **Includes:** a user-created agent skill can fold in up to 5 other skills
  on the same agent (`includedSkills`), so a shared voice ("Email Writing")
  lives in one place. Library skills can't use includes.
- **Connectors:** a user-created agent skill can use the owner's connected
  MCP connectors (`mcpProviders`). Connectors named on a skill are
  pre-approved for its runs. Template library skills can't name connectors,
  and Managed library skills can name at most HubSpot, and only in some
  workspaces; if a create is refused, read the error.
- **Targeted edits and versions:** `manage_skills update` takes
  `promptEdits` (`oldPromptMatch` → `newPromptReplace`) with
  `basedOnPromptVersion`. Prefer this over full replace. `list_versions` and
  `get_version` read a skill's edit history, and restoring an old version is
  `get_version` and then `update`.
- **Run history:** `get_history` returns run digests with the `notification`
  delivery block, and can filter to runs that called a given tool
  (`calledTool`). It pages newest first, up to 20 runs a page, with no date
  filter. Message previews are truncated (about 500 characters of text), so
  a skill that will be read this way should put its summary at the top of
  its final message. The owner of an agent, or an Admin/Owner, can read it.

## Delegation: a team of agents

One user can own several agents, and they can hand work to each other. This
is what the Chief of Staff pattern runs on
([`playbooks/run-a-team-of-agents.md`](playbooks/run-a-team-of-agents.md)).
Verified 2026-11-22.

- **`delegate_to_agent`** hands a task to another agent. Inputs:
  - the target `assistantId`, a `title` (under 50 characters), a
    self-contained `prompt`, and a `model`;
  - optional `objects` (up to 8 records, attached to the delegated chat as
    context), `skillId`, `editsObjects`, `notifyUser` (`email`, `slack`), and
    `allowSkillNotifications` (Slack channels only, never a DM or email).
- **Same owner only.** An agent can delegate only to agents owned by the same
  user, and the Admin and Owner roles don't change that. Handing work to a
  teammate's agent is refused, because that agent runs with its own owner's
  access. An agent may delegate to itself, which is how it splits up long,
  repetitive work.
- **One level deep.** Only a top-level run can delegate: the user's chat, a
  scheduled or event skill run, or a campaign run. A delegated run cannot
  delegate again, to another agent or to itself. The coordinator does all the
  fanning out, and specialists don't hand work to each other mid-task.
- **Asynchronous.** The call returns immediately, and the result posts back
  into the asking chat as a new message. Each delegated run has roughly an
  hour. A scheduled skill that delegates gets a resume turn when results
  arrive, and keeps its permission to notify. No cap on parallel delegations
  is enforced.
- **What the receiving agent sees:** only the prompt, the attached objects,
  the user's standing memory, and its own description and skills. It doesn't
  see the asking conversation and keeps no memory between delegations. A
  follow-up delegation restates the full context.
- **`skillId`** runs the task in one of the target agent's own skills. The
  skill must exist on that agent and be enabled; to use another agent's
  skill, delegate to that agent. The agent roster in each agent's context
  lists the user's own agents (up to 20, and up to 8 skills each) as
  `/slash-command (skillId: …)`. Past that, `assistant_settings → list`
  gives the full set.
- **Not available:**
  - over the MCP (so this harness configures delegation but can't trigger
    it);
  - on a thread that started in Slack (the agent does the work itself);
  - on Free.

  Turbo and above have it.
- **Follow-up tools:**
  - `check_delegation` reads status and the result. The outcome is
    `completed`, `needs_input`, `cancelled`, `dismissed`, or `timeout`.
  - `respond_to_delegation` answers a task that paused on questions (up to
    3 rounds).
  - `cancel_delegation` stops a task. Work already done is not undone.
- **The user can see it.** Each handoff is tracked as an action assigned to
  the agent doing the work, and the delegated chat stays readable.
- **Changing another agent's skill is not a delegation.** Feedback on how an
  agent works becomes a targeted `manage_skills` edit of that agent's skill.
  That edit is allowed when the user owns the agent; the owner gets an in-app
  notice when someone else edits it. Never ask the other agent to "update
  yourself."
- **Reading across the user's own agents:**
  - **Pages** are checked against the user, not the agent, so an agent can
    read pages its owner's other agents created, without sharing them.
    Sharing (a `shareWithWorkspace` folder or `publishedForUserAt`) is only
    needed for teammates.
  - **Skill history:** `manage_skills → get_history` with `targetAssistantId`
    works on any agent the user owns, with no Admin role needed.
  - **Chats:** `get_thread_context` reads a chat the user owns, such as the
    delegated chat (`childThreadId` from `check_delegation`).
- **Notifications from a skill go only to its owner** (email or Slack DM) or
  to configured Slack channels (`slackNotificationChannels`). The one
  exception is a Slack DM to a colleague. The agent's owner picks colleagues
  in the skill editor's Slack settings, and both people need linked Slack
  accounts; it can't be set over a tool.

## The skill library

Two kinds of library skill exist:

1. **Your workspace library:** skills created with
   `targetScope: "workspace_library"`, as **Managed** (`deploymentMode:
   "SHARED"`; synced to every assigned agent; Admin/Owner only) or
   **Template** (`"TEMPLATE"`; each agent gets an independent fork; any paid
   user can create one). Admins and Owners push these to agents with
   `manage_skills → deploy` / `undeploy`. Over chat and the MCP, a Managed
   skill can't be deleted (that's the Skill Library in Day AI), and neither a
   skill's Private Data Access nor its Managed/Template type can be changed.
2. **Day AI's library templates:** code-defined skills every workspace sees
   in the Skill Library. They aren't editable source records and **can't be
   pushed with `manage_skills deploy`.** For a customised team version,
   create a workspace-library copy.

**Adding one skill to one agent** (a Day AI template or a workspace-library
skill) is `manage_skills → list_catalog` on that agent, then
`add_from_catalog` with `skillId` set to the catalog item's `id`, the same as **Add skill** in Day AI.
It works on agents the caller owns, or on any agent for an Admin/Owner;
Managed skills can only be added by an Admin/Owner. Templates become the
agent's own copy. It runs only when the user asks for it directly, never
from a scheduled or delegated run. To push a workspace-library skill to many
agents at once, use `deploy`.

**What's in Day AI's library** (every skill, its roles, minimum tier and
whether it runs on its own) is in [`SKILL_LIBRARY.md`](SKILL_LIBRARY.md),
verified against the product with a date on it. `list_catalog` on an agent
is the live answer and wins if they disagree. Retired templates (Actions,
Opportunities: Creation and Stage Movement) keep working where already added
but can't be added again; skills Day AI is still piloting internally aren't
offered to customers. Some templates are **admin-only** (CRM Setup for
HubSpot and Salesforce): only an Admin or Owner can add them. See
[`playbooks/deploy-library-skills.md`](playbooks/deploy-library-skills.md).

### Loops

The library's **Loops** section holds four skills (Discovery, Objection
Handling, Messaging, Competitive Positioning) that each keep one shared
enablement page current from the team's calls. What the harness relies on:

- Professional and up, offered in every workspace, added as the agent's own
  copy. Each runs weekly (one automated slot) and notifies its owner by
  email by default.
- They run with **Private Data Access off**, so they read only recordings
  and emails shared with the workspace; private calls never reach the shared
  page.
- **Finding the page:** an attached page first (the one whose attachment
  instruction starts "Enablement Loop page", or the only attached page);
  otherwise a page with the exact title in the workspace-shared folder the
  skill's settings name; otherwise the Loop creates the page and folder on
  its first run (with a 30-day backfill) and attaches the page to itself.
  An attached page that doesn't follow the Loop's template is adopted as it
  is: only missing sections are added. The folder and schedule are in the
  skill's settings; read them with `manage_skills → get` rather than
  assuming them.
- **What a run may change:** evidence bullets, new Emerging items, conflict
  flags quoting both sides, promotions once an item has evidence from 3 or
  more calls at 3 or more accounts, and core changes only with outcome
  evidence. It never replaces the page, deletes evidence or renumbers items,
  and changes at most 10 items a run. Every run that reads a call names it
  in the page's Changelog, which is how the next run skips it.
- Nothing stops two people running the same Loop on the same page; they
  would count the same calls twice. Check before adding one.

## Teams and the Admin console

How-to: [`playbooks/set-up-teams-in-the-admin-console.md`](playbooks/set-up-teams-in-the-admin-console.md).

- **The Admin console** is Day AI's in-product admin area (workspace menu or
  left navigation → **Admin**). It's in beta for a limited set of workspaces,
  and only workspace Admins and Owners (members who can manage people) can
  open it.
- **A team** is a group of members with the skills everyone on it should
  have and the Agent Templates its new people start with an agent from. A
  template has no skills of its own; the team's skills go on the agent made
  from it, and nobody gets a second agent from a template they already have
  one from.
- **Changes, then Deploy.** Adding someone to a team, giving a missing team
  skill, or giving a template's agent stages the agent changes in the
  console's **Changes**; nothing reaches agents until an admin presses
  **Deploy**. Deploy can create agents, which are billed per agent at their
  tier. Deploys are listed on **Activity**.
- **Over the Day AI MCP:** teams can be read (`read_workspace_teams`,
  pending) but not created or changed. `manage_skills deploy` / `undeploy`
  over the MCP apply right away and skip Changes; in a console workspace the
  result links the deploy.
- **In the app:** with the console open, an Admin can ask the agent (the
  **Ask about your workspace…** box) to create a team, add people, skills and
  Agent Templates, and give missing skills. Team edits save right away; agent
  changes go to Changes. Not available over the MCP, Slack or email.

## The Day AI MCP surface (what this harness can and can't do)

Available through `https://day.ai/api/mcp` to any active workspace member,
authorized with one of the workspace's agents selected. The exact set depends
on the authorizing agent's tier, and each tool still checks the caller's
role: the Admin tools below need Admin or Owner for anything beyond the
caller's own agents (CLAUDE.md, "The three operator states").

- **Admin:**
  - `assistant_settings` (read / update / list / list_versions /
    restore_version: agent instructions keep versions, and a restore saves
    a new one guarded by `expectedCurrentVersion`)
  - `manage_skills` (list, get, create, update, delete, reset_prompt,
    get_history, list_versions, get_version, deploy, undeploy, list_catalog,
    add_from_catalog). `targetAssistantId` acts on another agent when the
    caller owns it or is an Admin/Owner. `targetScope` applies only to `list`
    and `create`; act on an existing library skill by its `skillId` alone.
  - `manage_workspace_members` (list_configuration, invite_member,
    resend_invite, revoke_invite, update_invite_role, **update_member_role**,
    **remove_member**, enable/disable_auto_invite (Owner only),
    list_suggested_invites,
    navigate_to_billing)
  - `manage_workspace_instructions` (list_configuration, update; **7500
    characters**)
  - `read_workspace_teams` (list_teams, get_team; read-only). **Pending:**
    being added to the Day AI MCP; use it only if it's in the connected tool
    list. Listed only for Admins and Owners in a workspace with the Admin
    console. See "Teams and the Admin console" below.
- **Content:** `create_page`, `update_page`, `read_page`, `search_page`,
  `create_or_update_folder`, `read_folder`, `move_to_folder`,
  `get_share_url`, `create_chart` (a static chart for a page).
- **Dashboards:** `create_visualization`, `create_table_widget`,
  `save_query`, `add_to_dashboard`, `arrange_dashboard`,
  `edit_visualization`, `share_visualizations`, `archive_visualization`,
  `migrate_dashboard_widgets`, `read_dashboard`.
- **Records, to-dos, comments, meetings, sharing:** see the section above.
- **Schema and data:** `read_crm_schema`, `create_or_update_pipeline_stage`
  (create or update a pipeline with its stages, or a stage; call
  `read_crm_schema` first and confirm the stage list with the operator),
  `create_or_update_custom_property`,
  `backfill_custom_property`, `search_objects`, `analyze_pipeline_metrics`,
  `create_view`, `create_or_update_list`, the import tools.
- **Campaigns:** see above.
- **Help:** `day_ai_help` answers a Day AI usage question. It is slow by
  design and meant for genuine questions: answer from this file and
  `docs/playbooks/` first, and ask it only for a gap, one real question per
  call, never in parallel or preemptively.

**What the public MCP can't do** (so the harness must route to a human in
Day AI):

- **Create or change a team** (its people, skills or Agent Templates), or
  press Deploy on the Admin console's Changes. Teams are built in the Admin
  console: [`playbooks/set-up-teams-in-the-admin-console.md`](playbooks/set-up-teams-in-the-admin-console.md).
- **Create an agent.** This is UI-only and billing-gated. Its tier can't be
  changed over the MCP either.
- **Connect or disconnect connectors.** Over the MCP, `manage_connectors`
  can only `list`: it reads and refreshes the authorizing user's own
  connections. Connecting and disconnecting happen in Day AI chat or the UI.
- **Change workspace rules.** Over the MCP, `manage_workspace_rules` can
  only `list` and `inspect`. Drafting, previewing, enabling, and changing
  rules happen in a live Day AI chat, by an Owner or Admin (a Member only
  for email-draft rules narrowed to their own drafts).
- **Delete a pipeline or stage.** Creating and changing them is on the MCP
  (see Schema and data above); deleting one happens in Day AI.
- **Delete records** (people, organizations, opportunities, drafts). Record
  deletes aren't on the MCP; don't plan a cleanup around them.
- **Delegate work between agents.** `delegate_to_agent` runs only inside
  Day AI (chat and skill runs).
- **Email customers directly.** Skills deliver to their owner;
  `send_notification_mcp` notifies the authorizing user (email or Slack DM)
  or posts to a Slack channel.
- **Run guided campaign setup or approve drafts.** Guided setup is an
  in-app card flow, and drafts are approved in the review queue. (Launch
  is on the MCP: see Campaigns above.)

Some tools you may see referenced elsewhere (`get_pipeline_definition`, a
page-sharing audit, workspace-wide integration and connector inventories) belong to
Day AI's **staff-only** admin endpoint, not the customer MCP. Don't design
around them. To read a pipeline's stages, use `read_crm_schema` and
`search_objects` on `native_pipeline` / `native_stage`.
