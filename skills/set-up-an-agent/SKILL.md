---
name: set-up-an-agent
description: Check the OppAlerts connection in the agent. List the account's campaigns and remaining calls. Briefly explain how OppAlerts works and what to ask next. Runs no searches and makes no changes. Use for a first session or questions about connecting OppAlerts, what it can do, campaigns, or remaining searches. Use for help after sign-in, permission, or limit errors.
---

# Set Up an Agent

## Goal

Write a short welcome, like an introductory email. Confirm that the OppAlerts
tools work and explain what the account has, how OppAlerts works, and what the
user can ask for next. Leave the account as it is and check the connection
without running a search.

## Steps

1. Call `campaigns_list`. It returns the ID, label, state, finalization
   status, and research progress for every campaign in the account.
2. Call `account_calls_left`. The response shows the remaining index searches
   in `index_searches`, the remaining calls for each other tool in `tools`,
   and the next reset time in `resets_at` (UTC). If `unlimited` is true, the
   account has no daily limits.
3. Write the welcome. Keep it short:
   - The campaigns, by label. Never show an id to the user.
   - The index searches left today, and when the counts start again.
   - How OppAlerts works, from the section below, in 6 to 10 short lines.
   - Three or four things the user can ask for next, from the section
     below. Choose the ones that fit the account.
4. If the account has no campaign, tell the user that most searches
   need a campaign. Offer the skill `set-up-a-campaign-from-a-website`.
5. If a campaign has `finalized` false, tell the user that it has not
   started: no research, no daily count, and no daily opportunities
   email before it is finalized. Do not finalize it in this skill.

## How OppAlerts works

Explain OppAlerts in plain language using only the facts below.

- OppAlerts runs two search engines. Both support searches by meaning and by
  keyword.
- The News Index holds news pages, podcast episodes, and videos. It adds more
  than 3 million documents a week and keeps every one. Searches filter by
  publication date.
- The Prospect Index covers pages such as guest post guidelines, directories,
  sponsorship pages, and calls for speakers. It adds about 500,000 pages a day
  and keeps every one. Many pages lack a publication date, so searches filter
  by the date OppAlerts indexed the page.
- Each document has its text, its title, its dates, the PageRank of its
  site, and the links, email addresses, phone numbers, and social
  accounts that its page holds.
- A campaign is one brand and its market: a description of the market,
  its organizations, its saved opportunities, and its daily
  opportunities email. Most tools work on one campaign.
- An organization is a company in the campaign, with its websites and
  its brand names. Its relationship to the campaign is Owned Brand,
  Competitor, Partner, or Publisher. The mention searches look for the
  brand names and the host names. The link searches look for links to
  the websites.
- A saved opportunity is a search that the campaign runs each day: a
  brand search or an opportunity type. A new campaign starts with six:
  Brand Links, Brand Mentions, Brand Unlinked Mentions, Brand Link Gap,
  Competitor Links, and Competitor Mentions.
- The daily opportunities email is one email a day with the new pages
  of each saved opportunity. The user sets the address, the hour, and
  the time zone. It is off until the user sets it.
- A campaign starts only when it is finalized. After that, the industry
  and the description cannot change.
- An opportunity type describes what the page lets you do. You might write a
  guest post, enter an award, sponsor an event, or appear on a podcast. There
  are 79 opportunity types in 15 groups.
- A content type describes the page itself. It might be a blog post, a case
  study, a glossary, or a white paper. There are 18 content types.
- Each document gets a score from 0 to 100 for each type. The score shows how
  closely the page fits that type.
- OppAlerts calculates PageRank on a scale of 0 to 100 for a host or domain
  based on the sites that link to it. Monthly measurements go back to
  July 2017. It is not a Google score.
- Every tool starting with `news_` or `prospects_` counts as an index search.
  The agent, the OppAlerts website, and the API share the account's daily
  search limit. Only one index search runs at a time. The other tools each
  have their own daily count.
- Only one change to the account runs at a time.
- The counts start again at 04:00, New York time. A refused call uses no
  daily call. A search that is stopped after 10 seconds counts as 1
  search.
- The OppAlerts documentation is in the agent too: `docs_search` finds a
  page, and `docs_get` reads it. They are not index searches.
- Tokens, team permissions, the password, billing, and the email
  notifications of the account are on the website only.

## What the user can ask for next

These are examples of what the user can ask and which skill handles each
request.

- "Set up a campaign for my website": `set-up-a-campaign-from-a-website`.
- "Who mentions my brand?": `brand-mentions`.
- "Which pages name us without a link?": `brand-unlinked-mentions`.
- "Which pages link to my site?": `brand-links`.
- "Which pages link to my competitors and not to me?": `brand-link-gap`.
- "Which pages link to my competitors?": `competitor-links`.
- "Who writes about my competitors?": `competitor-mentions`.
- "Show me the PageRank history of these sites": `pagerank-history`.
- "What did my campaign find today?": `campaign-opportunities`.
- "What contact pages and social media accounts does this site have?":
  `site-contact-info`.
- "What else has this author written?": `author-search`.
- "Which pages link to this social media account?":
  `social-media-mentions`.
- "Find podcasts that take guests" or "Find guest post opportunities":
  `opportunity-types`, for any of the 79 opportunity types.
- "Find case studies in my market" or "Find statistics pages":
  `content-types`, for any of the 18 content types.
- "How relevant is this article to my topic, and which phrases should I
  add?": `semantic-content-analyzer`.

The agent can also call these tools with no skill:

- "Which sites link to these sites?": `backlinks`, from the backlink
  database. It is not an index search.
- "Which sites link to my competitors and not to me, site by site?":
  `backlinks_link_gap`. It is not an index search.
- "Which sites do AI models name in my market?": `llm_answers_top_sites`.
- "How does OppAlerts count my calls?": `docs_search`, then `docs_get`.

## If a tool returns an error

- `one_at_a_time`: another index search, or another change, of this
  account is running. Wait a few seconds, then call the tool again.
- `search_stopped`. The search timed out after more than 10 seconds and counts
  as 1 search. Narrow the query before retrying.
- The daily limit has been reached (`daily_limit`). The tool returns a message
  without an error code. Call `account_calls_left` and give the user the reset
  time from `resets_at` (UTC). Wait until that time to search again.
- A sign-in error, or HTTP 401: ask the user to connect OppAlerts
  again and to sign in in the browser.
- `forbidden`, or HTTP 403 with `insufficient_scope`: the connection has
  read permissions only. Ask the user to connect OppAlerts again and
  to allow the edit permissions too.
- For other errors, the response starts with a short code, a colon, and a
  message. Relay the message. To look up the code, call `docs_search` with the
  code in `query`.

## Rules for every OppAlerts task

- Run one index search at a time.
- Every tool whose name starts with `news_` or `prospects_` is an index
  search. All index searches of the account share one daily count.
- Most tools need a campaign. If the user has more than one campaign
  and did not say which one, ask.
- Show only pages returned by the tools.
- Never ask for a password or token in the chat.
- For questions about OppAlerts, including its tools, fields, limits, and
  errors, call `docs_search`, then `docs_get` with the `path` of the best
  result. Use that page to answer.
