# Account manager brief — topic catalog

The menu for setup step 2 and the read recipe for each run. Each topic lists
the tool, how to cut it, and its default. Ids in calls are the person's own
(account owner id, sales rep contact id). Tool inputs can change; check
`capsa_describe_tool` when a call is refused.

**Whose work.** When setup chose "only work assigned to me", add
`filters.assignee: "me"` to every `capsa_query_tasks_and_issues` read (site
walks, audits, overdue tasks and issues). "Everything on my properties" leaves
`assignee` out, which includes teammates' tasks on those properties.

Back to the [skill](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/account-manager-brief/SKILL.md).

## Clients and money

| Topic | Read | Default cut |
| --- | --- | --- |
| Health getting worse | `capsa_query_property_book` with `filters.health_changes` (`category` financial and/or relationship, per the setting; `from_date` yesterday, `through_date` today). Keep rows whose status got worse (`previous_status` → `status`). Each row's `plan_status` says whether a plan is linked yet. | Today · top priority · since yesterday |
| Red with no plan | `capsa_query_property_book` rows where financial or relationship health is red and that health's `plan_status` is `no_linked_task`. The plan is the task or issue linked to the health concern in Capsa; see Health plans in the skill. Use `capsa_get_property_health` for the detail. | Today · top priority · any red property |
| Past-due money | `capsa_query_property_book` rows with `ar_late_outstanding` above zero; cut by `ar_weighted_days_past_due` (or a `metric_filters` condition). The cut is an average age, not an aging bucket: label the amount as the late balance on accounts averaging over the threshold, never as money over N days late. | This week · top priority · average over 30 days late |
| Renewals coming up | `capsa_find_renewals` with a `renewal_window` from today forward. Flag contracts whose renewal is not Won. When the result warns of possible duplicates, show each opportunity separately. | This week · top priority · within 45 days |

## Field and crews

| Topic | Read | Default cut |
| --- | --- | --- |
| What crews flagged | `capsa_query_crew_visit_notes` with `account_owner_id` and a date range. | Today · top priority · yesterday and today |
| Crew follow-ups still open | `capsa_query_visit_note_followups` with `account_owner_id` (open and needs review by default). Oldest first. | Today · top priority · all open |
| Recently completed work | `capsa_list_updates` (`scope: all`, `status: all`, the person's `property_ids`) — alerts from the company's work-completed automation rule. | Today · count only · completed yesterday |
| Visits moved or removed | The same `capsa_list_updates` read — alerts from rules for rescheduled or removed visits. Without such a rule, show a setup gap. | Today · top priority · moved one day or more |
| Upcoming visits | `capsa_find_upcoming_visits` with `account_owner_ids` and `lookahead_days`. For one-time work only, leave out contract visits (routine maintenance services, fixed-payment invoicing). | This week · count only · next 7 days |
| Site walks due | `capsa_query_tasks_and_issues` matched to the chosen setting (`category`, `subject` contains, or `schedule_ids`), open and due by the end of the week. | This week · top priority · due or overdue |
| Quarterly audits | `capsa_query_tasks_and_issues` matched to the audit setting with `statuses: ["completed"]` and `completed.from` the first day of the quarter. Compare the property ids it returns with the property book; properties missing from it have no completed audit this quarter. Open audit tasks due this week are a separate count. | This week · top priority · not done this quarter |

## Work and follow-ups

| Topic | Read | Default cut |
| --- | --- | --- |
| Overdue tasks and issues | `capsa_query_tasks_and_issues` with `statuses: ["open"]`, `due.through` yesterday and `created.through` N days ago. Leave out proposal follow-up tasks; they belong to the next topic. | Today · top priority · late and over 7 days old |
| Proposal follow-ups | `capsa_find_followup_actions` with `filters.sales_rep_ids` and `statuses: ["past_due", "overdue"]`. It covers the follow-up schedule and tasks from automations that start when an opportunity enters Delivered. Do not count follow-ups by task subject. | Today · top priority · due today or overdue |
| Proactive follow-up ideas | `capsa_get_attention_queue` for the person's book; keep the reasons that ask for a customer touch. | This week · count only |

## Sales

| Topic | Read | Default cut |
| --- | --- | --- |
| Sales pace | `capsa_get_sales_pace` with `sales_group` and `filters.sales_rep_contact_ids`. Won against goal, share of month gone, close rate, open pipeline. | This week · count only · month to date |
| No recent proposal | `capsa_query_property_book` `sales.days_since_any_proposal` or `sales.days_since_penetration_proposal` (work-order proposals only), per the setting. The two can differ a lot because contract renewals count as proposals. | This week · count only · none in 90 days |
| Sales opportunities | `capsa_get_attention_queue` or property context for properties with low work-order spend against their contract. | This week · count only |

## Notes from live runs

- A whole property book can be a large result. Page it, or save it and filter
  with a script.
- `capsa_query_tasks_and_issues` with `options_for` (category, rule,
  schedule) must be called without filters.
- When several sales groups exist, `capsa_get_sales_pace` asks which one;
  setup stores the answer.
- Completed and moved visits come from the company's own automation alerts.
  Which rules are on varies by company, so the preview shows what is missing.
- Capsa data can be up to 24 hours old. Say so on the page.
