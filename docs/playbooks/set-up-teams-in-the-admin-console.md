# Playbook: set up teams in the Admin console

> A **team** in Day AI is a group of workspace members with the skills
> everyone on it should have and the Agent Templates its new people start
> with an agent from. Teams are created and changed in Day AI's **Admin
> console**, in the product. Nothing here refers to Day AI's own internal
> admin tools: an operator never needs them.

Use teams when a skill or an agent setup should follow a *group of people*
(every AE, every CSM) rather than a hand-picked list of agents: the console
shows who on the team is missing what, and stages the fix for a person to
deploy.

## Who can use it

- **The workspace must have the Admin console.** It's in beta for a limited
  set of workspaces. If nobody in the workspace sees it, the team doesn't have
  it yet; plan with per-agent deploys
  ([`deploy-library-skills.md`](deploy-library-skills.md)) and don't promise
  teams.
- **Only workspace Admins and Owners** (members who can manage the
  workspace's people) see it and can use it.
- **Open it** from the workspace menu (the item **Admin**, right after
  **Workspace settings**) or the **Admin** entry in the left navigation.

The console's left rail has four pages: **Organization**, **Skill library**,
**Changes** and **Activity**.

## What the Day AI MCP can and can't do

The harness works through the Day AI MCP. For teams, that splits the work:

| Through the Day AI MCP (the harness) | Only in the Admin console (or the in-app agent, below) |
|---|---|
| **Read teams** with `read_workspace_teams`: every team with how many skills and Agent Templates it has (`list_teams`), and one team's members and their agents, its skills and who is missing each, and its Agent Templates and who has an agent from each (`get_team`). *Pending: see the note below.* | Create a team, rename it, delete it |
| Members and roles: `manage_workspace_members` (invite, change role, remove) | Add people to a team or take them off |
| Deploy and undeploy workspace-library skills to people's agents: `manage_skills → deploy` / `undeploy`. Over the MCP these **apply right away**; they don't go through **Changes**. In a workspace with the console, the result carries a link to the deploy (on **Activity**); give it to the operator. | Choose a team's skills and Agent Templates |
| | Review **Changes** and press **Deploy** |

**The Day AI MCP can't create or edit teams.** When the plan needs a team,
the harness writes down what the team should be (name, people, skills,
Agent Templates) and the operator builds it in the console, using the steps
below. Then the harness reads it back to verify.

> **Pending:** `read_workspace_teams` is being added to the Day AI MCP and may
> not be in your connected tool list yet. Check the tool list: if it isn't
> there, teams can't be read over the MCP either, so ask the operator to
> check the team in the console (Step 5) and report what it shows. The tool
> is listed only for Admins and Owners in a workspace with the Admin console;
> for anyone else it doesn't exist.

## Step 1: Create the team

1. **Organization** → the **Teams** button opens the **Teams** board.
2. Click the dashed **New team** card (or drop people on it), type the name
   in **Name this team** and press Enter.
3. Optional: in the team's side panel, under **About**, add a one-line
   description ("What this team does, in a line").

To rename or delete a team later, use the team card's **⋯** menu (**Edit
team…**, **Delete team…**).

## Step 2: Add people

From the team card's **⋯** menu choose **Add people…** (or open the team and
use its **People** tab). Search with **Add by name or title**, pick people
and press **Add**. On the Teams board you can also drag people onto a card.

Adding someone doesn't change their agents yet. Day AI adds what they're
missing to **Changes**: an agent from each of the team's Agent Templates they
don't have, and the team's skills they lack. It all goes out only when an
admin presses **Deploy** (Step 4). A new agent is a new bill line (Day AI
bills per agent, at its tier), so check the team's Agent Templates and tiers
before adding people
([`choose-a-tier.md`](choose-a-tier.md)).

## Step 3: Choose the team's skills and Agent Templates

Open the team. Its card has three tabs: **People**, **Skills** and **Agent
Templates**.

- **Skills** (**Skills on** *team*): **Add skills**, search the Skill Library
  (**Search the skill library**), select and save. These are the skills
  everyone on the team should have, on one of their agents.
- **Agent Templates** (**New people start with**): **Pick agent templates**,
  search (**Search agent templates**) and save. **New agent template** makes
  one. A template sets up an agent; it has no skills of its own: the team's
  skills go on the agent made from it.

Nobody gets a second agent from a template they already have one from.

## Step 4: Review Changes and press Deploy

Whatever is waiting shows on every console page as **N changes** with a
**Review** button; the **Changes** page lists each one.

- Drop a change you don't want with **Undo this change** on its row.
- Press **Deploy N changes** (for example **Deploy 3 changes**). If the
  deploy deletes an agent, a checkbox asks you to confirm that first.
- Each deploy is recorded on **Activity**.

No agent, skill or schedule can press Deploy: it's always an admin's click.

## Step 5: Check coverage

On the team's **Skills** tab, each skill shows who has it, and a line like
**3 people are missing** with **Give**: giving adds those people's copies to
**Changes** ("It waits in Changes until you deploy"). The count's popover
splits people into **Has it**, **In Changes**, **Missing** and **Couldn't
check**. Agent Templates show who **Already has one**, who is **In Changes**,
and who has **No agent yet**.

When the read tool is in the connected tool list, the harness checks the same
coverage with `read_workspace_teams` → `get_team`: a person in a skill's
`missingPeople` or a template's `withoutPeople` still needs it.

## The alternative: ask the agent in the console

With the console open, an Admin can type at the bottom of the console
(**Ask about your workspace…**) and the agent does the same work in a chat
beside the console: create a team, add people, add skills and Agent
Templates, check who is missing what, and give missing skills. Team edits it
makes are saved right away; anything that changes people's agents is added to
**Changes** ("Added to Changes"), and still goes out only when an admin
presses **Deploy**. This works in the Day AI web app only, not over the Day
AI MCP, Slack or email.

## How the harness uses this

- **When a skill should follow a team** (every AE gets the same prep skill;
  new hires should get it too), recommend a team in the console over a
  one-off `manage_skills → deploy` list, if the workspace has the console. A
  deploy list covers today's people; a team also covers the next hire.
- **When it doesn't have the console**, or the skill is for a hand-picked few,
  use `manage_skills → deploy` ([`deploy-library-skills.md`](deploy-library-skills.md)).
- **Don't do both for the same skill and people.** A team give and an MCP
  deploy of the same skill to the same person aim at the same agent; pick one
  path per skill and record it in the rollout.
- **Preview it like any other change.** The operator's console steps are part
  of the approved change set: list the team, its people, its skills and Agent
  Templates, and the agents Deploy would create, with their cost.
- **Verify from the workspace, not the plan:** after the operator deploys,
  read the team back (`read_workspace_teams`, or the operator's report from
  the console), and confirm skills from each agent's `manage_skills → list`.
