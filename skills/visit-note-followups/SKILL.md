---
name: visit-note-followups
description: Review AI crew visit follow-ups against open Aspire Activities on the same property. Recommend linking a task or issue, creating one, resolving the follow-up, or dismissing it. Save only confirmed decisions.
---

# Review visit-note follow-ups

Use this skill when an account manager needs to act on crew observations without
opening duplicate tasks or issues. Any agent with the Capsa connector can use
the workflow. Read Configuration first.

## Required connected apps

Use Capsa Property Context and Aspire Records with access to Activities.
Check available tools and fields on this connection. **Manage visit-note
follow-ups** allows confirmed changes. Creating an Aspire Task or Issue needs
its own permission. A resolution note also needs permission to save property notes.

## Configuration

Use a property ID or property account owner ID, the evidence date range and
whether to include older single-source suggestions. Accept these from the
person or a saved skill configuration. Resolve names to IDs first. Scope
ownership to properties. Any teammate may own a relevant activity.

## Workflow

1. Call `capsa_query_visit_note_followups` with the scope and optional
   `start_date`, `end_date`, `include_stale`. Follow every page before saving.
   The default statuses are `open` and `needs_review`. For already tracked
   actions use `task_created` (covers issues too) and `note_created`. Check
   `resolved` and `dismissed` when a concern appears to have returned.
2. Group by property and follow-up ID. Read the latest visit, running summary
   and dated timeline. Use `capsa_query_crew_visit_notes` for ticket evidence
   and original note IDs. Multiple work tickets can support one action.
   A completed work ticket alone cannot prove the concern was fixed.
3. Look up open **Activities** once per property, across assignees and without
   the visit date filter. Use `capsa_find_aspire_records` with the following
   example, substituting the property ID and using permitted fields.

   ```json
   {
     "resource": "Activities",
     "purpose": "Check open tasks and issues for this property's visit follow-ups",
     "fields": ["ActivityID", "PropertyID", "ActivityType", "Subject", "Status", "CompleteDate", "OpportunityID", "WorkTicketID"],
     "filters": [
       {"field": "PropertyID", "operator": "equals", "value": 42},
       {"field": "ActivityType", "operator": "in", "values": ["Task", "Issue"]},
       {"field": "CompleteDate", "operator": "is_null"}
     ],
     "page_size": 50
   }
   ```

   Follow all pages. Exclude Completed status even with an empty completion
   date. Inspect notes, assignment and due date where available. Keep an
   uncertain status for human review. Work tickets document field work.
   Tasks and issues are Activities.
4. Compare the requested action, asset, location and dates. A job or ticket
   match strengthens the case. Similar wording alone is weak evidence.
   Check later visits or completed activities for explicit evidence of the
   same repair. Group repeated observations before proposing a single creation.

   | Evidence | Recommendation |
   | --- | --- |
   | Same open task or issue | Link its activity ID. Explain what matches and show owner and due date if known. |
   | Untracked problem needing investigation or correction | Create an issue under company policy. |
   | Untracked, specific next step | Create a task with an owner and due date. |
   | Later evidence confirms completion or the person confirms it | Resolve the Capsa follow-up. Flag any open Aspire activity separately. |
   | Invalid suggestion or explicitly out of scope | Dismiss with the person's reason. |
   | Multiple candidates, missing access or conflicting evidence | Leave open. Show the conflict and ask for the missing decision. |

5. Present the property, job, dated evidence, candidate activity IDs,
   recommendation and any uncertainty. Use `capsa_prepare_visit_note_action`
   with the returned `property_id`, `job_number`, `follow_up_id` and one action.
   Use `link` with `activity_id`, `dismiss` with `reason`, or `resolve` with an
   optional authorized `resolution_note`. For `create_task` or `create_issue`,
   check `capsa_get_work_creation_options` and provide `record` in the shape
   of `capsa_prepare_aspire_record`. Include source evidence. Review the actual
   destination, work type, subject, people, due date and warnings with the person.
6. After explicit confirmation of that exact review, call
   `capsa_save_visit_note_action` with its `proposal_token` and `confirmed: true`.
   Report the receipt and IDs. Re-read the resulting status. Recheck open
   activities before the next creation on that property.

## Stop rules

- Incomplete access or paging means coverage is unknown. Never report that
  no matching activity exists or create one on that basis.
- With read-only access, stop at recommendations. Never close an Aspire
  activity when resolving a Capsa follow-up.
- If evidence changes, review it again. If creation succeeds but linking fails,
  use the returned ID to link once visible. If the outcome is uncertain,
  reconcile both sources before retrying. Never create a replacement to repair a link.

## Example user prompt

> Review yesterday's crew notes on my properties. Check for existing tasks and issues first.

## Example agent output

> Cedar Court · Job 18 · May 4 · Ticket 81. The crew recommended removing the
> dead maple by the east gate. Open issue 27 names the same tree and location.
> Pat owns it, due May 7. I recommend linking issue 27. The removal is still
> outstanding. Nothing has been saved.
