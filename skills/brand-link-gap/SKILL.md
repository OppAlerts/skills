---
name: brand-link-gap
description: Find pages in the OppAlerts News Index and Prospect Index that link to competitor sites without linking to any Owned Brand site in the same campaign. Use for page-level brand or competitor link-gap searches, questions about where competitors get links the user doesn't have, or link outreach lists. Use backlinks_link_gap for whole-site link gaps in the backlink database.
---

# Brand Link Gap

## Goal

Find pages that link to a competitor without linking to the user's brand. For
each page, show the site, the competitors it links to, its PageRank, and
contact details. Because these pages already link to others in the market,
they are potential outreach targets.

## What this search finds

- Pages with an outbound link to a website of a competitor. The
  websites come from the organizations of the campaign with the
  relationship Competitor.
- A page is left out when the page itself links to a website of the own
  brand, the organizations with the relationship Owned Brand.
- The search checks links on each page. A page can still match if another page
  on the site links to the user's brand.
- Each row has `competitors_linked`: the first host of each competitor
  that the page links to.
- For the gap of whole sites, from the backlink database, use the tool
  `backlinks_link_gap`. It is not an index search.

## Before the search

1. Call `campaigns_list`. If the account has several campaigns and the user
   hasn't specified one, ask which campaign to use.
2. The search uses the websites of the competitors and of the own brand
   of that campaign. The user does not have to give them.

## Steps

Run the searches in order. Each uses one search from the account's daily
limit. Run the News Index first: a writer who linked to a competitor last week
writes about this market now.

1. Search the News Index for recent coverage. Call `news_brand_link_gap` with:
   - `campaign`: the campaign id
   - `similarity_target`: `none`
   - `sort`: `published`
   - `published_days`: 30
   - `results_limit`: 25
2. Search the Prospect Index for pages across the wider web. Call
   `prospects_brand_link_gap` with the same `campaign`, `similarity_target`,
   and `results_limit`, and with `sort`: `relevance`. Do not send a date. Most
   Prospect Index pages have no publication date.

These tools take no `relationship`. If the user asks for one index, search
just that index. To change the time window, set `published_days` (1 to 90) on
the News Index, or send `indexed_days` (1 to 3650, days since OppAlerts
indexed the page) on the Prospect Index. Also on request:

- Only the links in the article: send `link_sections`: `["article"]`. A link
  in the article is usually an editorial choice. Navigation links often appear
  across the site.
- Only followed links: send `link_types`: `["follow"]`.
- Larger sites: add `pr_domain_min`, for example 20.
- More rows: raise `results_limit`, for example to 100.

## If the search does not run

If the tool refuses the call with `cannot_run`, the campaign has no competitor
with a website. The refused call counts as zero searches. Relay the error
message. Tell the user to add each competitor and its websites on the
Settings tab of Edit Campaign, with the relationship Competitor. Skip the
other index search because it uses the same organizations. Do not add an
organization in this skill.

If the own brand has no website, nothing is taken out, and every page
that links to a competitor shows as a gap. If the user sees pages
that already link to them, ask the user to check the websites in the
Owned Brands box.

## What to include in the results

List results by index, starting with the News Index. For each page, include
the following.

- The page title (`page.title`) and URL.
- The site (`host`) and its domain PageRank (`pr_domain`).
- The competitors that the page links to (`competitors_linked`).
- The part of the page that holds each competitor link: in
  `page.sections`, the links whose `org.relationship` is
  `org_competitor`, with their `rel`.
- The publication date (`published_at`), when available, and the date
  OppAlerts indexed the page (`indexed_at`).
- The opening text (`page.snippet`).
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`, plus the contact pages in `page.meta.contact`.

Explain how to use the results.

- Put the pages that link to the most competitors first. A page that
  links to several is often a round-up or a comparison, and those are
  the pages to be in.
- Open the page and read what it says about the competitors before
  writing to the site.
- Check the rest of the site before reaching out. A different page may already
  link to the user's brand.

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
