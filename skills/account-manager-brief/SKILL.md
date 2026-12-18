---
description: Set up, change or run a read-only daily brief of an account manager's own properties from the Capsa connector: health changes, red properties without a plan, late money, renewals, crew flags, visits, site walks and audits, overdue tasks, proposal follow-ups and sales pace. A guided setup previews it on live data, then delivers it to a private page (optionally an email to themselves) on a schedule. The account manager preset of the role brief.
---

# Account manager brief

This is the **role brief** with the **account manager** preset. Follow the base skill
for every step:

- **Base skill:** [role-brief/SKILL.md](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/role-brief/SKILL.md) (setup, each run,
  delivery, stop rules)
- **Preset:** [roles/account-manager.md](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/role-brief/roles/account-manager.md) (scope, default
  topics and cuts, default name)
- **Topic catalog:** [role-brief/TOPICS.md](https://github.com/capsa-analytics/capsa-agent-cookbook/blob/main/skills/role-brief/TOPICS.md)

Start setup at the base skill's Part A with the account manager preset already
chosen. Everything the preset does not say comes from the base, so a fix to
the base reaches every role brief.

Earlier versions kept the setup steps and topic catalog in this folder. They
now live in the base skill; a saved brief keeps working because its Topic
recipes are copied into its own instructions.

## Example user prompt

> "Set up my account manager brief from the Capsa cookbook."
