# Brief data contract

`scripts/brief.py score` writes `brief.json`. You write the deep dives, events and
inbound files; `scripts/brief.py build` merges them and injects everything into
`assets/brief-template.html`.

## Sources (`src`)

Every fact shown on the page can carry a source. The reader hovers it and gets a
popup with the page name, `detail`, `date` and an "Open on sumble.com" link.

```json
{"url": "https://sumble.com/l/job/EXAMPLEJOB01", "p": "job",
 "detail": "Data Platform Engineer posting", "date": "Posted Nov 21, 2026"}
```

- `url`: required in practice. Copy it from the tool response: `sumble_url`,
  `person_sumble_url`, any `*_url` metric field, or `source_data_url`.
- `p`: page type label shown in the popup. One of `overview`, `techs`, `jobs`, `job`,
  `people`, `person`, `teams`, `team`, `signals`, `event`, `trends`.
- `detail`, `date`: short, human-readable.

`build` prints a warning for every deep-dive claim, org-chart person and event
without a URL. Fix them all before publishing.

## Person

```json
{"name": "Jordan Rivera", "title": "VP of Revenue Operations",
 "url": "https://sumble.com/l/person/EXAMPLEPERSON1",
 "role": "Buyer | Champion | Influencer (optional)", "note": "Promoted last month (optional)",
 "team": "Revenue Operations (optional)", "children": []}
```

A grouping node with no person behind it may set `"group": true` and skip `url`.

## Deep dive: `deep/{slug}.json` (example: `deep/acme.json`)

```json
{
  "id": 12345,
  "slug": "acme",
  "deep": {
    "whyAnything": [{"t": "sentence", "src": {...}}],
    "whyNow":      [{"t": "sentence", "src": {...}}],
    "whyUs":       [{"t": "sentence", "src": {...}}],
    "initiatives": [{
      "name": "Warehouse migration",
      "stage": "Hiring | In flight | Pilot | Planning | Evaluating",
      "team": "Revenue Operations", "teamSrc": {...},
      "owner": Person or null,
      "evidence": "what the source says, in one line", "src": {...}
    }],
    "timeline": [{"date": "2026-12-03", "t": "what happened", "src": {...}}],
    "tech": [{"name": "Salesforce", "src": {...}}],
    "doors": [{
      "team": "Revenue Operations", "size": 14, "openRoles": 1,
      "initiative": "Warehouse migration",
      "leader": Person, "entry": Person,
      "why": "one or two sentences", "src": {...}
    }],
    "org": Person (the root, with children),
    "orgNote": "Reporting lines are inferred from titles and seniority.",
    "contacts": [Person + {"initiative": "...", "why": "...", "opener": "(optional)"}],
    "fin": {
      "founded": 2014, "ownership": "Public", "ticker": "GTLB",
      "totalEmployees": 2950, "growth12": 0.04,
      "revenue": 759000000, "revenueLabel": "$759M (FY2026)",
      "headcount": [12 monthly numbers, oldest first],
      "rounds": [{"date": "2021-05-15", "type": "Series E", "amount": 200000000, "lead": "", "src": {...}}],
      "src": {"revenue": {...}, "totalEmployees": {...}}
    }
  }
}
```

Everything is optional; the page hides what's missing. `fin` merges over the
funding fields `score` already pulled (employees, last round, amount, date, total
raised, valuation), so only add what's new.

Optional `inboundPeople` next to `deep` adds known emails for the inbound tab:
`{"name@company.com": {"name": "...", "title": "...", "dept": "...", "seniority": "VP",
"started": "2026-08", "pid": "71204"}}`.

## Events: `events.json`

```json
[{
  "id": "1234", "name": "Example Data Summit", "date": "2026-12-07",
  "city": "Austin, TX", "type": "Conference",
  "url": "https://sumble.com/events/1234",
  "accounts": [{"name": "Acme Corp", "role": "Gold sponsor", "people": 11, "src": {...}}],
  "play": "one line on what to do there"
}]
```

`accounts[].name` must match an account name in `brief.json` so the page can show
its tier.

## Inbound: `inbound.json`

```json
{"people": {"name@company.com": {"name": "", "title": "", "dept": "", "seniority": "",
  "started": "YYYY-MM", "pid": "", "url": ""}},
 "examples": ["name@company.com"]}
```

`examples` become one-click "Try" buttons. Leave it empty unless the user gives you
real addresses to show.

## What `score` produces (for reference)

- `customer`, `preparedFor`, `date`, `list`, `example: false`
- `icp`: `summary`, `source`, `editUrl`, `groups` (shown as "Your ICP filters" above
  the levers)
- `scoring`: `tiers` (A/B cutoffs at the 80th and 50th percentile of the default
  score), `categories` (ICP fit and Timing, each with signals: `key`, `label`,
  `weight`, `page`, `desc`), `attributes` (amplify or penalize by tag)
- `accounts[]`: `id`, `name`, `slug`, `domain`, `industry`, `employees`, `hq`,
  `crmUrl`, `tags`, `tagSrc`, `raw` (0 to 100 per signal: percentile within the
  list; the Sumble score as is), `rawSrc` (the metric's sumble.com URL and count),
  `fin`

## Internal sources

Internal items use the same `src` object with a `kind` instead of `p`:

```json
{"kind": "granola", "url": "https://notes.granola.ai/d/...", "detail": "Granola notes", "date": "Nov 24, 2026"}
```

`kind` is one of `gong`, `granola`, `fireflies`, `chorus`, `otter`, `gmail`, `outlook`,
`salesforce`, `hubspot`, `slack`, `notes`. The page underlines these in amber, labels
the popup "Internal source", and links to the record in that app.

## CRM rows: `crm.json`

One row per list account found in the runner's CRM:

```json
[{"name": "Acme Corp", "domain": "acme.com", "owner": "Jordan Rivera",
  "stage": "S2 (1 open opportunity)", "openPipeline": 60000, "lastTouch": "2026-11-03",
  "closedLost": false, "url": "https://yourorg.my.salesforce.com/lightning/r/Account/.../view",
  "kind": "salesforce"}]
```

Rows match accounts by `id`, `slug`, `domain` or exact `name`. Each match sets the
account owner, links the CRM record and adds the tags "Open opportunity", "Closed lost
before" or "Talked in last 90 days".

## Internal history: `internal/{slug}.json`

```json
{
  "slug": "acme",
  "internal": {
    "summary": "2 or 3 sentences: owner, last touch, what's open, what was lost.",
    "status": {"owner": "", "stage": "", "openPipeline": 60000, "lastTouch": "2026-11-03"},
    "opportunities": [{"name": "", "stage": "", "amount": 60000, "closeDate": "2026-12-31",
                       "owner": "", "src": {"kind": "salesforce", "url": ""}}],
    "calls": [{"type": "call | meeting", "date": "2026-11-24", "title": "", "who": "",
               "takeaways": ["paraphrased point"], "src": {"kind": "gong", "url": ""}}],
    "emails": [{"date": "2026-11-20", "title": "subject", "who": "from and to",
                "src": {"kind": "gmail", "url": ""}}],
    "notes": [{"type": "note | task", "date": "", "title": "", "who": "",
               "src": {"kind": "salesforce", "url": ""}}],
    "contacts": [{"name": "", "title": "", "lastTouch": "", "src": {"kind": "gmail", "url": ""}}]
  }
}
```

`type: "call"` is a conversation with the account; `type: "meeting"` is an internal
meeting about it, which doesn't count toward "Talked in last 90 days". `build` warns on
any internal item without `src.url`.

For inbound, a person in `inbound.json` may carry `history`: a list of
`{date, title, src}` for their own calls and threads.
