# The Instruction Architecture

Day AI composes instructions in four layers. Every rule your discovery surfaces belongs in exactly one of them, and most do-it-yourself setups fail here first: task instructions bloat the workspace layer, universal guardrails get buried in one skill and skip the other twelve. This doc is the sorting guide. `/discover` applies it at Gate 5; you should understand it before touching anything.

The layers **compose**; lower layers don't override higher ones, they add scope.

```
Workspace instruction     one record, every agent inherits it, everywhere
   └─ Agent               identity, personality, tier
        └─ Skill          the task prompt, on a trigger
             └─ Prompt    the chat message or slash command itself
```

## Layer 1: The workspace instruction

One editable record for the whole workspace. Every agent inherits it in everything it does, and it is most load-bearing in **chat**, where no skill prompt scopes the work.

- **What belongs here:** company terminology ("our stages are X → Y → Z"), universal guardrails ("never email customers directly"), the top 1-3 business priorities, norms for handing work to a human.
- **What doesn't:** anything task-shaped. Work that runs on a schedule or produces a deliverable is a skill.
- **The contract:** 7500-character platform cap, Owner/Admin-only writes, and `update` **replaces the entire text**. Always read the current text, merge, and write back the whole result. Write to a ~3000-character working budget, well under the cap: every agent carries this text on every turn, so only rules that genuinely apply everywhere, always.
- Pre-signup, the draft lives at `rollouts/preflight/WORKSPACE_INSTRUCTION.md`, written to that budget.

## Layer 2: The agent

An agent's **identity is its definition**, and two `assistant_settings` fields carry it into the agent's prompt:

- **`personalityNotes`** is rendered as rules the agent must follow in all its work, and it's the platform's home for the agent's core instructions (an agent created from a template keeps its whole role definition there). The operating brief goes here: who the agent is, who it works for, the slice it owns, how it behaves. Notes **append by default**, so to rewrite the brief, `read` the agent first, then `update` with `personalityNotesMode: "replace"` and the complete new text.
- **`description`** is rendered as the agent's backstory and is the job line other agents see in the agent roster, so keep it to a sentence or two.

Where this repo says an agent's description carries its brief, a routing table, or a specialist contract, that text goes in `personalityNotes`. A blank or generic identity is an unconfigured agent. Beyond identity: personality settings (DISC profile, default language) and the **tier** (Turbo, Professional, Executive, Super), which gates which tools the agent can use — dashboards, campaigns, external search, prospecting, AI-populated properties — and how many automated skills it can run. The gates and slot counts are in `docs/PRODUCT_FACTS.md`; choosing one is `docs/playbooks/choose-a-tier.md`. Day AI bills per agent at its tier; human members are free. Via the MCP, identity and personality (`assistant_settings`) are the whole configurable agent surface; behavior beyond that lives in the agent's skills.

- **Personal vs managed:** every agent belongs to a member. Personal agents are configured by their owner; managed agents are deployed and maintained by an Admin/Owner (from templates or by hand) for teammates. Fleet design decides which is which per person.
- **Delegation:** an agent can hand work to another agent **owned by the same user** (never a teammate's), only from a top-level run (a chat or a skill run, not a delegated task), and not from a thread that started in Slack. Wire it explicitly in the fleet design; delegation changes what each agent's skills need to cover. A person with 2+ agents gets one coordinating agent, a Chief of Staff, whose description carries the routing table: `docs/playbooks/run-a-team-of-agents.md`.
- **The one thing you can't automate:** creating an agent happens in the Day AI UI — **Settings → Workspace → Agents**, Admin/Owner only — via **New agent** or a member row's **Add agent**. It adds a paid assistant to the bill: an Owner completes the create directly (billing impact shown in the wizard); an Admin's create becomes an authorization request an Owner approves under Billing. Everything after creation (identity, skills) applies via MCP. Pre-signup fleet designs ship a creation card per agent with these steps written out, so the person creating can run them without the harness; the card also has them skip (or deliberately configure) the wizard's Morning Briefing setup step, since the real skills come from the payload.

## Layer 3: The skill

A skill is a prompt with a trigger. Three trigger types:

- **SCHEDULE:** cron + timezone; the cron is local to that timezone. The platform accepts exactly four shapes, minutes aligned to :00/:15/:30/:45: daily, weekdays, weekly, and every 4 hours (Executive and Super only). Morning briefings, weekly syntheses.
- **EVENT:** a closed list of six selectable events: meeting recording summary ready (fires only for meetings the skill's *owner* recorded; Gate 1's call-capture posture decides who that is), email summary ready (only the owner's own mail; promotional and automated mail never triggers), Slack summary ready, Zapier object upserted, opportunity created, and opportunity stage changed (optionally narrowed to specific stages). A new skill takes one event; a second event means a second skill. Notes no longer trigger skills, and there is no contact-created or pre-meeting event. (The platform has other internal events, such as import completions and campaign status checks, that skills can't select.)
- **On-demand:** no trigger; invoked by its slash command in chat.

Skills with a SCHEDULE or EVENT trigger are **automated skills** and consume the *target agent's* tier slots (Turbo 2, Professional 5, Executive and Super 10; each campaign the agent works takes two more); budget them during fleet design, not at deploy time. Set the delivery channel explicitly — a skill with no notification target runs and delivers nowhere — and **route to Slack deliberately**, because a briefing in an unread inbox trains people to ignore their agent. Scope is per-agent or workspace library; a team-wide capability is one Managed library skill (API encoding: `deploymentMode: "SHARED"`), not N per-agent copies — and before writing either, check Day AI's own library templates (`docs/playbooks/deploy-library-skills.md`).

The craft bar for the prompt itself lives in `.claude/skills/write-skill/SKILL.md`. Skills bind to shared Pages and Folders by **attachment** (up to 10 per skill, read live at run time) and never paste their content; that's what makes the living-guide flywheel work. A skill can also **include** up to 5 other skills on the same agent, so a shared voice or procedure lives in one place instead of being copied.

## Layer 4: The prompt

The chat message or slash command. It inherits everything above it. If you find yourself pasting the same context into chat repeatedly, that context belongs in a higher layer.

## The sorting test

For every rule discovery surfaces, ask: **who needs this, and when?**

| Answer | Layer |
|--------|-------|
| Everyone, always, everywhere | Workspace instruction (if it fits the cap's bar) |
| One agent, in everything it does | Agent identity or per-tool/per-event instruction |
| One recurring task | Skill prompt |
| Just this once | The chat prompt |

Similar lines appearing across several skills is normal, not a smell; the workspace instruction is not a home for shared task boilerplate.
