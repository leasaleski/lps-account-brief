# LPS account brief

A Claude skill that builds a **Sumble × {your company}** account brief: one HTML page
with account scoring, top-10 deep dives, events and inbound enrichment, built from
your own Sumble ICP and account list. Every fact links back to sumble.com.

See [skills/lps-account-brief/README.md](skills/lps-account-brief/README.md) for what
it does and what it needs.

## Install in Claude Code

```
/plugin marketplace add leasaleski/lps-account-brief
/plugin install lps-account-brief@lps
```

Then ask Claude to "build my LPS account brief".

## Use with other agents

Copy `skills/lps-account-brief/` into your agent's skills folder (for Codex,
`~/.codex/skills/`).
