# Playbook: deploy library skills

> Before writing a custom skill, check whether the library already has it.
> Library facts are in
> [`../PRODUCT_FACTS.md`](../PRODUCT_FACTS.md#the-skill-library).

## Step 1: Inventory what exists

- **Workspace library:** `manage_skills → list` with `targetScope:
  "workspace_library"`. These are your Managed and Template skills, with
  their current assignments (`get` → `assignedAssistantIds`).
- **Day AI's Skill Library:** every skill a workspace can add, with its
  roles, tier, and whether it runs on its own, is in
  [`../SKILL_LIBRARY.md`](../SKILL_LIBRARY.md), Loops included. Start from
  the person's role there. They're maintained by Day AI and already written
  to handle a half-set-up workspace.
- **Per agent:** `manage_skills → list_catalog` with `targetAssistantId`:
  everything that agent can add (Day AI templates offered to its tier, plus
  workspace-library skills), with whether it's already added and any slash
  command conflict. Day AI won't add a template whose slash command the agent
  already uses.

## Step 2: Decide per capability

| Situation | Use |
|-----------|-----|
| A Day AI template does the job as written | **The template.** `manage_skills → add_from_catalog` with the catalog id from `list_catalog`, once per agent, when the operator asks for it. Works on agents the operator owns, or any agent for an Admin/Owner. `deploy` doesn't take Day AI templates. |
| The team needs the template's job, tailored to its process, identically for everyone | A **Managed** workspace-library skill (`deploymentMode: "SHARED"`), written to the `/write-skill` bar, then `manage_skills → deploy` to the listed agents. Edits to the source sync to every copy. |
| Each person should start from a shared skill and make it their own | A **Template** workspace-library skill (`"TEMPLATE"`), then `deploy`. Each agent gets a fork; later source edits affect only new forks. |
| It must be tailored to one person | A per-agent skill (`targetScope: "agent"`). |

**When the skill should follow a team** (every AE, every CSM, including
next quarter's hires) and the workspace has the Admin console, make it a
team skill in the console instead of a `deploy` list: the console shows who
on the team is missing it and gives it to new members too. The MCP can read
teams but not change them, so that part is the operator's, in the console:
[`set-up-teams-in-the-admin-console.md`](set-up-teams-in-the-admin-console.md).
Use one path per skill and group of people, not both.

Prefer the template when it's honestly good enough. A Day AI–maintained skill
that runs well beats a custom one that drifts. Write a custom skill when the
company's own process or language must shape the job; put its shared facts in
attached Pages.

## Step 3: Budget the slots

Every **automated** library skill (template or workspace) uses a slot on
each agent it lands on, checked against that agent's tier. `deploy` returns a
per-agent result (`deployed` / `already_deployed` / `failed`). A slot or
tier failure on one agent doesn't stop the others. Read every result and
report the failures.

Minimum tiers matter here: each skill's is in
[`../SKILL_LIBRARY.md`](../SKILL_LIBRARY.md). Several need Professional, and
Buying Group, Enrich a List and Hot Accounts need Executive.

## Step 4: Preview, deploy, verify

- **Preview:** the skill (or template name), the mode (Managed or Template),
  the target agents, the trigger and channel, and the slot impact per agent.
  Deploy is Admin/Owner only and additive. Agents not listed are never
  touched; confirm the list.
- **For Day AI templates,** the preview lists which template goes on which
  agent, with the schedule and channel it should run on. On approval, call
  `add_from_catalog` once per agent. An agent that already has it returns
  `added: false` and nothing changes. Adding a Managed library skill this
  way is Admin/Owner only.
- **Over the MCP, `deploy` applies right away.** It doesn't go through the
  Admin console's **Changes**; in a workspace with the console, the result
  links the recorded deploy. Give that link to the operator.
- **Verify** from the agent's skill list afterwards, and from `get_history`
  once it has had time to fire. "Deployed" isn't "delivering."

## Loops

The library's **Loops** (Discovery, Objection Handling, Messaging,
Competitive Positioning) each keep one shared enablement page current from
the team's calls. They follow the steps above with three differences, and
`/build-loop` walks them:

- **One owner per Loop.** Add it to the page owner's agent only. Before
  adding, check that nobody already runs it: two copies count the same calls
  twice.
- **Attach the team's page before the first run** (`manage_skills → update`,
  `attachmentChanges` upsert, instruction `Enablement Loop page: the page
  this loop maintains.`). The Loop adopts an attached page; without one it
  creates its own, and the team ends up with two.
- **Close the loop.** Attach the same page to the skills that should use it
  (the reps' meeting prep and coaching), or nothing reads what it learns.

## Guides

For teams new to library skills, link [Deploy a Claude Skill to Every Rep](https://day.ai/guides/deploy-a-claude-skill-to-your-team) (Managed vs Template, picking agents). For checking skills before a wider rollout, link [Evaluate GTM AI Agents Before Rollout](https://day.ai/guides/grade-your-ai-agent-setup).

## Maintaining it

- Edit Managed skills at the **source** (the library record), never the
  instance. Instances inherit attachments and prompt from the source.
- A Template's later changes, attachments included, don't reach copies
  already made. Attach the page to each existing copy as well.
- Use `promptEdits` with `basedOnPromptVersion` for changes, and
  `list_versions` / `get_version` to see or restore history.
- Before undeploying, read `assignedAssistantIds`. Undeploying a Template
  removes only the deployment entry; existing forks stay with their owners.
