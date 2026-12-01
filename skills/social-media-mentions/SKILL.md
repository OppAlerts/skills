---
name: social-media-mentions
description: Find pages in the OppAlerts News Index and Prospect Index that link to a social media account, such as a profile on X, Facebook, or Threads. Needs no campaign. Use for brand monitoring and PR research when the user asks which pages link to their own or a competitor's social media profile. Use brand-mentions for names in text, and site-contact-info for the accounts of one site.
---

# Social Media Mentions

## Goal

Find the pages that link to one social media account. Show the newest pages
first. For each page, show the site, what it covers, the site's PageRank,
and any contact details.

## What this search finds

- Pages that link to the account from the page head, the navigation, the
  article, or the comments.
- The search finds links to the account. The skill `brand-mentions` finds
  the names of a brand in the text of a page.
- The account rules:
  - Write the account as `service@username`, with the lowercase service
    name. For example, `x@username` for X, `facebook@username`, or
    `threads@username`.
  - Quote the whole account when it holds a letter with an accent, a
    period, an apostrophe, `+`, `~`, or `%`, or a `-`, `_`, or `@` that is
    not between 2 letters or digits. For example,
    `"threads@kyivpost.official"` or `"facebook@john+doe"`.
  - An account that holds `+`, `~`, or `%` also matches a search for its
    part before that character. `facebook@john` also finds the pages that
    link to facebook@john+doe.
  - Capitalization does not affect the match.
  - For pages that link to either of two accounts, put `OR` between them,
    as in `x@username OR facebook@username`.
  - Put `-` directly before an account to leave out the pages that link to
    it. A search made up only of exclusions is refused.
  - Use straight double quotes ("). One query can hold up to 20 words or
    phrases.

## Before the search

1. Get the account from the user. If the user gives a profile URL, write
   the service and the username from it, for example `x@cityguide` for
   `https://x.com/cityguide`.
2. If the user knows the site but not its accounts, the skill
   `site-contact-info` lists the social media accounts of the site.
3. This search needs no campaign. If the user names a campaign, send its id
   from `campaigns_list` in `campaign`. A result on a site of one of its
   organizations then has `org`.

## Steps

Run the searches in order. Each uses one search from the account's daily
limit. Start with the News Index for recent coverage.

1. Search the News Index. Call `news_search` with:
   - `similarity_target`: `none`
   - `social_account_query`: the account, for example `x@cityguide`
   - `sort`: `published`
   - `results_limit`: 25
2. Search the Prospect Index for pages across the wider web. Call
   `prospects_search` with the same `similarity_target`,
   `social_account_query`, and `results_limit`, and with `sort`: `indexed`.
   Many pages of the Prospect Index have no publication date.

Do not send a date field. With `similarity_target` `none`, a search with no
date field covers all dates.

On request:

- Only one index: run only that one.
- Pages that link to a competitor's account and not to the user's: send
  both accounts, with `-` before the user's account, as in
  `x@competitor -x@mybrand`.
- A date range: send `published_from` and `published_to` on the News Index,
  or `indexed_from` and `indexed_to` on the Prospect Index, as YYYY-MM-DD.
- A topic: add the words in `title_query` or `body_query`. Each result must
  then link to the account and match the words.
- Larger sites: add `pr_domain_min`, for example 20.

An account that many sites link to can make the search stop after 10 seconds
(`search_stopped`). Then search one date window at a time: the last 7 days
first, then one week at a time.

## What to include in the results

List results by index, starting with the News Index. For each page, include
the following.

- The page title (`page.title`) and URL.
- The site (`host`) and its domain PageRank (`pr_domain`).
- The opening text (`page.snippet`).
- Where the page links to the account: the accounts in `service_accounts`
  of each section of `page.sections` (`article`, `nav`, and `comments`).
  Each account has `service`, `username`, and `url`.
- The publication date (`published_at`), when available, and the date
  OppAlerts indexed the page (`indexed_at`).
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`, plus the contact pages in `page.meta.contact`.

On the News Index, `total_matches` is the number of pages that match. Say how
many pages matched and how many the list shows (`returned`). The Prospect
Index answer has no total.

If the result includes `org`, show the site's relationship to the campaign.
For example, use Owned Brand for a page on the user's own site.

Explain how to use the results.

- A link in the article often comes from a writer who cites the account.
  That writer already knows the brand.
- A link in the navigation is often the site's own profile.
- A page that links to the user's account but not to the user's website
  can become a website link. With `campaign`, a link in `page.sections` to
  a site of the user has `org.relationship` `org_owned_brand`.
- If a list is empty, check the service name and the username, and the
  quotes.

## If a tool returns an error

- `one_at_a_time`. The account has a search running. Wait a few seconds, then
  retry.
- `search_stopped`. The search timed out after more than 10 seconds and counts
  as 1 search. Before retrying, send a date window, for example the last 7
  days.
- `bad_param` with `social_account_query` in the message: the account has a
  format error. Check the quotes around the account, for example
  `"threads@kyivpost.official"`. Remove `*`, `~N`, `^N`, `MAYBE`, `NEAR/N`,
  and `NOTNEAR/N`. Replace `|` with `OR`.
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
