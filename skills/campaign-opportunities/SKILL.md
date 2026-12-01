---
name: campaign-opportunities
description: Show the new pages that a campaign's saved opportunities found on the latest day or in the last 7 days. Read the daily counts on the campaign dashboard, then list the pages from the News Index and Prospect Index. Use for the daily results of brand monitoring, news monitoring, and link prospecting, or when the user asks what the campaign found. Use opportunity-types or brand-mentions for a new search.
---

# Campaign Opportunities

## Goal

Show what the saved opportunities of one campaign found on the latest day or
in the last 7 days. For each page, show the site, what it covers, the site's
PageRank, the dates, and any contact details.

## What this skill reads

- A saved opportunity is a search that the campaign runs each day. It is a
  brand search, an opportunity type, a content type, or a search with no
  type.
- Each night, OppAlerts counts the new pages of each active saved
  opportunity on each index. `campaigns_dashboard` returns these daily
  counts. It is not an index search.
- `news_opportunities` and `prospects_opportunities` run the same search
  again and return the pages, for 1 to 7 days. Each call is 1 index search.
- The window of a day is the 24 hours that end at 09:00 UTC on that day. A
  page is in a day when OppAlerts added it to the index in that window.
- On the News Index, a page must also be published in the 7 days that end
  at 09:00 UTC on `date_to`.

## Before the search

1. Call `campaigns_list`. If the account has several campaigns and the user
   hasn't specified one, ask which campaign to use. If the campaign has
   `finalized` false, it has not started and has no daily counts. Tell the
   user and stop.
2. Call `campaigns_dashboard` with:
   - `campaign`: the campaign id
3. Call `campaigns_saved_opportunities` with the same `campaign`. Its `id`
   values are the values that the search tools take as `opportunity`. Use
   the saved opportunities with `state` `active`. Match each item of the
   dashboard `opportunities` to its saved opportunity by `id`.
4. Choose the days. Send each day as YYYY-MM-DD. The newest day in the
   dashboard `dates` is the latest counted day.
   - "Today" or "the latest results": the newest day in `dates`, as both
     `date_from` and `date_to`. Tell the user which day this is.
   - "This week": the newest day in `dates` as `date_to`, and the day 6
     days before it as `date_from`.
   - A day or a range that the user gives: at most 7 days in one call. For
     a longer range, search one range of 7 days at a time.
5. Choose the searches. In the dashboard, `counts` holds one item for each
   day, with the count `news` and the count `prospects`. Skip an index for a
   saved opportunity when its count is 0 on every chosen day, every chosen
   day is in `counts`, and all the flags of those days are false.
6. Each search uses one search from the account's daily limit. If the
   chosen searches are more than 10, call `account_calls_left`. If `left` in
   `index_searches` is less than the number of chosen searches, show the
   counts and ask which saved opportunities to open.

## Read the dashboard counts

- `dates` lists the days of the counts.
- A flag that ends in `partial` is true when more than 15,000 pages matched
  on that day. The count then comes from only part of the matches, and the
  real number can be higher.
- A flag that ends in `not_counted` is true when the count stopped with an
  error. The count is then 0, but no count was taken.
- A flag that ends in `not_counted_yet` is true when no count is stored for
  that index on that day. The count is then 0.
- A day with no stored count on both indexes is not in `counts`.
- In `counts_rebuild`, `counts_missing` is the number of daily counts that
  are not stored. The search tools still run the search for those days.

## Steps

Run the searches one at a time. For each chosen saved opportunity:

1. Search the News Index for recent coverage. Call `news_opportunities`
   with:
   - `campaign`: the campaign id
   - `opportunity`: the `id` of the saved opportunity
   - `date_from`: the first day
   - `date_to`: the last day
   - `results_limit`: 25
2. Search the Prospect Index for pages across the wider web. Call
   `prospects_opportunities` with the same `campaign`, `opportunity`,
   `date_from`, `date_to`, and `results_limit`.

If the user asks about one saved opportunity or one index, search just that.
For more pages, raise `results_limit`. A number above the plan's maximum is
refused, and the error gives that maximum.

## If the search does not run

If the tool refuses the call with `cannot_run`, the saved opportunity cannot
run now. For example, it uses the Campaign vector and the campaign has none
yet. The refused call counts as zero searches. Relay the sentence. Skip the
other index for that saved opportunity, because it runs the same search. Go
on with the next saved opportunity.

## What to include in the results

Start with a short table of the counts: one row for each saved opportunity,
with its `label`, the News Index count, and the Prospect Index count for the
chosen days. Then list the pages by saved opportunity, then by index. For
each page, include the following.

- The page title (`page.title`) and URL.
- The site (`host`) and its domain PageRank (`pr_domain`).
- The opening text (`page.snippet`).
- The document type (`document_type`): page, podcast, or video.
- The publication date (`published_at`), when available, and the date
  OppAlerts indexed the page (`indexed_at`).
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`, plus the contact pages in `page.meta.contact`.

If the result includes `org`, show the site's relationship to the campaign.
For example, use Competitor for a page on a competitor's site.

Each answer also has `stored_count`, the sum of the stored counts of the
chosen days, and `counts_by_day`, the stored count of each day. The list
holds at most `results_limit` pages.

If `partial` is true, more than 15,000 pages matched, and the results come
from only part of them. Tell the user that a more specific saved opportunity
gives a complete list: more exact words, a higher minimum PR, or a higher
minimum type score. Do not change the saved opportunity in this skill.

Explain how to use the results.

- Read the list each day or each week. A page from this week is the one to
  answer now.
- A saved opportunity with many pages each day can be made more specific.
- A saved opportunity with no pages for many days can be made wider.
- To reach the site of a page, the skill `site-contact-info` lists the email
  addresses, phone numbers, social media accounts, and contact pages of the
  site.

## If a tool returns an error

- `one_at_a_time`. The account has a search running. Wait a few seconds, then
  retry.
- `search_stopped`. The search timed out after more than 10 seconds and counts
  as 1 search. Retry with fewer days, for example one day at a time.
- `cannot_run`. The saved opportunity cannot run now. The refused call counts
  as zero searches. Follow "If the search does not run."
- `opportunity_not_found`. The id is not a saved opportunity of the campaign.
  Call `campaigns_saved_opportunities` again and use its `id` values.
- `no_campaign`. The campaign is not a campaign of the account. Call
  `campaigns_list` again.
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
- `campaigns_dashboard` and `campaigns_saved_opportunities` each have their
  own daily count. They are not index searches.
- Show only pages returned by the tools.
- Never ask for a password or token in the chat.
- For questions about OppAlerts, including its tools, fields, limits, and
  errors, call `docs_search`, then `docs_get` with the `path` of the best
  result. Use that page to answer. These tools don't use the daily index
  search limit.
