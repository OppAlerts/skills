---
name: competitor-mentions
description: Find pages in the OppAlerts News Index and Prospect Index that mention competitors with or without a link. Search competitor brand names and hostnames from one campaign. Use for PR research on where competitors are mentioned, which articles, podcasts, or videos cover them, or who covers them without mentioning the user's brand. Use for news monitoring when the user asks how a competitor launch was covered. Use brand-link-gap for pages that link to competitors without linking to the user.
---

# Competitor Mentions

## Goal

Find pages that mention competitors. For each page, show the site, what it
covers, the site's PageRank, and any contact details. Writers who already
cover competitors may be worth contacting because they cover the same market.

## What this search finds

- Pages whose title or body holds one of the brand names or one of the
  host names of a competitor as an exact phrase. The names and the hosts
  come from the organizations of the campaign with the relationship
  Competitor.
- Pages with a link to the competitor and pages without one.
- The search uses competitors in the campaign. When the user adds one, the
  search can find mentions in pages OppAlerts already collected.

## Before the search

1. Call `campaigns_list`. If the account has several campaigns and the user
   hasn't specified one, ask which campaign to use.
2. The search uses the brand names and the host names of all the
   competitors of that campaign. The user does not have to give them.

## Steps

Run the searches in order. Each uses one search from the account's daily
limit.

1. Search the News Index for recent coverage. Call `news_brand_mentions` with:
   - `campaign`: the campaign id
   - `relationship`: `org_competitor`
   - `similarity_target`: `none`
   - `sort`: `published`
   - `published_days`: 30
   - `results_limit`: 25
2. Search the Prospect Index for pages across the wider web. Call
   `prospects_brand_mentions` with the same `campaign`, `relationship`,
   `similarity_target`, and `results_limit`, and with `sort`: `relevance`. Do
   not send a date. Most Prospect Index pages have no publication date.

If the user asks for one index, search just that index. To change the time
window, set `published_days` (1 to 90) on the News Index, or send
`indexed_days` (1 to 3650, days since OppAlerts indexed the page) on the
Prospect Index. For larger sites, add `pr_domain_min`, for example 20. To find
mentions about a specific subject, pass the terms in `body_query`.

## If the search does not run

If the tool refuses the call with `cannot_run`, the search could not run, for
example because the campaign has no competitor. The refused call counts as
zero searches. Relay the error message. Tell the user to add each competitor
on the Settings tab of Edit Campaign, with the relationship Competitor, its
real brand names, and its websites. Skip the other index search because it
uses the same organizations. Do not add an organization in this skill.

## What to include in the results

List results by index. For each page, include the following.

- The page title (`page.title`) and URL.
- The site (`host`) and its domain PageRank (`pr_domain`).
- The opening text (`page.snippet`). To find out which competitor the page
  mentions and where, direct the user to the page.
- The links to competitors, if the page has them: the links in
  `page.sections` whose `org.relationship` is `org_competitor`.
- Whether the page also links to the user: the links whose
  `org.relationship` is `org_owned_brand`.
- The publication date (`published_at`), when available, and the date
  OppAlerts indexed the page (`indexed_at`).
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`, plus the contact pages in `page.meta.contact`.

If the result includes `org`, show the site's relationship to the campaign.
For example, use Competitor for a page on the competitor's own site.

Explain how to use the results.

- The News Index list is the current coverage. Note the writers and the
  publications that cover the competitors.
- A page that names a competitor and not the user shows coverage that
  the user does not have yet.
- The skill `brand-link-gap` gives the pages that link to a competitor
  and whose site links to none of the user's websites.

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
