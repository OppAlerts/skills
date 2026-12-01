---
name: competitor-links
description: Find pages in the OppAlerts News Index and Prospect Index that link to competitor websites in a campaign. Use when the user asks which articles or sites link to a competitor or where competitors get links or press links. Use for link prospecting to find sites that already link to others in the market and may be worth contacting. Use brand-link-gap for pages that link to competitors without linking to the user.
---

# Competitor Links

## Goal

Find pages that link to competitor websites. For each page, show the site, the
competitor link, the site's PageRank, and any contact details. Sites that
already link to others in the market are candidates for outreach.

## What this search finds

- Pages with an outbound link to one of the websites of a competitor.
  The websites come from the organizations of the campaign with the
  relationship Competitor.
- Links in all three parts of a page (article, nav, and comments) and
  of all four link types (follow, nofollow, sponsored, and ugc).
- OppAlerts reads the links that it stored when it collected the page.
  A competitor that the user adds today also shows in the pages that
  OppAlerts collected before.

## Before the search

1. Call `campaigns_list`. If the account has several campaigns and the user
   hasn't specified one, ask which campaign to use.
2. The search uses the websites of all the competitors of that
   campaign. The user does not have to give them.

## Steps

Run the searches in order. Each uses one search from the account's daily
limit.

1. Search the News Index for recent coverage. Call `news_brand_links` with:
   - `campaign`: the campaign id
   - `relationship`: `org_competitor`
   - `similarity_target`: `none`
   - `sort`: `published`
   - `published_days`: 30
   - `results_limit`: 25
2. Search the Prospect Index for pages across the wider web. Call
   `prospects_brand_links` with the same `campaign`, `relationship`,
   `similarity_target`, and `results_limit`, and with `sort`: `relevance`. Do
   not send a date. Most Prospect Index pages have no publication date.

If the user asks for one index, search just that index. To change the time
window, set `published_days` (1 to 90) on the News Index, or send
`indexed_days` (1 to 3650, days since OppAlerts indexed the page) on the
Prospect Index. For larger sites, add `pr_domain_min`, for example 20. To show
the pages most relevant to the campaign's market first, send
`similarity_target`: `campaign` and `sort`: `similarity`. A search with
`similarity_target` set to `campaign` covers the last 7 days by default. To
cover more days in the Prospect Index, send `indexed_days`. If `partial` is
true, more than 5,000 pages matched and the response covers only some of them.
Tell the user and offer a shorter window.

## If the search does not run

If the tool refuses the call with `cannot_run`, the search could not run, for
example because the campaign has no competitor with a website. The refused
call counts as zero searches. Relay the error message. Tell the user to add
each competitor and its websites on the Settings tab of Edit Campaign, with
the relationship Competitor. Skip the other index search because it uses the
same organizations. Do not add an organization in this skill.

## What to include in the results

List results by index. For each page, include the following.

- The page title (`page.title`) and URL.
- The site (`host`) and its domain PageRank (`pr_domain`).
- The links to competitors: in `page.sections`, the links whose
  `org.relationship` is `org_competitor`. Give the competitor host from
  the URL of the link, the part of the page (article, nav, or comments),
  the text of the link, and its `rel`.
- If the page also links to the user's own website: the links whose
  `org.relationship` is `org_owned_brand`. Say so on the row.
- The publication date (`published_at`), when available, and the date
  OppAlerts indexed the page (`indexed_at`).
- The opening text (`page.snippet`).
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`, plus the contact pages in `page.meta.contact`.

Explain how to use the results.

- For outreach, look for pages that link to competitors without linking to the
  user's brand.
- A page that links to several competitors is often a round-up or a
  comparison. Those are the pages to be in.
- A link in the article is usually an editorial choice. Navigation links often
  appear across the site.
- Open the page and read what it says about the competitors before
  the user writes to the site.
- The skill `brand-link-gap` gives only the pages whose site links to
  none of the user's websites.

## If a tool returns an error

- `one_at_a_time`. The account has a search running. Wait a few seconds, then
  retry.
- `search_stopped`. The search timed out after more than 10 seconds and counts
  as 1 search. Before retrying, narrow the query with a higher `pr_domain_min`
  or a shorter date range, for example.
- `cannot_run`. The search couldn't run. For example, the campaign may have no
  organization with the required relationship. The refused call counts as zero
  searches. Follow "If the search does not run."
- The daily limit has been reached (`daily_limit`). The tool returns a message
  without an error code. Call `account_calls_left` and give the user the reset
  time from `resets_at` (UTC). Wait until that time to search again.
- For other errors, the response starts with a short code, a colon, and a
  message. Relay the message. To look up the code, call `docs_search` with the
  code in `query`.

## Rules

- Run one index search at a time.
- Every tool starting with `news_` or `prospects_` counts as an index search.
  The agent, the OppAlerts website, and the API share the account's daily
  search limit.
- Show only pages returned by the tools.
- Never ask for a password or token in the chat.
- For questions about OppAlerts, including its tools, fields, limits, and
  errors, call `docs_search`, then `docs_get` with the `path` of the best
  result. Use that page to answer. These tools don't use the daily index
  search limit.
