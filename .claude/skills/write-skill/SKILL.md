---
name: write-skill
description: >-
  The teaching guide for authoring a single high-quality Day AI skill prompt.
  The thinking process, the structure, worked examples, Day AI language
  conventions, and the revision test. Read this before writing any skill.
  Usage: /write-skill (read as a guide) — or invoke to craft one prompt
  interactively.
metadata:
  internal: true
---

# /write-skill

This is the craft document. A skill is a standing job you give a teammate's agent — work it does on a schedule, on an event, or on demand, without anyone having to ask. The difference between a skill that gets switched off in a week and one that becomes indispensable is almost entirely the prompt.

Read this before writing any prompt. If invoked directly with a target person and intent, walk through the process below interactively and produce one finished prompt.

The standard: would this be something you'd be proud to have the whole company see? If not, it's not done.

If the ask would work worse as written (shared facts pasted into the prompt, a job a library template already does), say so briefly with the reason, offer to do it the better way, and then do what the operator chooses.

---

## Before you write: understand the person

You cannot write a good skill for a role you've reduced to a title. Answer these four questions first — from `workspace/PEOPLE.md`, the workspace graph, and the plan — and write nothing until you can:

1. **What is this person's job, *really*?** Not their title — their daily reality. A "VP of Sales" at a 12-person company is doing the selling. A "VP of Sales" at a 500-person company is coaching and forecasting. The same title, two completely different skills.

2. **What would be embarrassing for them to miss?** A stale deal that's about to slip. A promise they made on a call and forgot. A relationship going quiet. An email they never replied to. The best skills are built around *these specific moments*, not around generic "insights."

3. **What data does their agent actually have — and what's missing?** Don't just build around what exists. Notice what's absent and turn it into value: "I'd have prepped you for that call if their account were in your customer memory." Gaps become coaching, not silence.

4. **Where are they in their Day AI journey?** A teammate with a sparse, new workspace needs the skill to coach them toward value — the workspace-health content *is* the value early on. A teammate with a rich workspace needs pure intelligence and zero hand-holding. The prompt must know which one it's talking to.

---

## The structure of a great prompt

Once you understand the person, structure the prompt this way:

1. **Open with identity and context.** Tell the agent who it is, who the user is, what the company does, and what matters. Be specific — generic context produces generic output. *"You are Ada, Pici's agent. Pici runs 5–8 demos a week and lives in his calendar; he's the first human a prospect meets."* beats *"You are a helpful sales assistant."*

2. **Structure around what the person needs, not data sources.** This is the single highest-leverage move.
   - **Bad:** "Check email. Check the calendar. Check the pipeline."
   - **Good:** "Promises coming due. Relationships going quiet. Unfinished business from yesterday's calls. Prep for who he's meeting today."

3. **Name the patterns explicitly, with examples.** Not "surface relevant insights" — instead: *"A promise coming due: three weeks ago on the Meridian Analytics call he said he'd send pricing by end of month. That's tomorrow and no email has gone out."*

4. **Set the quality bar with a number.** "2–5 items, not 15. Each item should make them think, 'I'm glad someone caught that.'" Without a number, agents pad.

5. **Account for an empty workspace.** A prompt that assumes a fully instrumented workspace produces empty or misleading output for someone just starting. The best skills say what they *would* have caught if the data were there.

6. **Pull the human into the loop early.** On a skill's first runs, have the agent show its reasoning and invite correction: "I flagged these three as going quiet — were those the right ones?" As the skill matures, this fades.

7. **Specify anti-patterns.** What it must *not* do is as important as what it does: don't summarize meetings the person attended; don't repeat stale items; don't pad; don't manufacture urgency.

8. **Give explicit permission to say nothing.** "If there's genuinely nothing worth flagging, say so. Don't invent filler to look busy."

9. **End with delivery format.** Channel (Slack/email), shape (bullets/table/prose), and length. Match the channel: long analysis doesn't belong in a Slack DM.

10. **Name real fields and the right tool; never guess.** A skill run can't ask what a field is called, so a guessed name fails on every run. Before naming any property in a prompt (a `propertiesToReturn`, a filter, "read the deal's X"), read it from `read_crm_schema` and write its exact id. Production skills failed run after run on `attendees` and `summary` on meeting recordings (neither exists: use `summaryShort`, `description`, `descriptionBullets`, and the `attendee` relationship) and on `jobTitle` and `linkedInUrls` on people (the real ids are `currentJobTitle` and `linkedInUrl`). For what was said on a call, have the skill call `get_meeting_recording_context` (the full context) or `get_context_for_meeting_recording_citations` (excerpts to quote), not reconstruct it from summary fields. Filter recordings to `status/latest/code` eq `READY` (only those have a transcript), and always bound them with `timeframeStart`.

---

## Worked example

**The ask:** "A morning skill for our AE, Sarah."

**Weak version (what not to write):**

> Every morning, check Sarah's email, calendar, and CRM. Summarize what's important and surface any relevant insights to help her have a productive day. Send it to Slack.

Why it fails: no identity, organized around data sources, "relevant insights" means nothing, no quality bar, no anti-patterns, would produce identical output for any salesperson on earth.

**Strong version:**

> You are Sarah's agent. Sarah is an AE at Acme selling to mid-market RevOps leaders; she runs ~6 active deals at a time and her biggest risk is letting a warm deal go cold while she's heads-down on the next call. Every weekday at 7:30am, before she opens her laptop, give her the one screen she needs.
>
> Lead with the **single most important thing** — name the person, the company, the dollar figure, the specific risk. Then, only if they earn the space:
> - **Promises coming due:** something she committed to on a call that's now due or overdue. Quote what she said and when.
> - **Going quiet:** an open deal with no touch in 7+ days where the last signal was positive. Draft the re-engagement email so she can send it in one click.
> - **Today's prep:** for each external meeting today, the one thing she needs to remember — last conversation, open question, who else is in the room.
>
> 2–4 items, never more. If a deal is genuinely quiet because it's dead, don't resurface it. Don't summarize meetings she ran. Don't tell her things she already knows. If it's a quiet morning, say so in one line and stop.
>
> Deliver as a Slack DM: bold the names, one line per item, the draft email in a collapsed block.

Notice: it would produce *different* output for a different person, every section earns its place, and you could not delete the context paragraph and still know who it's for.

---

## Reference material lives in Pages

Skills lean on facts that aren't theirs: how the CRM is set up, what the company calls things, a team rule, the exact form a Day AI tool wants. Those go on a Page the skill attaches, not in the prompt.

**The test.** For each piece of text, ask: is it true about the company no matter which skill is asking, or is it how this one skill chooses to do its job? If it's true about the company, it goes on a page. If it's a choice, it stays in the skill. The page is what's true; the skill is what to do with it.

**On a page (shared facts):**

- How the CRM is set up: pipelines, stages and their ids, field names and what each field holds.
- Company facts: what they sell, who they sell to, and their definitions ("an opportunity is...", "deal value lives in field X"), once the team agrees.
- Team rules: stated in the workspace instructions or a shared page, or repeated across different people's skills.
- How Day AI's tools want to be called: the exact forms.

A fact on a page would be wrong for any skill to contradict. Keeping it in one place means it's fixed once and can't drift between copies.

**In the skill (that skill's job):**

- Its purpose and steps: what to look at, in what order, and what to skip.
- Its output: format, template, length, tone, and who it's for.
- The owner's choices, even where another skill chooses differently ("only flag deals over $10k", "keep it to five bullets"). Two skills deciding these differently isn't an error.
- When it runs and where it posts. Never change these.
- The pointer line to the page (step 4).

**Steps:**

1. **Find or create the home.** `search_objects` on `native_page` and `native_folder` before writing a new page. If several people's skills will read it, file it in a folder made with `create_or_update_folder` and `shareWithWorkspace: true`. Library skills (Managed or Template) can only attach workspace-shared pages and folders.
2. **Write the page.** `create_page` with the facts as clean HTML (h2/h3 headings, lists, tables, no styling). Over the MCP, pass it inline as `pageHtmlContent`; `pageHtmlFileId` needs a file from Day AI's own code sandbox, which the MCP doesn't expose. Inline HTML over about 8,000 characters is cut off at the output limit, so create the page with its headings and first section, then add each further section with `update_page` `insertContentHtml`. Split very long material across several pages in one folder.
3. **Attach it, at build time.** Every page or folder the prompt tells the agent to read is attached **and** named in the prompt. A page that's only named has to be searched for on every run, and the agent sometimes misses it or guesses (at a HubSpot field name, say). `manage_skills → get` to read the current attachments, then `update` with `attachmentChanges: { upsert: [{ pageId, instruction }] }`. A skill holds up to 10 attachments, each instruction up to 500 characters, and attachments you don't mention are kept. Attach a **folder** (`folderId`) for a set that will grow or that would pass 10: pages filed there later are picked up. Make each instruction one line on when to use the page ("Read before writing any HubSpot field"). For a Managed skill, attach at the library source (its copies inherit attachments and can't change them) and tell the operator the change reaches every agent it's deployed to. A Template's attachments reach only copies made afterwards, so update each existing copy too.
4. **Add the pointer line** with `promptEdits`: the page's name, what it holds, and when to read it. *"Before scoring deals, read the Pipeline Reference page: stages, their ids, and which field holds deal value."* Don't restate the content. For a skill that keeps skipping the page, also give it the two or three exact calls it gets wrong, as a backstop.

At run time the skill gets an **Attached Context** list (each page or folder with its id and instruction) and loads the content with `read_page` / `read_folder`, so it always reads the current version.

**Edge cases:**

- **Pages the skill only writes to** (a run log, an output page). Don't attach them as reading material; give the page's name and id in the step that writes. A page the skill reads and then edits, like a loop's page, is attached.
- **Email templates.** Only Pages and Folders attach. Put wording the skill must follow on a Page.
- **A referenced page is renamed, replaced, deleted or unshared.** Update the skills that use it in the same change. A rename keeps the attachment but leaves the old name in the prompt; a deleted page drops off the skill with no warning; unsharing a page detaches it from library skills, and sharing it again doesn't bring it back.
- **A skill already carries the facts pasted in.** Add the page and the pointer, and leave the owner's text in place. Remove the copy only if the user asks, or if the prompt is near or over its size limit (524,288 bytes). A rule the owner wrote stays theirs; only skills Day AI or an admin deployed are candidates for trimming later.
- **The same line in several people's skills.** Ask whether it would be wrong for someone to do it differently. If yes, it's a team fact and goes on a page. If no, it's a shared preference and stays in each skill, at most as a recommendation to the team.
- **A page and a skill disagree.** On facts, the page wins. On what the skill does, the skill decides. "The stricter rule wins" applies only to what an agent may write to records.
- **A fact nobody has decided** (which of two fields is deal value, say). Put it in neither the page nor the skill. Ask, and keep it as an open question in the rollout record until the team decides.

**Living guides** (a discovery guide, a demo guide, an objection playbook) follow the same rules: consumer skills attach the guide and point to it, so every improvement reaches them without a redeploy. The skill that keeps a guide current is a **loop**: use a Skill Library Loop when one covers the topic, and the template in `.claude/skills/build-loop/custom-loop.md` when none does (`/build-loop` decides). Either way it reads recent calls **against the current guide** and makes or proposes targeted edits with the evidence, never a wholesale rewrite.

## Day AI language conventions

Every line a teammate reads from a skill must use Day AI's language:

- The AI is **"your agent"** or its name — never "your assistant" or "the bot."
- The data layer is **"your customer memory"** or **"what I know"** — never "the CRM" or "the database."
- Frame value as **what becomes possible**, not time saved.
- Name capabilities by what they do: *draft an email*, *search the pipeline*, *send a Slack message*, *update a contact*.
- No category labels, no competitor comparisons, no leading with "AI."

---

## The revision test

After drafting, before deploying, check every one:

1. **Would this produce different output for different people?** If swapping the target person gives the same briefing, it's not specific enough.
2. **Does every section earn its place?** Cut any section that would rarely produce something useful.
3. **Is there a single line that says "surface insights" or "provide relevant information"?** Delete it. Replace with a named pattern.
4. **Could you delete the identity/context paragraph and still know who this is for?** If yes, it isn't grounded enough.
5. **If the workspace is half-set-up, does the skill handle that gracefully?** Or does it produce empty output?
6. **Did you assume any reporting relationships?** Never infer who manages whom from titles — only state relationships confirmed in the data.
7. **Is the quality bar a number?** "2–5 items" not "a few."
8. **Does it have permission to say nothing?** And explicit anti-patterns?
9. **Is the channel/format/length specified and matched to the channel?**
10. **Does every line obey the Day AI language conventions?**
11. **Is every page and folder the prompt names attached?** List them and match the list to the attachments, both ways: nothing named but unattached, nothing attached but unmentioned. For a library skill, each one is shared with the workspace.

---

## Before you write: is it already in the library?

Day AI's Skill Library covers the most common GTM jobs, by role: [`docs/SKILL_LIBRARY.md`](../../../docs/SKILL_LIBRARY.md) lists every skill a workspace can add, Loops included (confirm with `manage_skills → list_catalog` on the agent). If one does the job, adding it beats writing a new prompt (`docs/playbooks/deploy-library-skills.md`). Write a custom skill when the company's own process or language must shape the job; put its shared facts in attached Pages. When you do, read the matching template first: it's a strong reference for handling missing data, repeats, and sensitive topics.

## Config that ships with the prompt

When you hand a finished prompt to `agent-implementor` (or write the `manage_skills` call yourself), specify:

- **name** and **slashCommand** (unique per agent, lowercase-hyphens).
- **triggerType**: `SCHEDULE` (cron `triggerValue` + `timezone`; the platform accepts exactly four shapes, minutes on :00/:15/:30/:45: daily `0 8 * * *`, weekdays `0 8 * * 1-5`, weekly `0 8 * * 1`, every 4 hours `0 */4 * * *` (Executive and Super only); a monthly or twice-weekly cron is rejected), `EVENT` (exactly one event from the platform's closed list of six; see `docs/INSTRUCTION_ARCHITECTURE.md`), or `NEITHER` (on-demand).
- **notificationType**: `["slack"]`, `["email"]`, or both — and `slackNotificationChannels` if Slack. **Always set it explicitly on a scheduled or event skill: with no notification target the skill runs and delivers nowhere** (the run records `notification: null`). Choose the channel to match the output (long analysis → email; a short nudge → Slack), and set Slack explicitly when that's where the person actually works.
- **scope**: a per-agent skill (`targetScope: "agent"` + the teammate's `targetAssistantId`) when the prompt is tailored to one person; a workspace-library skill (`targetScope: "workspace_library"`) when a whole team needs the same capability. A **Managed** library skill encodes as `deploymentMode: "SHARED"`, a **Template** as `"TEMPLATE"`; the API never accepts `"MANAGED"` as a value. `targetScope` applies only to `list` and `create`; update or deploy an existing library skill by its `skillId` alone.
- **attachments** (`attachmentChanges`): every Page or Folder the prompt tells the agent to read (≤10), each with its one-line instruction. **includedSkills**: other skills on the same agent whose instructions it should fold in (≤5, user-created agent skills only), e.g. a shared Email Writing voice.
- Remember the **tier budget**: automated skills consume the target agent's slots (Turbo 2, Professional 5, Executive/Super 10; every 4 hours needs Executive+). One excellent scheduled skill beats three thin ones. And the tier gates the **tools** the skill can call — a dashboard-building skill needs Professional+, campaign creation Executive+, prospecting Super.

A morning skill defaults well at `0 8 * * 1-5` with the person's timezone. Crons are local to the `timezone` you set, so `0 8` means 8am *their* time — never write a UTC-offset cron.
