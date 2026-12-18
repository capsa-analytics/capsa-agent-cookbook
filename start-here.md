# Start here

You've connected the **Capsa MCP connector**. Capsa gives an agent operational
business context — outstanding proposal follow-ups, upcoming scheduled visits,
property and active-job context, renewals, Scorecard questions, and property
analytics — organized along named dimensions, and (where enabled) records
approved writes: follow-up completion, a confirmed Command Center property note
saved from your meeting notes, a property's Command Center budget items,
draft price increase recommendations, and confirmed responses on a person's automation alerts. Authorized
super admins can also review and change teammate permissions
through an exact preview and confirmation. Capsa doesn't send email or take external
actions; your agent does that through *other* connected tools, after you approve.

**If you do one thing:** use the [cookbook index](INDEX.md) to pick the one
recipe relevant to your task. Load [capsa-orientation](skills/capsa-orientation/)
once when new to Capsa or when approval rules are unclear.

## What can I actually do? — things to try

Say these in plain language; the agent works out the rest. What's available depends
on what's enabled for your connection — if something isn't, the agent will tell you
(it checks with `capsa_list_capabilities` first).

**Start here: your role brief**
- "Set up my account manager brief from the Capsa cookbook." A guided setup
  picks what you care about, previews the brief on your live data, then delivers
  it each morning to a private page, and optionally to your email.
- "Set up my production manager brief from the Capsa cookbook."
- "Set up my leadership brief for my team from the Capsa cookbook."

**Proposal follow-ups**
- "What proposal follow-ups are due this week?"
- "Draft follow-up emails for my outstanding proposals and let me review each
  before anything sends."
- "Show follow-ups for a given sales rep, and mark the ones I've already handled as
  done."

**Upcoming visits**
- "What visits are coming up in the next 7 days?"
- "Find this week's chemical-application visits and draft a heads-up to each
  property contact."

**Property context**
- "Pull the context on Maple Ridge HOA before I call them."
- "Which of my properties are up for renewal with low satisfaction?"
- "Summarize this quarter's sales for a given account owner's book."

**Morning triage**
- "Good morning — what needs my attention today across my properties?"
- "Which properties are under 20% penetration with a healthy margin — good
  upsell candidates?"

**Active jobs**
- "Walk the Kansas City WIP job book with me — anything where margin's
  slipping before we close out the month?"
- "Give me the full picture on job 55123: tickets, crew, billing, and open
  issues."

**Scorecard questions**
- "How did proposal close rate trend by branch, month by month, last quarter?"
- "Which service types drove the most work-order revenue this year — and show
  me the rows behind the top one."

**Property analytics**
- "Which properties in the Northgate branch had under 15% enhancement
  penetration last year?"
- "Rank my account owners' books by property profitability for the trailing
  twelve months."

**Numbers questions and specific records** (Aspire records, when enabled)
- "What materials did we spend the most on this year, and how have unit prices
  changed since last year?"
- "Which sales reps' completed work orders came in closest to the estimated
  margin?" — the agent confirms dates and which jobs count before computing.
- "Build us a 12-month revenue forecast for the Maintenance division and show
  me what it assumes — then what changes if we count Bidding proposals?"

**Budget planning**
- "Add a $4,800 irrigation retrofit to Maple Ridge HOA's 2027 budget — show me
  the exact item before you save it."

**Price recommendations**
- "Draft a 6% price increase recommendation for Maple Ridge HOA's maintenance
  contract, effective at renewal — as a draft for the team to review."

**Teammate permissions (super admins with the management grant)**
- "Explain Avery Stone's current access and where it comes from."
- "Recommend the smallest role or direct-grant change for Avery's job; show
  me the exact before/after and don't apply it until I approve."

**Alerts and responses**
- "What alerts are open for me, and what's expected of me?"
- "Help me clear my open alerts — propose a response for each and let me
  confirm before you record anything."

**Renewals**
- "Which of my renewals starting next quarter need attention first?"
- "Which prior contracts have no renewal started yet?"
- "How did the Maple Ridge contract actually perform before I re-price it?"

**Meeting notes → Command Center**
- "Summarize my last call and save the recap to that property in Capsa — let me
  confirm the property first."
- "The contact from this meeting manages a few sites; which property should this
  note go on?"

**When a name is ambiguous**
- "Look up Tori Nash." — Capsa data spans people *and* places, so the agent checks
  whether you mean a sales rep, an account owner, or a property, and asks if it's
  unsure rather than guessing.

> Flagship workflows (follow-up email batches, sensitive-visit notices) ship as
> installable skills — see **[skills/](skills/)**. For the full map of every
> capability, see **[reference/](reference/)**.

## The loop every Capsa task follows

1. **Orient** — discover what is enabled when needed (`capsa_list_capabilities`
   for a broad overview, `capsa_describe_capability` for one capability); do not
   repeat broad discovery before every tool call.
2. **Resolve** — turn names into dimensions/IDs before querying; ask when a name
   matches more than one dimension.
3. **Act** — draft anything outbound for your review; send only after you approve.
4. **Record** — mark work done only on evidence (a real send, your confirmation),
   never on intent.
5. **Log** — if a request can't be satisfied, offer to record the gap with
   `capsa_log_feature_request`; with the user's OK, log a concise, redacted
   description — that's how the Capsa team sees what to build next.

## The safety contract

- **Approval before send** — nothing external goes out without your approval.
- **Review before permission changes** — a super admin sees the exact person,
  access gained and lost, and warnings before approving a live change.
- **Review, then save** — every Capsa write is two steps: Capsa reviews the exact
  change (nothing is saved), shows it to you, and saves only what you confirm.
  Claude asks once when Capsa reviews a change and again when it saves it. A
  review never changes your records. To approve only the save, set the Capsa tools
  named Preview, Review or Prepare to "Always allow" in Capsa's tool permissions;
  keep every other Capsa tool set to ask.
- **Evidence before completion** — record done only after send evidence or your
  confirmation; a draft is not a send.
- **No invented data** — no value, ID, or fact the tools didn't return.
- **Freshness** — Capsa data can be up to 24 hours old; the agent flags that for
  time-sensitive calls.

## Use this in your agent

Three ways, all built on the same orientation skill:

- **Install it** — add the
  **[capsa-orientation skill](skills/capsa-orientation/)** to a framework that
  supports skills (e.g. Claude Code).
- **Copy it** — lift the body of that skill into your agent's system prompt.
- **Fetch it** — point an agent at this repo via the connector's
  `capsa_discover_recipes` and let it pull what it needs.

The orientation skill is **discovery-first** on purpose: it tells the agent to ask
the connector what's enabled rather than trusting a hardcoded list, so it keeps
working as Capsa ships new capabilities. Re-pull it when you upgrade.
