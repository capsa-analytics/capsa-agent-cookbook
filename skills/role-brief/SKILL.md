---
description: The shared base for Capsa role briefs, read-only daily briefs for one role from the Capsa connector. A role preset (account manager, production manager, leadership) picks the scope and the opinionated default topics. A guided setup lets the person adjust the topics, how to cut each one and topic-specific settings, previews the brief on live data until they are happy, then chooses delivery (a private page, optionally an email to themselves) and a schedule. Each run shows at most three top priorities per tab and one expandable line per remaining topic. Usually started from a role entry such as account-manager-brief; use directly when someone wants a brief for a role without its own entry.
---

# Role brief

A short morning brief of one person's work: a few top priorities, then one
line per topic they chose, each opening to the records behind it. Setup
starts from a role preset and the person adjusts it; every run after that
reads Capsa and writes the brief. Nothing in Capsa or Aspire changes.

New to the Capsa connector? Start with the **capsa-orientation** skill (or
https://github.com/capsa-analytics/capsa-agent-cookbook).

## Purpose

Every role starts the day with the same question about a different slice of
the business: what needs me today? An account manager means their
properties; a production manager means their crews; a leader means their
team. The answer lives in many places, and every company cuts it
differently, often under its own role names.

So the brief has one base and a preset per role:

- **This base** owns setup, each run, delivery, the page design, the stop
  rules and the topic catalog ([TOPICS.md](TOPICS.md)). Fix something here
  and every role brief gets it.
- **A role preset** ([roles/](roles/)) makes the opinionated call for one
  role: whose work the brief covers (its scope), which topics are on by
  default and how each is cut, and the brief's default name. Presets add no
  steps or rules of their own.

| Role | Preset | Entry skill |
| --- | --- | --- |
| Account manager | [roles/account-manager.md](roles/account-manager.md) | [account-manager-brief](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/account-manager-brief/SKILL.md) |
| Production manager | [roles/production-manager.md](roles/production-manager.md) | [production-manager-brief](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/production-manager-brief/SKILL.md) |
| Leadership | [roles/leadership.md](roles/leadership.md) | [leadership-brief](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/leadership-brief/SKILL.md) |

Setup is a short tutorial the person repeats until the preview looks right,
and the settings and topic recipes it saves are the whole recipe for each
run. The preset's name is the default; setup can rename it.

The steps are the same whether this runs as an installed skill, a scheduled
task, a pasted prompt, or a wrapper script. The "Configuration" section is the
contract; persist the settings block and Topic recipes in the scheduled task's own instructions
(preferred, because the person can see and edit it), the Team specifics block
below, or a system message.

## When to use

- The person wants a recurring brief of their own work, or to change the
  topics, cuts, delivery or schedule of one they already have.
- The Capsa connector is connected. Each topic names the capability it
  needs; setup reports a topic the connection cannot use as a gap.

Skip it for a single question about one property or one number; use
[answer-a-data-question](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/answer-a-data-question/SKILL.md).
For a one-off broad sweep with thresholds, use
[property-book-triage](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/property-book-triage/SKILL.md).

## Required connected apps

- **Capsa connector.** All brief data. Read-only tools only.
- **A page or file output (optional).** Where the brief lives: a private
  page the agent updates each run (for example a Claude artifact), or a local
  HTML file. The page makes no network calls; the run writes fresh content.
- **An email connector (optional).** Only when the person chose "also email
  me". The run emails the person themselves, nobody else.
- **A scheduler (optional).** Claude desktop scheduled tasks, a cron job, or
  any runner that can start the agent with the saved instructions as its prompt.

## Configuration

Setup produces one settings block and a Topic recipes section (see Save in
Part A). Each run needs both; nothing is remembered anywhere else.

```text
Brief name: <preset name, or the person's own>
Role preset: <account manager | production manager | leadership>
Person: <name> · account owner id <id> · sales rep contact id <id>
Scope: <my properties (account owner id) | my crews (branch ids, division ids, route manager) | my team (account owner ids, sales rep ids)>
Whose work: everything in scope | only work assigned to me
Timezone: <IANA zone>
Topics:
  <topic>: <Today | This week | Both>, <top priority | count only>, <threshold>
  ...
Topic settings:
  Sales group: <name>
  Proposal recency: <any proposal | work-order proposals only>
  Site walk tasks: <category, subject text, or task schedule>
  Audit tasks: <category, subject text, or task schedule>
  Health getting worse: <financial | relationship | both> (any drop: green to yellow, yellow to red, green to red)
  Visit scope: <one-time work only (service type ids …) | all visits>
  Targets: <only those the person set, for example a labor efficiency band, a gross margin target, monthly proposal minimums per person>
Delivery: <page only | page and email to me>; page <id or path>
Schedule: <days> at <time>; This week tab refreshes <every run | Mondays only>
```

The topic catalog, with the tool and default cut for each topic, is in
[TOPICS.md](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/role-brief/TOPICS.md).
The page design is in
[assets/brief-template.html](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/role-brief/assets/brief-template.html).

## Workflow

### Part A — Setup (first time, or "change my brief")

Ask one step at a time. Offer recommended defaults so the person can accept
and move on. Never ask for something the connector can answer.

1. **Role.** Use the preset the entry skill names. Started here directly,
   ask which role fits: account manager, production manager or leadership.
   For another role, use the closest preset and say so. Read the preset.
2. **Who and scope.** Run as the signed-in person. Find their account owner
   and sales rep identity with `capsa_list_property_context_filter_options`
   and `capsa_list_followup_filter_options`. Set the scope the preset names:
   - **My properties:** the person's account owner id.
   - **My crews:** the branches and divisions they run, from
     `capsa_list_job_filter_options` (and the route manager, when they manage
     routes by name).
   - **My team:** the account owners and sales reps they lead. List the
     account owners and sales reps from the filter options and propose the
     ones in the person's branches (a `capsa_query_property_book` read with
     one owner, the branch filter and `limit: 1` shows whether they have
     properties there). The person confirms the list; match sales reps to
     account owners by name.
   Ask whose work counts: everything in scope, or only work assigned to them.
   Tasks and issues report a coverage warning when Aspire assignments are
   visible only for the signed-in person; say so if it applies.
3. **Topics.** Start from the preset's default topics, already selected.
   Show the rest of the catalog grouped as in TOPICS.md; the person adds or
   drops what they want. A company spec (an internal document describing what
   a role watches) is a good source of changes; it is one company's cut, not
   the menu.
4. **Cuts.** For each chosen topic: when it shows (Today, This week, Both),
   whether it can be a top priority or is count only, and its threshold.
   Say what the line will show, from the preset's cut or the topic's default cut in TOPICS.md.
   Recurring work shows progress and slippage together: site walks show done
   this period, past due and due this week; quarterly audits show done this
   quarter, past due, due this week and properties with none scheduled. The
   person can change the period, not drop the past-due count.
5. **Topic settings.** Only what the chosen topics need: the sales group (from
   `capsa_get_sales_pace`, which returns the group names when there is more
   than one; ask which is theirs, never guess), what proves a site walk or audit (a task category, subject text
   or task schedule — `capsa_query_tasks_and_issues` with `options_for` lists
   categories and schedules; call it without filters), which visits to watch
   (for one-time work only, list service types with
   `capsa_list_upcoming_visit_filter_options`, propose the ones that are not
   routine maintenance or fixed-payment contract work, and save their ids),
   targets the topics compare against (only ones the person sets; never
   invent one), and the brief's name. Do not ask what counts as a plan for a red or yellow
   property: Capsa already records it (see Health plans below).
6. **Preview.** Run Part B once on live data and show the result, with every
   chosen topic on both tabs whatever the refresh schedule. Report setup
   gaps as gaps, not zeros (for example: no task matches the site walk
   setting yet). Loop on steps 3–5 until the person is happy.
7. **Delivery and schedule.** Page only, or page and an email to themselves;
   days, time, and whether the This week tab refreshes every run or Mondays
   only. Offer a single test run first. Creating a recurring schedule is
   standing configuration that sends email: create it only after an explicit
   yes, and say when it can run (for example, only while the app is open and
   the computer awake).
8. **Save.** Build the scheduled task's instructions from four parts, in
   this order, so each run is self-contained and needs nothing else:
   - the settings block;
   - a **Topic recipes** section: first the shared rules at the top of
     TOPICS.md (Scope, Whose work, Property ids, Dates), then, for each chosen topic, its full Read
     column from TOPICS.md, copied word for word, with the saved scope's ids written into
     its filters, task matching and Whose work filter filled in and dates left relative ("first day of the
     quarter", "end of the week") so each run computes them; then the counts
     the line shows. Do not shorten or paraphrase a recipe: a one-line summary
     loses reads (for example, the past-due read for audits);
   - Part B, plus the Health plans section when a health topic is chosen;
   - the stop rules.
   Before saving, check every chosen topic has a recipe and every recipe
   names its tool, filters and counts, and every read carries the saved
   scope (account owner ids, property ids, branch or division ids, or sales
   rep ids) from the Scope rule. Show the person the Topic recipes
   section with the settings block.

### Part B — Each run

1. **Read.** For each topic due on this run, follow its recipe in the saved
   Topic recipes section (during setup previews, the recipe in
   [TOPICS.md](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/role-brief/TOPICS.md))
   with the saved scope, the topic's threshold and every topic setting that
   applies (Whose work, visit scope, task matching). Topics shown only on
   This week are due only when This week refreshes; otherwise leave that tab
   of the page as it was. Large reads (a full property book) can return a lot:
   page them, and process saved results with a script rather than reading
   them whole. Note each read that fails.
2. **Rank.** From the topics allowed to be top priorities, pick at most three
   per tab, most urgent first: money and client risk before routine counts,
   then size, then age. Count-only topics never become priorities.
3. **Write.** Fill the template: date, greeting by name, one meta line
   (what the scope covers and data age), the priorities, then one expandable line per
   remaining topic. Under a team scope, break counts out by person where
   the recipe says so. Keep the first screen of each tab to about 90 words. Each
   priority says what happened and the one decision it needs. Use customer
   language and property names; link to Aspire records only by their URLs.
4. **Deliver.** Update the same private page (keep its design and the
   settings and data-limit footers). If email is on, send one message to the
   person only: the top priorities, a one-line roll-up of the rest, and the
   page link.
5. **Report.** End with which topics loaded, which failed, the page version
   and the email id.

### Health plans

In Capsa, each red or yellow health concern carries its own plan: a task or
issue linked to the concern, and optionally a next step with a check-back
date. The property's account manager adds these in Capsa when health changes. The brief
reads that plan; it never decides what counts as one.

- `capsa_query_property_book` returns `plan_status` on the financial and
  relationship health of every red or yellow property: `no_linked_task` (no
  plan), `open` (a linked task or issue is still open), a finished status such
  as `completed` (the planned work is done; health may still be red), or
  `unavailable` (Capsa could not confirm the linked item).
- `capsa_get_property_health` shows one property's concern in full: what
  caused it, the linked task or issue, the next step with its check-back
  date, and the property's future-plans notes. Use it for the detail rows of
  a priority.
- Count `unavailable` as "couldn't confirm", never as no plan.
- Other open tasks on the property are not the plan unless they are linked
  to the concern. The brief can mention them as context ("2 open tasks on the
  property, none linked to this concern").

## Stop rules

- **Read-only.** Never call a Capsa tool that prepares, saves, records, marks,
  creates or updates. The brief proposes decisions; the person acts elsewhere.
- **A failed read is not a zero.** Show "Couldn't load" for that topic.
- **A missing setup is a gap, not a zero.** When no record matches a topic's
  setting (no walk tasks, no alert rule for moved visits), say so.
- **One run, one page update, at most one email** — to the person, never to a
  customer or teammate.
- **No schedule without a yes.** Setup and preview are free; a recurring
  schedule needs the person's explicit approval.
- **No hidden memory.** Settings live in the visible settings block and Topic
  recipes. A
  one-time override ("show me Pat's book today") applies to that run only.
- **Facts, not guesses.** Every number comes from a tool result. Never fill a
  threshold, goal or minimum the person did not set.

## Example user prompt

> "Set up a morning brief for my properties. Walk me through what it can
> cover, show me a preview, then email it to me on weekdays at 7."
>
> "Set up my production manager brief for the North branch crews."

## Example agent output (fictional, account manager preset)

```
Good morning, Dana — 86 properties · Capsa data as of this morning

TOP PRIORITIES
1. 3 properties turned red overnight. All financial; 2 have no open task.
   Decision: which needs a call before the balance ages further?
2. 12 proposal follow-ups are past due ($148K). Two large ones share one
   contact at Oak Hollow HOA; one call covers both.
3. Crew flag at Riverbend Commons: a valve box left open Nov 4, no return
   visit since.

Also today: 9 red with no plan · 2 overdue issues · 7 crew follow-ups ·
4 visits completed yesterday · 1 one-time visit moved.

This week (Monday): $21,300 late on 5 accounts averaging over 30 days ·
4 renewals without a won renewal · audits: 18 done this quarter, 4 past
due, 3 due this week · site walks: setup gap (no matching tasks yet).
```

All names, figures and dates above are fictional.

## Team specifics

<!--
  Persist the settings block and Topic recipes here (or in the scheduled
  task's own instructions). Keep the workflow and stop rules in sync with the cookbook;
  re-pull after a connector upgrade.
-->
