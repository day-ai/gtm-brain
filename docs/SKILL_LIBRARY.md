# The Day AI Skill Library

> Every skill a workspace can add from Day AI's Skill Library, in one line
> each: what it does, who it's for, the lowest tier that offers it, and
> whether it runs on its own. **Check here before proposing a custom skill**:
> a Day AI–maintained skill that does the job beats a custom one that drifts.
>
> **Verified on 2026-12-23** against the product's skill definitions. The
> library changes. **The live catalog wins**: `manage_skills → list_catalog`
> with `targetAssistantId` lists exactly what that agent can add, at its tier,
> with any slash-command conflict. If it and this page disagree, trust it and
> update this page.

How to add one, and when to write a team version instead:
[`playbooks/deploy-library-skills.md`](playbooks/deploy-library-skills.md).
Library mechanics (Managed vs. Template, slots, `add_from_catalog`):
[`PRODUCT_FACTS.md`](PRODUCT_FACTS.md#the-skill-library).

## How to read the tables

- **Roles** are the Skill Library's role filter: **AE** (Sales), **SDR**
  (SDR/BDR), **CS** (Customer Success), **RevOps** (RevOps/Admin),
  **Marketing**, **Leadership**, **Enablement**, **Product**, and
  **Everyone**. A skill listed under a role is a starting point for that
  person, not a limit.
- **Tier** is the lowest agent tier that offers it (Turbo < Professional <
  Executive < Super). A skill offered at a tier is offered at every tier
  above it.
- **Runs** is how it fires once added. **Asked** means it runs when the
  person asks (by slash command or in chat) and uses no automated slot.
  **Weekly**, **Weekdays** and **On event** run on their own and take **one
  automated slot** on that agent while enabled. You can change a copy's
  schedule after adding it. The times here are the defaults as written,
  with no timezone named; check the copy's schedule after adding it and set
  the timezone the owner works in.
- Every skill below is added as the agent's own editable copy (a Template).

## Loops

Each Loop keeps one shared enablement page current from the team's calls,
every week, and its skills' readers get the improvements on their next run.
**One owner runs each Loop**: two people running the same one count the same
calls twice. All four need Professional, run weekly (one slot each), read
only recordings shared with the workspace, and create their page on the
first run unless one is attached. To build one, use **`/build-loop`**.

| Skill | Slash | Roles | Runs | What it accomplishes |
|---|---|---|---|---|
| Enablement Loop: Discovery | `/loop-discovery` | Enablement, Leadership | Weekly, Mon 07:00 | Reads the team's first calls and updates a shared Discovery Playbook: which questions uncover pain and next steps, which fall flat, what's emerging |
| Enablement Loop: Objection Handling | `/loop-objections` | Enablement, Leadership | Weekly, Tue 07:00 | Finds the objections buyers raised on calls and deal emails, scores how reps answered, and keeps the responses that work on a shared page |
| Enablement Loop: Messaging | `/loop-messaging` | Enablement, Leadership, Product, Marketing | Weekly, Wed 07:00 | Finds the product, persona and industry messages that land or fall flat on calls and first emails, and updates a shared Messaging page |
| Enablement Loop: Competitive Positioning | `/loop-competitive` | Enablement, Leadership, Product, Marketing | Weekly, Thu 07:00 | Finds the competitors buyers mention, spots new ones, and keeps a shared page of how to win against each |

## Prepare and run deals

| Skill | Slash | Roles | Tier | Runs | What it accomplishes |
|---|---|---|---|---|---|
| Meeting Prep | `/meeting-prep` | AE, SDR, CS | Turbo | Asked | A one-page plan for an upcoming external meeting, shaped by the deal's stage |
| Deal Brief | `/deal-brief` | AE, Leadership | Turbo | Asked | The story of a deal or account so far: where it stands, the risks, what the customer wants |
| Deal Follow-Up | `/deal-follow-up` | AE | Turbo | Asked | One email for a named deal, aimed at its biggest open question, for review |
| Deal Scouting | `/deal-scouting` | AE, SDR | Turbo | On event (deal created) | A scouting note on each new deal you own: fit, three comparable past deals, who to talk to |
| Buying Group | `/buying-group` | AE, SDR | Executive | Asked | The best way into a named account plus two or three more people to bring in, with evidence |
| What We Heard | `/what-we-heard` | AE, CS, Product | Turbo | Asked | A summary for the customer of what they said they need, in their words, to confirm before you propose |
| Proof Points | `/proof-points` | Marketing, AE, Product | Turbo | Asked | Quantified customer results and quotes from recent calls and email, graded by strength, on one private page |
| Post-Sales Handoff | `/handoff` | AE, CS | Turbo | Asked | The handoff page for a won deal: why they bought, every promise made, stakeholders, risks, the first 30 days |
| Pipeline Review | `/pipeline-review` | AE, Leadership | Turbo | Weekly, Mon 08:00 | The three open deals to act on this week, with one concrete play each |
| Deal Coaching | `/deal_coaching` | AE, Leadership | Professional | Weekly, Mon 09:00 | Audits active pipeline for risk (silence, stalls, single-threading), with unfulfilled commitments |
| Call Coaching | `/call_coaching` | AE, SDR, Enablement | Professional | On event (call recorded) | Scores each external call on agenda, discovery, next steps and listening |
| Objection Tracker | `/objection-tracker` | AE, SDR, CS | Professional | Weekdays 08:00 | Logs the objections raised in your meetings and deal emails to a private weekly page, with a short highlight |

## Follow up and keep in touch

| Skill | Slash | Roles | Tier | Runs | What it accomplishes |
|---|---|---|---|---|---|
| Follow-Up Sweep | `/follow-up-sweep` | AE, SDR, CS | Turbo | Asked | Finds sent emails that never got a reply and suggests a nudge for each one still worth chasing |
| End-of-Day Follow-Up Email Drafts | `/eod_followup_drafts` | AE, SDR, CS | Professional | Weekdays 17:00 | Ready-to-send follow-up drafts for each of today's external calls that needs one |
| Account News | `/account-news` | AE, SDR, CS | Turbo | Asked | News at accounts you already work (funding, leadership changes, launches) as a real reason to reach out |
| Phone Capture | `/phone-capture` | AE, SDR | Turbo | On event (email received) | Adds a phone number from someone's email signature to their contact when the field is empty |

## Customers

| Skill | Slash | Roles | Tier | Runs | What it accomplishes |
|---|---|---|---|---|---|
| Customer Health | `/customer-health` | CS, Leadership | Turbo | Asked | Sorts customers into at risk, healthy and ready to grow, with one evidenced reason each |
| Save Plan | `/save-plan` | CS | Turbo | Asked | A plan to win back one at-risk customer: champion engagement, what changed, next steps |

## Find new accounts

| Skill | Slash | Roles | Tier | Runs | What it accomplishes |
|---|---|---|---|---|---|
| Hot Accounts | `/hotaccounts` | SDR, Marketing | Executive | Weekly, Mon 09:00 | Net-new accounts that fit your ICP and show buying signals, checked against your CRM and ranked |
| Enrich a List | `/enrich-list` | SDR, Marketing, RevOps | Executive | Asked | Fills in titles, emails and company context for a list, citing a source for every field |

## Team insight and leadership

| Skill | Slash | Roles | Tier | Runs | What it accomplishes |
|---|---|---|---|---|---|
| GTM Call Insights | `/gtm-call-insights` | Leadership, Enablement, Product | Professional | Weekly, Mon 08:00 | A weekly read of the team's sales calls for whoever owns the sales approach: what works, where reps differ, what to change. A report, not a loop: it changes no page |
| Pipeline Dashboard | `/pipeline-dashboard` | Leadership, RevOps, AE | Professional | Asked | A private page of live pipeline charts that update each time it's opened |
| Anonymize for Sharing | `/anonymize` | Marketing, CS, Enablement | Professional | Asked | A shareable version of a customer document with every identifying detail removed and listed |

## Keep the record clean (RevOps)

| Skill | Slash | Roles | Tier | Runs | What it accomplishes |
|---|---|---|---|---|---|
| CRM Cleanup | `/crm-cleanup` | RevOps | Professional | Asked | Finds duplicates, missing organization links and formatting errors, and applies only approved fixes |
| Record Check | `/record-check` | AE, RevOps | Professional | Asked | Finds deals whose close date, amount or stage disagree with calls and email, and fixes on approval |
| CRM Setup: HubSpot | `/crm-setup-hubspot` | RevOps (**admins only**) | Professional | Asked | Sets agents up to use HubSpot: where data lives, what agents may update, a guide page per object |
| CRM Setup: Salesforce | `/crm-setup-salesforce` | RevOps (**admins only**) | Professional | Asked | The same for Salesforce |

## For everyone

| Skill | Slash | Roles | Tier | Runs | What it accomplishes |
|---|---|---|---|---|---|
| Surprise Me | `/surprise-me` | Everyone | Turbo | Weekdays 09:00 | The one thing you probably don't know yet from your customer memory, verified, never repeated |
| Skill Finder | `/skill-finder` | Everyone | Professional | Asked | Suggests new skills from your recent activity and open work |

33 skills. Admin-only means a workspace Admin or Owner adds it; others see it
locked.

## Not in this list

- Retired library skills (Actions, Opportunities: Creation and Stage Movement)
  keep working where they're already added but can't be added again.
- Skills Day AI is still piloting in its own workspace aren't offered to
  customers, so don't recommend them.
- Every agent also has built-in skills (the daily briefing, prospecting and
  the like) that aren't added from the library. `manage_skills → list` shows
  what an agent already has.
- Your own **workspace library** (Managed and Template skills your team
  wrote) shows up in `list_catalog` next to these.

## Using this page

- **Recommending skills for a person** (`/design-agent`, `/agent-audit`,
  `/implement`): start from their role here, then confirm with
  `list_catalog` on their agent. Count the automated ones against the
  agent's slots before proposing.
- **Writing a custom skill** (`/write-skill`): first check whether one of
  these does the job. Write a custom one only when the team's own process
  or language must shape it, and say which library skill it replaces or
  complements.
- **Building a loop** (`/build-loop`): the Loops above come first.
