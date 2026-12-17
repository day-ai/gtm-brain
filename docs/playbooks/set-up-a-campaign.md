# Playbook: set up a campaign

> Campaigns are generally available. The capability and its gates are in
> [`../PRODUCT_FACTS.md`](../PRODUCT_FACTS.md#campaigns-generally-available).
> This playbook is how the brain plans one so that launch day is a click,
> not a project. Campaigns send email to real people from a teammate's
> mailbox: the most outward-facing thing the harness touches. Preview
> everything; approve nothing on the operator's behalf.

## When a campaign is the right answer

Use a campaign when an outcome is **"reach a defined audience with a
multi-touch sequence, personalised from what we know"**: an event invite, a
re-engagement of closed-lost deals, an expansion motion into a customer
segment, or outbound to a target-account list. It is not the answer for:

- one-to-one follow-up after a meeting (that's a Coach or Follow-Up Drafter
  skill);
- a single announcement with no sequence (a draft and a send);
- anything the team won't staff a human reviewer for. Every draft is
  approved by a person today.

## The decisions to record (in the initiative or outcome it serves)

1. **Goal and success measure.** Use numbers: meetings booked, replies,
   registrations, with a baseline and a by-date. The campaign's own member
   statuses become the dashboard (see below).
2. **Audience source.** One of:
   - a CSV list;
   - a segment of customer memory (a list, view, or `search_objects` query);
   - **prospecting**, which needs a **Super** agent (Lead Finder;
     annual-only).
   Name who vouches for the list's quality.
3. **Owner and agents:**
   - The person who **creates and launches** needs an **Executive or Super**
     agent.
   - The agent that **works** the campaign needs **Professional or higher**,
     and **two free automated slots**.
   - Teammates working their own slice (multiplayer) need Professional;
     multiplayer campaigns themselves need Super.
   Check slots before promising anything: `manage_skills → list` on the
   working agent.
4. **Sending mailbox.** Each person working the campaign sends from one of
   their own connected Gmail accounts, and only they can choose it: on the
   campaign page in Day AI, or over the MCP with
   `select_campaign_worker_inbox` when they're the one connected. It's
   fixed once chosen, so choose deliberately. Microsoft-mail teams can't send
   campaigns from their own mailbox natively; flag this at Gate 1.
5. **Volume vs. send limits.**
   - Each mailbox sends **50 a day by default**, up to **250** if a
     workspace Owner raises it after the deliverability warning.
   - The limit is shared with every other campaign and send from that
     mailbox.
   - Do the arithmetic for the operator: audience × touches ÷ daily limit =
     days to complete. A 600-person, 3-touch campaign at 50/day is about 36
     sending days.
6. **Sequence.** Email touches per member (default 3, 1 to 5), spacing
   (default 3 days, 1 to 30), and the send window.
7. **Voice and guardrails.** The drafting follows the working agent's
   **Email Writing** skill and any campaign-specific instructions
   (Executive+). Write those to the `/write-skill` bar: who it's from, what
   it's for, what never to say. If the team has a messaging page, attach it.
8. **Reviewer and cadence.** Who approves drafts, who sends them, and how
   often they clear the queue. Approving sends nothing: **Send all
   approved** is its own step. An unreviewed or unsent queue is a stalled
   campaign.

## What the harness does vs. what happens in Day AI

| Step | Where |
|------|-------|
| Plan the decisions above, and draft the drafting instructions | This repo (`initiatives/`, `rollouts/<date>-campaign-<slug>/CAMPAIGN.md`) |
| Check tiers and slots on the creator's and workers' agents | MCP (`assistant_settings → list`, `manage_skills → list`) |
| Create the campaign record, add members, refine drafting | MCP (`create_or_update_campaign`, `add_campaign_members` / `populate_campaign`, `refine_campaign_drafting`), on approval |
| Guided setup | **Day AI**, by the creator (an in-app card flow, not on the MCP) |
| Choose the sending mailbox | Each worker, for themselves: the campaign page in Day AI, or `select_campaign_worker_inbox` over the MCP when that worker is the one connected |
| Sample or launch | On the MCP (`draft_campaign_outreach`, `mode: "sample"` or `"launch"`), but the harness leaves the decision to the creator |
| Review, approve, and send drafts | **Day AI** review queue, by the named reviewer (**Approve all**, then **Send all approved**) |
| Track results | A live dashboard page (below), plus `get_campaign_details` |

## Track it

Build a small dashboard page per the dashboard playbook:
- `create_visualization` on `native_contact` members of the campaign, grouped by
  campaign member status;
- a ratio widget for reply or meeting rate;
- a table of members awaiting a next touch.
Attach the page to the owner's weekly review skill, if there is one.

## Guides

For the best-practice case and how campaigns run end to end, link [A CRM With AI That Runs Outbound Email Sequences](https://day.ai/guides/ai-crm-with-outbound-email-sequences) rather than restating it. This playbook stays the source for the decisions and limits.

## Cost line (for the preview)

Show:
- the agent tiers involved (creator Executive or Super, worker Professional
  or higher) and whether any is an upgrade;
- **two automated slots per campaign** on the working agent, and what that
  leaves;
- whether prospecting is in scope (Super, annual).
Price per CLAUDE.md's pricing rules.
