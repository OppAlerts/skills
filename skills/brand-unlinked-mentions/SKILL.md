---
name: brand-unlinked-mentions
description: Find pages in the OppAlerts News Index and Prospect Index that mention an Owned Brand without linking to any of its websites. Check brand names and websites from one campaign. Use for unlinked mentions, coverage without a link, or outreach to writers who could add one.
---

# Brand Unlinked Mentions

## Goal

Find pages that mention the user's brand without linking to it. For each page,
show the site, what it covers, the site's PageRank, and any contact details.
Since the writer already covers the brand, the user can ask for a link in a
short email.

## What this search finds

- Pages whose title or body holds one of the brand names or one of the
  host names of the own brand as an exact phrase, and that hold no link
  to any of its websites, in any part of the page and with any link
  type.
- Pages on the user's own websites are left out.
- The names and the websites come from the organizations of the campaign
  with the relationship Owned Brand.
- The search checks every result for links before returning it.

## Before the search

1. Call `campaigns_list`. If the account has several campaigns and the user
   hasn't specified one, ask which campaign to use.
2. The search uses the brand names and the websites of the own brand of
   that campaign. The user does not have to give them.

## Steps

Run the searches in order. Each uses one search from the account's daily
limit. Run the News Index first: a writer adds a link to a page from last week
more often than to a page from years ago.

1. Search the News Index for recent coverage. Call
   `news_unlinked_brand_mentions` with:
   - `campaign`: the campaign id
   - `relationship`: `org_owned_brand`
   - `similarity_target`: `none`
   - `sort`: `published`
   - `published_days`: 30
   - `results_limit`: 25
2. Search the Prospect Index for pages across the wider web. Call
   `prospects_unlinked_brand_mentions` with the same `campaign`,
   `relationship`, `similarity_target`, and `results_limit`, and with `sort`:
   `relevance`. Do not send a date. Most Prospect Index pages have no
   publication date.

If the user asks for one index, search just that index. To change the time
window, set `published_days` (1 to 90) on the News Index, or send
`indexed_days` (1 to 3650, days since OppAlerts indexed the page) on the
Prospect Index. For larger sites, add `pr_domain_min`, for example 20.

## If the search does not run

If the tool refuses the call with `cannot_run`, the search could not run, for
example because the campaign has no own brand. The refused call counts as zero
searches. Relay the error message. Tell the user to add the brand names in
the Owned Brands box, on the Settings tab of Edit Campaign: the full name, the
short name, and the product names. Skip the other index search because it uses
the same organizations. Do not add a name in this skill.

## What to include in the results

List results by index, starting with the News Index. For each page, include
the following.

- The page title (`page.title`) and URL.
- The site (`host`) and its domain PageRank (`pr_domain`).
- The opening text (`page.snippet`). To read the sentence that mentions the
  brand, direct the user to the page.
- The publication date (`published_at`), when available, and the date
  OppAlerts indexed the page (`indexed_at`).
- The followed links in the article (`page.link_counts.article.follow`).
  A page with none does not link out, and a request for a link there is
  often wasted.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`, plus the contact pages in `page.meta.contact`.

Explain how to use the results.

- Work the News Index list first. Read it each week.
- Open the page and read the sentence that names the brand before
  writing to the site.
- Write to the writer, not only to the site.
- A mention on a strong site is worth an email. A mention on a site
  that few sites link to often is not.
- If a list is empty, check that the Owned Brands box holds every name
  that people use for the brand.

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
