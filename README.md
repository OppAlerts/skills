# OppAlerts Link Building Tools: skills for AI agents

OppAlerts is a suite of link building tools for AI search visibility
and SEO. These skills give your AI agent the OppAlerts data for link
prospecting, brand monitoring, news monitoring, and PR research. They
connect the agent to your OppAlerts account, and they tell the agent
how to do the work. The same folder installs as a plugin in Claude
Code, Codex, Cursor, Gemini CLI, and Antigravity.

The agent searches the OppAlerts database of link prospects and news
mentions using your OppAlerts campaigns. A campaign holds your brand,
your competitors, your market, and the exact requirements of your
ideal opportunities, so you spend less time reviewing link and PR
prospects. Search by meaning, by words, or both, and filter prospects
by PageRank, opportunity score, and vector similarity to your market.

## Ask your agent to have OppAlerts help with

- Link prospecting: targeted link opportunities, including sites that
  link to your competitors but not to you.
- Brand monitoring: pages that name your brand and do not link to your
  site.
- News monitoring: new news, blog, and podcast coverage of your market.
- PR research: pages of one opportunity type, such as guest posts or
  podcast guests.
- Backlinks and PageRank: who links to a site, and the site's PageRank
  month by month.
- Site contacts: email addresses, phone numbers, and social accounts.
- AI search visibility: the sites that AI models name when people ask
  who to use in your market.

## What you need

An OppAlerts account, free or paid. Sign up at https://oppalerts.com or
https://oppalerts.com/free-account.

## Install

### Skills only, for any agent that reads Agent Skills

```
npx skills add OppAlerts/skills
```

The skills use the OppAlerts MCP server. Add the server to your agent
too: see "Any other MCP client" below.

### Claude Code

```
/plugin marketplace add OppAlerts/skills
/plugin install oppalerts@oppalerts
```

### Codex

```
codex plugin marketplace add OppAlerts/skills
codex plugin add oppalerts@oppalerts
```

### Gemini CLI

```
gemini extensions install https://github.com/OppAlerts/skills
```

### Any other MCP client

Add a remote MCP server with this address, and sign in when the browser
opens:

```
https://mcp.oppalerts.com/mcp
```

## How it connects

The plugin uses the OppAlerts MCP server at `https://mcp.oppalerts.com/mcp`.
The first time the agent uses it, your browser opens. You sign in to
OppAlerts and give the agent its permissions. The agent never sees your
password. No token goes into a file.

You can remove those permissions at any time on the API & MCP Tokens
page of your OppAlerts account.

## The skills

Each folder in `skills/` holds 1 skill. A skill tells the agent how to do
one task with the OppAlerts tools.

## Help

- Documentation: https://oppalerts.com/docs/
- Setup guide for AI agents: https://oppalerts.com/agents
- Contact: https://oppalerts.com/contact

## License

MIT. See `LICENSE`.
