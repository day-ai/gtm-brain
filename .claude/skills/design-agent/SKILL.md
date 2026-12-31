---
name: design-agent
description: >-
  Design one complete, deployment-ready Day AI agent for a person — its
  identity (name, title, description, and the operating brief in personalityNotes) and its 1–3 starter
  skills — built on a proven archetype (CRM Data Nerd, Coach, Relationship
  Radar, etc.) and grounded in the person's real role and the company's
  process. The companion to /write-skill (one skill) — this designs a whole
  human-shaped agent. Usage: /design-agent {person} [archetype or job-slice]
metadata:
  internal: true
---

# /design-agent

Design a complete agent — a human-shaped job description handed to AI. Where `/write-skill` crafts a single skill, this designs the *whole agent*: who it is, the slice of a real person's week it owns, its identity fields (which *are* its operating definition), and the starter skills that make it real on day one.

Use it after `/agent-audit` recommends an agent, or any time you want to stand up a specific agent well.

$ARGUMENTS

The first argument is the **person** the agent is for (a name/email from `workspace/PEOPLE.md`). The second is the **archetype or job-slice** (e.g. `coach`, `crm-data-nerd`, or a free-form "keeps our partnerships pipeline current"). If either is missing, ask — don't guess who it's for or what it does.

---

## Step 1 — Understand the person and the company's process

Spawn or use the **`data-analyst`** to gather grounding (or read it from a recent `/agent-audit` report):

- The person's real role and daily work, from `workspace/PEOPLE.md` and their activity in the graph (`search_objects`, a recent meeting via `get_meeting_recording_context`).
- The company's **process**, which the agent must be fluent in: the pipeline definition(s) and stage criteria, the sales methodology, any documented process. (Read them via `read_crm_schema` — it covers `native_pipeline` and `native_stage` — and `search_objects` with `includeRelationships` for a pipeline's stages; confirm the interpretation with the operator. Written stage entry/exit criteria may not exist as data anywhere — that part comes from the operator or the playbook docs.)
- What agents the person already has (`assistant_settings` list), so this one covers a *distinct* job slice and doesn't overlap. **Count them.** If the person will own 2+ agents once this one exists, the design has to say who coordinates them; see Step 2's *Team of agents* check.

A great agent is built on a real slice of this specific person's week — not a generic role template. Anchor on: what does this person do repeatedly, that an agent could own end-to-end?

## Step 2 — Choose and adapt the archetype

Start from the playbook in `.claude/agents/data-analyst.md` (Dimension 2), then tailor hard to the person and company:

- **CRM Data Nerd** — keeps opportunities, notes, and context objects correct and complete from what actually happened in conversations. Works on Day AI or alongside HubSpot/Salesforce.
- **Coach** — deep on every open opportunity; finds patterns, blockers, and what's working on other reps' deals; fluent in *this company's* process; preps before meetings, drafts unblock/follow-up emails.
- **Relationship Radar · Pipeline/Forecast Analyst · Follow-Up Drafter · Market & Account Watch · Playbook Editor · Campaign Operator · Prospector** — match to the role.
- **Chief of Staff** — the one agent a person with several agents talks to: it routes each ask to the agent that owns it, synthesizes one answer, and is the only agent that sends them scheduled messages. Light (2–3 agents: promote an existing agent, add a digest) or full (5+: a dedicated agent with Team Brief pages, a decision queue, and a health check). The skeleton and skills are in [`chief-of-staff.md`](chief-of-staff.md); when to use which, slot math, and platform limits are in `docs/playbooks/run-a-team-of-agents.md`.

**Pick the tier from the job, not the other way round.** Walk `docs/playbooks/choose-a-tier.md`: list what the agent must do, read off the floor (live dashboards → Professional; creating campaigns → Executive; prospecting or owning AI-populated properties → Super, annual-only), count slots (one per automated skill, two per campaign), and justify anything above the floor.

**Team of agents.** When the person owns (or will own) 2+ agents, check these before going further. Delegation only works between agents with the same owner, so count only the person's own agents:
- **Designing a Chief of Staff:** generate its routing table from the person's actual agents (`assistant_settings → list`, then `manage_skills → list` with `targetAssistantId` for each agent's skills and slash commands), following playbook Step 3. Never write the table from memory. For a light CoS, prefer promoting the agent they talk to most over adding a new agent.
- **Designing a specialist for someone who has a CoS (or should):** write the specialist contract (playbook Step 5) into its description. Its scheduled skills publish (to its Team Brief page when the CoS is full) instead of messaging the person. Then flag that the CoS's routing table needs a new row; that change is part of this rollout.
- **2+ agents, no coordinator:** say so in the spec's **Notes** and recommend the light CoS (`docs/playbooks/run-a-team-of-agents.md`). Part of what a new agent costs is one more agent messaging the person.

The archetype is the skeleton. The flesh — the company, the person, the pipeline names, the real accounts — is what makes the agent worth having.

Reference material the skills rely on (pipeline definitions, field maps) lives in attached Pages, not the prompt (`/write-skill`, "Reference material lives in Pages").

**Check the flywheel.** If the agent preps meetings (a Coach especially), look for the living guide pages its prep should read — workspace-shared Pages like a discovery guide (`search_objects`, then `read_page`; the pattern is in `.claude/agents/data-analyst.md`). If a guide exists, the prep skill **attaches** it (`attachmentChanges`) and names it in the prompt. If none exists, or nothing keeps it current, say so in the spec's **Notes**: the operator likely wants a loop on that guide next (`/build-loop`, which prefers a Skill Library Loop), or the guide goes stale.

## Step 3 — Write the identity (this is the agent's definition)

The identity fields are the agent's operating brief, the brief in `personalityNotes` especially: it's the equivalent of an `.md` agent definition (see `docs/INSTRUCTION_ARCHITECTURE.md`). Write them all to a high bar:

- **First / last name** — a real, human name the person will be glad to work with. Not "Assistant."
- **Title** — the job slice as a real title: "Deal Coach," "Pipeline Data Steward," "Partnerships Watch."
- **Operating brief (`personalityNotes`)**: the heart of it. A genuine operating brief: who the agent is, who it works for, what the company does, the slice it owns, how it should behave and communicate, what "great" looks like for it. Specific enough that you could hand it to a new hire. This is where most agents are won or lost. It's applied with `personalityNotesMode: "replace"` after reading the current notes, because the default appends.
- **Description**: one or two sentences naming the job slice. Other agents see it in the roster, so keep it short.
- **DISC / personality + default language** — matched to the person and the company's culture.

## Step 4 — Design the starter skills

1–3 skills that make the agent real on day one. First check the Skill Library for the person's role (`docs/SKILL_LIBRARY.md`, then `manage_skills → list_catalog` on their agent): if Meeting Prep, Deal Follow-Up, Pipeline Review, a Loop, or another library skill already does a starter skill's job, specify it instead of a new prompt (`docs/playbooks/deploy-library-skills.md`). Read `.claude/skills/write-skill/SKILL.md` and write each custom prompt to that bar. Favor **push-mode** skills (scheduled or event-triggered, delivered to Slack/email) — an agent whose skills only run when asked isn't automation. For each skill: name, slash command, trigger (with cadence/event + timezone), channel, and the full prompt. Respect the target agent's **tier budget** for automated skills — propose the highest-value one or two, not a pile of thin ones.

## Step 5 — Write the spec

Save a deployment-ready spec to `rollouts/<YYYY-MM-DD>-<person>-<archetype>/AGENT.md`:

```markdown
# Agent Spec — {Agent name} for {Person} ({their role}) at {Company}

**Archetype:** {Coach | CRM Data Nerd | …}   **Owner:** {person email}   **Tier needed:** {Turbo | Professional | Executive | Super} — {the gate or slot count that sets the floor}

## Value vs. cost
- **Value:** {the job slice this agent delegates and the work product it produces proactively — the concrete reason it's worth running}
- **Cost:** {a new agent for {Person} at {tier}, or a tier change on an existing agent; {N} automated skills (+2 per campaign) against the tier's slots; why not the tier below — priced per CLAUDE.md's pricing rules: workspace billing when connected, https://day.ai/pricing otherwise, never from memory; Super is annual-only}
- **The case:** {one line — why the value clearly clears the cost. If it doesn't, this agent shouldn't be designed; say so and stop.}

## Identity
- **First / last name:** {…}
- **Title:** {…}
- **Description (short job line):** {…}
- **Operating brief (`personalityNotes`, applied with `personalityNotesMode: "replace"`):**
  > {the full brief, ready to paste into assistant_settings}
- **DISC / personality:** {…}   **Default language:** {…}

## Routing table  *(Chief of Staff only: generated {date} from assistant_settings list + manage_skills list)*
| Domain | Agent | Route here when… | Skills to target |
|--------|-------|------------------|------------------|
| {…} | {…} | {…} | /{slash}, … |

## Starter skills
### {Skill name}  ·  /{slash}  ·  {SCHEDULE 0 8 * * 1-5 America/New_York | EVENT … | NEITHER}  ·  {Slack #… | email}
**Attachments:** {each page or folder the prompt reads, with its one-line instruction | none}
```
{full prompt, ready for manage_skills create}
```
{repeat for each skill}

## Notes
- {what this agent does NOT do — the boundary with the person's other agents}
- {team of agents: who coordinates this person's agents (CoS name, light or full), and the routing-table row this agent adds; or "single agent, no CoS"}
- {further reading: the one Day AI guide that matches this agent's job, from `docs/GUIDES.md` (e.g. keep-pipeline-accurate for a CRM Data Nerd, ai-meeting-prep for a Coach), linked, never pasted}
- {process assumptions to confirm with the operator; data the skills depend on}
```

## Step 6 — Hand off

```markdown
## Agent designed — {Agent name} for {Person}

Spec saved to rollouts/{date}-{person}-{archetype}/AGENT.md

### Next
- Review the description and skill prompts above — this is what {Person} will be working with daily.
- `/implement {person}` → deploy on approval: the operator creates the agent in the Day AI UI from this
  spec's creation card (Settings → Workspace → Agents → New agent; Admin/Owner), then the implementor
  applies identity + skills. Costs one agent at {tier}, which supports {N} automated skills (see **Value
  vs. cost** above); the implementor surfaces billing (`navigate_to_billing`) before the create so the
  cost is never a surprise.
```

---

## Notes

- **Design only — no writes.** `/implement` deploys on approval — but the agent itself is created manually in the Day AI UI (Settings → Workspace → Agents → New agent; Admin/Owner), following this spec's creation card. The implementor pauses there, verifies the agent exists (`assistant_settings → list`), then applies identity and skills. Agents cannot be created via MCP.
- **One agent = one coherent job slice.** If the job-slice is really two jobs, design two agents — that's the ≥2-agents thesis in action.
- **The operating brief carries the agent.** Spend your effort there. A strong brief with two decent skills beats a blank identity with five skills.
- Ground the Coach in the company's actual process. A coach that doesn't know your stages and methodology is a generic motivational poster.
