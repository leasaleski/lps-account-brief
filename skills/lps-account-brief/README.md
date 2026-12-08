# LPS account brief

One HTML page, **Sumble × {your company}**, built for whoever runs the skill:

- **Account scoring**: your Sumble account list, ranked with sliders set from your ICP
  (competitors, complementary tech, buyer personas, projects) and the Sumble score.
- **Deep dives**: the top 10 net-new accounts with why anything, why now, why you,
  active initiatives and owners, financials, teams to reach, org chart and contacts.
- **Events**: upcoming events where your accounts sponsor or speak.
- **Our history**: on every run, pulls your calls (Gong, Granola, Fireflies), email
  (Gmail, Outlook) and CRM records (Salesforce, HubSpot) for each top account.
- **Inbound enrichment**: paste an email, get person, account, score, initiatives and
  who to reach.

Every fact on the page links back to its source: sumble.com, or the call, email or CRM
record. Pages with internal history are marked "Includes internal notes"; keep them
inside your company.

Run it by asking your agent to "build my LPS account brief". You need the Sumble
MCP (https://docs.sumble.com/api/mcp) and, for lists over 50 accounts, a Sumble API
key from https://sumble.com/account.

Try the layout without any data:

```bash
python3 scripts/brief.py build --brief assets/example-brief.json --out example.html
```
