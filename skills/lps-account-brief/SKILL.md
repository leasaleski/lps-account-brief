---
name: lps-account-brief
description: "Build a Sumble account brief for your own company: score your Sumble account list against your ICP, deep-dive the top 10 accounts with your own CRM, email and call history, list upcoming events, and enrich inbound emails. Every fact links back to its source. Use for build my LPS account brief, score my list and deep dive the top 10, or refresh my brief."
---

# LPS account brief

Builds one self-contained HTML page: **Sumble × {company}**, where {company} is the
company of whoever runs the skill. Four tabs:

1. **Account scoring**: every account on their list, ranked with levers built from
   *their* ICP, plus the Sumble score as the timing signal.
2. **Deep dives**: the top 10 net-new accounts, each with Overview (why anything, why
   now, why {company}, active initiatives and owners), Financials, Doors & teams, Org
   chart, and Contacts & outreach.
3. **Events**: upcoming events where accounts on the list sponsor, speak or attend.
4. **Inbound enrichment**: paste an email, get the person, account, score, active
   initiatives, routing and recommended people to reach out to.

Every run also pulls the runner's **own internal history** with each account: call
recordings (Gong, Granola, Fireflies), email (Gmail, Outlook) and CRM records and notes
(Salesforce, HubSpot). That shows up as "Where we stand" on each deep dive, an "Our
history" tab, CRM owner and tags in scoring, and past conversations on inbound.

Every number, name and claim on the page carries a link the reader can hover: a
sumble.com page for Sumble data, or the call, email or CRM record for internal
history. **No fact goes on the page without a URL from a tool response.**

Write to the user in plain language. Keep updates to one line each.

## Requirements

- **Sumble MCP.** If it isn't connected, stop and point the user to
  https://docs.sumble.com/api/mcp, then ask them to re-run the skill.
- **Python 3** (stdlib only) to run `scripts/brief.py`.
- **A Sumble API key** for lists over 50 accounts (see Step 4). Optional below that.
- **The runner's own connectors** for calls, email and CRM. None is required, but
  Step 5 checks for them on every run and asks once for anything missing.

`{skill_dir}` is this folder. Work in `sumble_brief/{company-slug}/` under the
current directory (`{work}` below). Run every script with `python3` and absolute
paths, one simple command per shell call: no `cd`, `&&`, pipes or redirection.

## Step 1: Who is running this

Call these two in parallel (both free):

- `GetAccountInformation` → the runner's email.
- `GetMyCompanyProfile` → their company name and ICP.

The company name is `data.company_name`. If `data` is null, call `GetCompanyProfile`
with the email's domain and use its `company_name`; failing that, title-case the
domain. This name fills the header **Sumble × {company}** and the "Why {company}"
column. A Sumble employee gets a header that just says "Sumble".

Save the profile to `{work}/profile.json`. Keep only `data.company_name`,
`data.overview`, `data.products`, `data.sales_plays`, `data.technologies` (`slug`,
`name`, `tier`, `tech_category`), `data.job_functions` and `data.projects`, wrapped
as `{"data": {...}}`.

If the profile has no technologies, job functions or projects, tell the user in one
line that scoring falls back to the Sumble score until they set an ICP at
https://sumble.com/account/alert-prompts, and carry on.

## Step 2: Turn their ICP into scoring levers

```bash
python3 {skill_dir}/scripts/brief.py plan --profile {work}/profile.json --out {work}/plan.json
```

This builds the enrichment request from their ICP:

| Lever | Category | From the profile |
|---|---|---|
| Competitor in stack | ICP fit | technologies tagged legacy or modern competitor |
| Complementary tech | ICP fit | every other listed technology |
| Buyer personas | ICP fit | key job functions (people count) |
| ICP projects | ICP fit | key projects (job posts) |
| Sumble score | Timing | `sumble_score` for their ICP |
| Persona hiring (90 days) | Timing | job posts for the key job functions |
| Project momentum (90 days) | Timing | job posts naming the key projects |
| Recent funding | Timing | last round within 12 or 24 months |

Show the user their ICP filters in one short list (competitors, complementary tech,
personas, projects) so they can see what the levers score against.

If a later call fails with 400 on a job function or project name, check it with
`LookupJobTitles` or `LookupProjects`, remove the bad value from the profile file,
and re-run `plan`.

## Step 3: Pick the account list

Call `ListOrganizationLists`. Default to the `group` list (their territory synced
from CRM). If there is none, or there are several plausible user lists, ask once
which list to use, showing each list's name and size. The user can also paste
accounts instead; save them with `CreateOrganizationList` + `AddOrganizationsToList`
only if they agree.

Cost check: accounts × `credits_per_account_estimate` (printed by `plan`, about 24).
If the total is over 500 credits, state it and wait for a yes before Step 4.

## Step 4: Score the list

**Preferred (any size): the REST fetch.** One paged call, results go to a file, not
into the chat.

1. Check for a saved key: `python3 {skill_dir}/scripts/brief.py set-key`. If it
   reports a saved key, move on. If not, tell the user their key is at
   https://sumble.com/account and ask them to run that same command themselves
   (prefix with `!` in Claude Code) so the key never appears in the chat.
2. Fetch:
   ```bash
   python3 {skill_dir}/scripts/brief.py fetch --plan {work}/plan.json --list-id {list_id} --out {work}/enrich.json
   ```
   If it fails with `HTTP 401`, the key is wrong or expired: ask the user to run
   `set-key --force`.

**Fallback (50 accounts or fewer, no key):** call `GetOrganizationList` for
`account_status`, then `FindMatchAndEnrichOrganizations` in batches of 25 ids with
`attributes` and `entities` exactly as `plan` printed them. Save each response to
`{work}/enrich-N.json`. To keep the files small, drop every null field, but keep
each entity's metric value **and** its `*_url` field: those URLs are the sources.
Save the list response (just `list_info` and each org's `id` + `account_status`) to
`{work}/list.json`.

Then score:

```bash
python3 {skill_dir}/scripts/brief.py score --profile {work}/profile.json --plan {work}/plan.json --enrich {work}/enrich.json --list-id {list_id} --list-name "{list name}" --email {email} --out {work}/brief.json
```

(Fallback: pass `--list {work}/list.json` and every `enrich-N.json` after
`--enrich`.) It prints the company name, tier cutoffs and the top 10 net-new
accounts for Steps 5 and 6. Existing customers are penalized, not removed.

## Step 5: Pull your internal history (every run)

Do this on every run, including refreshes. Everything here is **read-only**: never
send, draft, edit, log or create anything in these systems.

### 5a. See what's connected

Look for the runner's tools by category. Search your available and deferred tools for
these names (in Claude Code, `ToolSearch` with each keyword), and run `sf org list`
to check for the Salesforce CLI.

| Category | Look for | If it's missing, ask for |
|---|---|---|
| Call recordings | Gong, Granola, Fireflies, Chorus, Otter | notes or transcripts from recent calls |
| Email | Gmail, Outlook | forwarded threads with the accounts |
| CRM | Salesforce (MCP or `sf` CLI), HubSpot | a CSV export of accounts, opportunities and activity |

Tell the user in one line what you found by name. Then ask **once** about the missing
categories, offering both options: connect it, or paste or upload the item in the last
column. Don't wait if they skip it. Record what you actually checked, for `--sources`
in Step 9 (for example `"Salesforce, Gmail, Granola"`).

### 5b. CRM for the whole list

One pass covers every account on the list. `GetOrganizationList` returns a `crm_url`
per account when the runner's CRM is linked to Sumble; the record id is in that URL.

- **Salesforce CLI**: `sf data query -o {org} --json --query "SELECT Id, Name,
  Website, Owner.Name, LastActivityDate, (SELECT Id, Name, StageName, Amount,
  CloseDate, IsClosed, Owner.Name FROM Opportunities ORDER BY CloseDate DESC LIMIT 5)
  FROM Account WHERE Id IN (...)"`. Match by `Website` when there are no ids. If every
  command fails with a DNS error, set `SFDX_DISABLE_DNS_CHECK=true`.
- **Salesforce MCP**: `discover` a recipe for querying accounts with their
  opportunities, `describe` it, then `dispatch_readonly`.
- **HubSpot**: companies by domain, with their deals and owner.

Write `{work}/crm.json`: one row per matched account with `name`, `domain`, `owner`,
`stage` (open opportunities in a few words), `openPipeline`, `lastTouch`,
`closedLost` (true if the only deals were lost) and `url` (the account record).

### 5c. History for the top accounts

For each account going into the deep dives (the top 10 from Step 4), and any inbound
email the user names, look back 12 months:

- **Calls.** Gong: calls with the account, 5 most recent, using its summary and key
  points. Granola: `search_meetings` with the account's email domain as `participant`,
  then its name in `keywords`; read hits with `get_meetings`, and check specifics with
  `search_transcripts`. Fireflies: search the account name. Set `type: "call"` for
  calls with the account and `type: "meeting"` for internal meetings about it.
- **Email.** Gmail `search_threads` with `(from:{domain} OR to:{domain})
  newer_than:365d`, 10 threads, `THREAD_VIEW_SUMMARY`. Use the thread's `viewUrl`, or
  `https://mail.google.com/mail/u/0/#all/{threadId}`. Outlook: the same search.
- **CRM activity.** The account's 10 most recent tasks, events and notes, plus each
  open opportunity's next step.

Write `{work}/internal/{slug}.json` (shape in `references/data-contract.md`):

- `summary`: 2 or 3 sentences on where things stand: who owns it, what happened last,
  what's open, what's been lost before.
- `status`, `opportunities`, `calls` (each with 1 to 3 paraphrased `takeaways`),
  `emails` (subject and who, no body text), `notes`, and `contacts` (people already
  talked to).
- Every item has `src.kind` (`gong`, `granola`, `fireflies`, `gmail`, `outlook`,
  `salesforce`, `hubspot`) and `src.url`. Drop anything without a link.
- Paraphrase. Don't paste transcripts or email bodies, and leave out personal,
  HR or unrelated content.

### 5d. Use it in the deep dives

In Step 6, internal history can support **Why now** (an open opportunity, a recent
reply, a champion), and it changes the advice: in **Doors & teams** and **Contacts**,
say who has already been contacted and start from people with a relationship. For a
lost deal, the why-now should say what has changed since. Internal items cite their
own `src.kind` source.

## Step 6: Deep-dive the top 10

Budget about 80 to 120 credits per account. State the total before starting.
For each account `id` from Step 4, gather (run independent calls in parallel):

| Call | Feeds |
|---|---|
| `GetOrganizationSignals(organization_id)` | why now, recent activity, people who just moved |
| `FindMatchAndEnrichJobs` with `organization_ids=[id]`, query on their ICP projects or technologies `AND hiring_period EQ '6mo'`, attributes `posted_date`, `projects`, `teams`, limit 8 | active initiatives (the `projects[].goal` text), evidence, team |
| `FindMatchAndEnrichTeams` with `organization_ids=[id]`, query on their key job functions or technologies `AND hiring_period EQ '6mo'`, attributes `jobs_count`, `related_people` 2 per team with `job_title`, limit 4 | doors & teams |
| `SearchPeople` with `organization_ids=[id]`, a one-sentence description of their buyer personas, attributes `job_title`, `job_level`, limit 8 | org chart, contacts, initiative owners |
| `FindMatchAndEnrichOrganizations` for the one id with `total_employees`, `revenue`, `revenue_status`, `revenue_sources` | financials (skip quietly on a 402: revenue needs a paid plan) |

Optional, when the org chart is thin: `FindMatchAndEnrichPeople` with the top 2
people's `person_id` and `related_people: {"direction": ["managers"]}`.

Write `{work}/deep/{slug}.json` per account following
`references/data-contract.md`. Rules:

- **Why anything**: what keeps hurting if they change nothing, from job-post text,
  team size or stack sprawl.
- **Why now**: dated changes from the last 6 months (signals, new leaders, new
  postings).
- **Why {company}**: where the runner's product meets something the account already
  runs or is building. Use the profile's `products` and `sales_plays` for the
  {company} side and a Sumble fact for the account side.
- **Initiatives**: one per distinct project goal. Owner = the most senior matching
  person from `SearchPeople`, or `null` if none is credible.
- **Doors & teams**: 3 teams, best first, each tied to one initiative by name.
- **Org chart**: one root, 5 to 9 people, roles `Buyer`, `Champion`, `Influencer`
  where they fit. Set `orgNote` to say reporting lines are inferred.
- Every item carries `src.url` copied from the tool response (`sumble_url`,
  `*_url`, `source_data_url`). If you have no URL for a claim, drop the claim.

## Step 7: Events

Call `SearchEvents` with `filter: {"account_list_ids": [list_id], "period":
"upcoming"}`, `limit` 25. Keep events where a sponsor or speaker belongs to an
account on the list (`organization.organization_lists` includes the list). Write
`{work}/events.json`: name, date, city, type, `url` (the event `sumble_url`), and
per account its name, role (sponsor tier, speaker count), people count and a `src`.
Add a one-line `play` per event grounded in the scoring tier (customer reference,
tier A meeting, and so on).

## Step 8: Inbound

The page matches any email whose domain belongs to an account on the list, with no
extra calls. To recognize specific people, write `{work}/inbound.json` with
`{"people": {"email": {name, title, dept, seniority, started, pid, url}}}`. Don't
reveal emails just for this (10 credits each); use ones the user gives you.

**Follow-up: "enrich name@company.com".** Run Step 5c for that person (their calls and email threads go in the person's
`history`), then call `FindMatchAndEnrichPeople` with
`people: [{"email": ...}]` (20 credits when it resolves) and attributes
`job_title`, `job_function`, `job_level`, `current_employer`. Add the person to
`inbound.json`. If their company isn't on the list, add it with
`FindMatchAndEnrichOrganizations` and re-run Step 4. Then rebuild and republish.

## Step 9: Build and publish

```bash
python3 {skill_dir}/scripts/brief.py build --brief {work}/brief.json --deep-dir {work}/deep --events {work}/events.json --inbound {work}/inbound.json --crm {work}/crm.json --internal-dir {work}/internal --sources "{sources checked}" --out {work}/sumble-brief.html
```

Leave out any file you skipped. `--crm` sets account owners and adds the tags "Open
opportunity", "Closed lost before" and "Talked in last 90 days" (as 0% levers the user
can turn up). Fix every `warning:` line
the build prints (each one is a claim without a source) and rebuild.

**Internal history makes the page confidential.** It carries a visible "Includes
internal notes" label. Share it only inside the runner's company: never to a public
link, and never to the account itself.

Publish, in this order of preference:

1. **Claude with the Artifact tool**: publish `{work}/sumble-brief.html` as an
   artifact (private by default) and give the link. Remind the user not to share it
   outside their company.
2. **Share inside Sumble**: `StartHtmlPageUpload`. Suggest slug `{company-slug}-brief`
   and the runner's own email domain as the audience (never another company's), get the user's OK on both, then
   run the curl command it returns.
3. **Otherwise**: give the absolute path to open in a browser.

Close with three lines: the link, how many accounts were scored and how many deep
dives were built, and credits used.

## Refresh

"Refresh my brief": re-run Steps 4, 5 and 9 with the same `{work}` folder. Internal
history is always pulled again, since it changes fastest. Deep dives and events are
kept; re-run Step 6 only for accounts that newly entered the top 10.

## Page conventions

The template (`assets/brief-template.html`) already follows Sumble's brand: white
page, Sumble greens, no eyebrow labels. Don't edit it per run; all content goes
through `brief.json`. `assets/example-brief.json` builds a fully filled example
(`example: true` adds an "Example data" label and generated placeholder deep dives).
