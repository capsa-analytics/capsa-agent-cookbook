# Account manager brief — topic catalog

The menu for setup step 2 and the read recipe for each run. Each topic lists
the tool, how to cut it, and its default. Ids in calls are the person's own
(account owner id, sales rep contact id). Tool inputs can change; check
`capsa_describe_tool` when a call is refused.

**Scope.** Every read is limited to the person's own properties, whatever
the Whose work setting says. A Capsa connection can often see other account
managers' properties, so the connection's access is never the person's book.
Use `filters.account_owner_ids` on `capsa_query_property_book`,
`capsa_find_renewals`, `capsa_get_attention_queue` and
`capsa_query_tasks_and_issues`; `account_owner_id` on the crew note tools;
`account_owner_ids` on `capsa_find_upcoming_visits`; and the person's
`property_ids` on `capsa_list_updates`. Proposal follow-ups and sales pace are
the person's own sales work and use their sales rep id instead.

**Whose work.** When setup chose "only work assigned to me", also add
`filters.assignee: "me"` to every `capsa_query_tasks_and_issues` read (site
walks, audits, overdue tasks and issues). "Everything on my properties" leaves
`assignee` out, which includes teammates' tasks on those properties; the
`account_owner_ids` filter still keeps the read to the person's properties.

**Property ids.** When a Read needs the person's `property_ids`, take them
from `capsa_query_property_book` with `filters.account_owner_ids`. A tool that
caps `property_ids` (`capsa_list_updates` takes at most 100) gets them in
batches; add the batches together.

**Dates.** Use the person's timezone. "This week" runs from today through
Sunday; months and quarters are calendar months and quarters.

Setup copies the rules above and only the chosen topics into the saved
brief, so every Read below stands on its own. Keep it that way: never point a recipe at another
row.

Back to the [skill](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/account-manager-brief/SKILL.md).

## Clients and money

| Topic | Read | Default cut |
| --- | --- | --- |
| Health getting worse | `capsa_query_property_book` with `filters.account_owner_ids` and `filters.health_changes` (`category` financial and/or relationship, per the setting; `from_date` yesterday, `through_date` today). Keep rows whose status got worse (`previous_status` → `status`). When the setting is both, make one read per category. Rows that improved come back too; drop them. Each row's `plan_status` says whether a plan is linked yet. | Today · top priority · since yesterday |
| Red with no plan | `capsa_query_property_book` with `filters.account_owner_ids`: rows where financial or relationship health is red and that health's `plan_status` is `no_linked_task`. The plan is the task or issue linked to the health concern in Capsa; count `unavailable` as couldn't confirm, never as no plan. Use `capsa_get_property_health` for the detail. | Today · top priority · any red property |
| Past-due money | `capsa_query_property_book` with `filters.account_owner_ids`: rows with `ar_late_outstanding` above zero; cut by `ar_weighted_days_past_due` (or a `metric_filters` condition). The cut is an average age, not an aging bucket: label the amount as the late balance on accounts averaging over the threshold, never as money over N days late. | This week · top priority · average over 30 days late |
| Renewals coming up | `capsa_find_renewals` with `filters.account_owner_ids` and a `renewal_window` from today forward. Flag contracts whose renewal is not Won. When the result warns of possible duplicates, show each opportunity separately. | This week · top priority · within 45 days |

## Field and crews

| Topic | Read | Default cut |
| --- | --- | --- |
| What crews flagged | `capsa_query_crew_visit_notes` with `account_owner_id` and a date range. | Today · top priority · yesterday and today |
| Crew follow-ups still open | `capsa_query_visit_note_followups` with `account_owner_id` (open and needs review by default). Oldest first. | Today · top priority · all open |
| Recently completed work | `capsa_list_updates` (`scope: all`, `status: all`, the person's `property_ids`) — alerts from the company's work-completed automation rule, counted by when the alert was sent. | Today · count only · completed yesterday |
| Visits moved or removed | `capsa_list_updates` (`scope: all`, `status: all`, the person's `property_ids`) — alerts from the company's rules for rescheduled or removed visits, counted by when the alert was raised. The alert text states how many days the visit moved; apply the threshold to that, and count an alert that states no number. Without such a rule, show a setup gap. | Today · top priority · moved one day or more |
| Upcoming visits | `capsa_find_upcoming_visits` with `account_owner_ids` and `lookahead_days`. For one-time work only, also pass `filters.service_type_ids` with the one-time service types saved at setup; the tool has no way to exclude contract visits, and filtering afterwards undercounts because the result stops at 100 rows. When the result reaches its limit, say the count may be incomplete. | This week · count only · next 7 days |
| Site walks | Two `capsa_query_tasks_and_issues` reads with `filters.account_owner_ids`, matched to the site walk setting (`category`, `subject` contains, or `schedule_ids`): `statuses: ["completed"]` with `completed.from` the first day of the period in the cut (the month by default), and `statuses: ["open"]` with no due-date cutoff. From the open read, count past due (due before today) and due this week (today through the end of the week); open tasks due later are neither. Show done, past due and due this week together; past due is the part that can be a top priority. When both reads return nothing, make one more read with the same match and owner filter, `statuses: ["completed"]`, no date filter and `limit: 1`. If it finds a task, the setting works: show the real counts (zero done, nothing due). Only when it also finds nothing, show a setup gap (no task matches the site walk setting), not zeros. | This week · top priority · done this month, past due, due this week |
| Quarterly audits | Two `capsa_query_tasks_and_issues` reads with `filters.account_owner_ids`, matched to the audit setting (`category`, `subject` contains, or `schedule_ids`): `statuses: ["completed"]` with `completed.from` the first day of the quarter, and `statuses: ["open"]` with no due-date cutoff. Count done, past due (due before today) and due this week (today through the end of the week). Then compare the property ids with the property book: properties with neither a completed audit this quarter nor any open audit task, whatever its due date, have no audit scheduled; show them as their own count. When both reads return nothing, make one more read with the same match and owner filter, `statuses: ["completed"]`, no date filter and `limit: 1`. If it finds a task, the setting works: show the real counts, with every property in the book as having no audit scheduled. Only when it also finds nothing, show a setup gap (no task matches the audit setting), not every property as unscheduled. | This week · top priority · done this quarter, past due, due this week |

## Work and follow-ups

| Topic | Read | Default cut |
| --- | --- | --- |
| Overdue tasks and issues | `capsa_query_tasks_and_issues` with `filters.account_owner_ids`, `statuses: ["open"]`, `due.through` yesterday and `created.through` N days ago. Leave out the tasks another chosen topic counts, so each late item shows once: proposal follow-up tasks when Proposal follow-ups is on, and site walk or audit tasks when Site walks or Quarterly audits is on. When that topic is off, keep those tasks here. The read has no exclusion filter, so drop them from its results: site walk and audit tasks are those the saved site walk or audit match selects; for proposal follow-ups, make the read that topic makes (`capsa_find_followup_actions` with `filters.sales_rep_ids` and `statuses: ["past_due", "overdue"]`) and drop only tasks whose task or opportunity appears in its results. A follow-up task on a teammate's opportunity is not in those results, so it stays here. Say how many were left out. | Today · top priority · late and over 7 days old |
| Proposal follow-ups | `capsa_find_followup_actions` with `filters.sales_rep_ids` and `statuses: ["past_due", "overdue"]`. It covers the follow-up schedule and tasks from automations that start when an opportunity enters Delivered. Do not count follow-ups by task subject. | Today · top priority · due today or overdue |
| Proactive follow-up ideas | `capsa_get_attention_queue` with `filters.account_owner_ids`; keep the reasons that ask for a customer touch. | This week · count only |

## Sales

| Topic | Read | Default cut |
| --- | --- | --- |
| Sales pace | `capsa_get_sales_pace` with `sales_group` and `filters.sales_rep_contact_ids`. Won against goal, share of month gone, close rate, open pipeline. | This week · count only · month to date |
| No recent proposal | `capsa_query_property_book` with `filters.account_owner_ids`: `sales.days_since_any_proposal` or `sales.days_since_penetration_proposal` (work-order proposals only), per the setting. The two can differ a lot because contract renewals count as proposals. | This week · count only · none in 90 days |
| Sales opportunities | `capsa_get_attention_queue` with `filters.account_owner_ids`, or property context, for properties with low work-order spend against their contract. | This week · count only |

## Notes from live runs

- A whole property book can be a large result. Page it, or save it and filter
  with a script.
- `capsa_query_tasks_and_issues` with `options_for` (category, rule,
  schedule) must be called without filters.
- For one-time visits, setup lists service types with
  `capsa_list_upcoming_visit_filter_options` and saves the ids of those that
  are not contract work (not routine maintenance or fixed-payment services).
- When several sales groups exist, `capsa_get_sales_pace` asks which one;
  setup stores the answer.
- Completed and moved visits come from the company's own automation alerts.
  Which rules are on varies by company, so the preview shows what is missing.
- Capsa data can be up to 24 hours old. Say so on the page.
