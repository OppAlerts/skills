---
name: author-search
description: Find pages in the OppAlerts News Index and Prospect Index that name a person as an author, contributor, or editor, newest first. Needs no campaign. Use for PR research when the user asks what a journalist or writer has written, what else an author covers, or where a writer publishes. Use brand-mentions for names in the text of a page.
---

# Author Search

## Goal

Find the pages that credit one person as an author, contributor, or editor.
Show the newest pages first. For each page, show the site, what it covers,
the site's PageRank, and any contact details.

## What this search finds

- Pages that name the person as an author, contributor, or editor.
- The results do not show the author credit. Tell the user to open the page
  to confirm the author.
- The name rules:
  - Put a full name in straight double quotes, as in `"Anna Lee"`. Without
    quotes, `Anna Lee` also finds a page by Anna Smith and Jane Lee.
  - Capitalization and accents do not affect the match. Type an accented
    letter as 1 character, as a keyboard types it.
  - In the middle of a name, a 1-letter initial or a common word such as
    the, of, and, for, or in matches any 1 word. `"James P. Kahan"` also
    finds James Q. Kahan and James Peter Kahan, but not James Kahan.
  - At the start or the end of a name, such a word does not count.
    `"J. K. Rowling"` finds every author named Rowling.
  - An apostrophe splits a name. `"O'Brien"` also finds an author named
    Brien.
  - A quoted name can contain letters, digits, spaces, periods, straight
    apostrophes, and hyphens.
  - For pages that credit both writers, send `"Anna Lee" "Maria Chen"`. For
    either writer, put `OR` between the names.
  - Names in English and other Latin letters work best. A name with a
    letter that the search cannot use, such as a Chinese, Japanese, Korean,
    or Thai letter, is refused.
  - Use straight double quotes (") and straight single quotes ('). With
    other quote marks, the search may not work properly.
  - One query can hold up to 20 words or phrases.

## Before the search

1. Get the name from the user. Write it in straight double quotes.
2. A middle initial or a middle name leaves out the pages that credit the
   person without it. Send the first name and the last name. Add the middle
   part only when the user asks for it.
3. To broaden the search, try the last name alone.
4. This search needs no campaign. If the user names a campaign, send its id
   from `campaigns_list` in `campaign`. A result on a site of one of its
   organizations then has `org`.

## Steps

Run the searches in order. Each uses one search from the account's daily
limit. Start with the News Index for recent coverage.

1. Search the News Index. Call `news_search` with:
   - `similarity_target`: `none`
   - `author_query`: the name in straight double quotes, for example
     `"Anna Lee"`
   - `sort`: `published`
   - `results_limit`: 25
2. Search the Prospect Index for pages across the wider web. Call
   `prospects_search` with the same `similarity_target`, `author_query`, and
   `results_limit`, and with `sort`: `indexed`. Many pages of the Prospect
   Index have no publication date.

Do not send a date field. With `similarity_target` `none`, a search with no
date field covers all dates.

On request:

- Only one index: run only that one.
- A date range: send `published_from` and `published_to` on the News Index,
  or `indexed_from` and `indexed_to` on the Prospect Index, as YYYY-MM-DD.
- A topic: add the words in `title_query` or `body_query`. Each result must
  then credit the writer and match the words.
- Larger sites: add `pr_domain_min`, for example 20.
- Only podcasts or only videos: send `document_type` `podcast` or `video`.

If the search stops (`search_stopped`), search one date window at a time.
Start with the last 30 days. If that stops too, search one week at a time.

## What to include in the results

List results by index, starting with the News Index. For each page, include
the following.

- The page title (`page.title`) and URL.
- The site (`host`) and its domain PageRank (`pr_domain`).
- The opening text (`page.snippet`).
- The document type (`document_type`): page, podcast, or video.
- The publication date (`published_at`), when available, and the date
  OppAlerts indexed the page (`indexed_at`).
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`, plus the contact pages in `page.meta.contact`.

On the News Index, `total_matches` is the number of pages that match. Say how
many pages matched and how many the list shows (`returned`). The Prospect
Index answer has no total.

If the result includes `org`, show the site's relationship to the campaign.

Explain how to use the results.

- The sites in the list show where the writer publishes. The titles show
  the topics that the writer covers.
- An initial can match a different person. Open the page to confirm the
  author.
- To reach the site of a page, the skill `site-contact-info` lists the email
  addresses, phone numbers, social media accounts, and contact pages of the
  site.
- If a list is empty, try the last name alone, or the name without a middle
  initial.

## If a tool returns an error

- `one_at_a_time`. The account has a search running. Wait a few seconds, then
  retry.
- `search_stopped`. The search timed out after more than 10 seconds and counts
  as 1 search. Before retrying, send a date window, for example the last 30
  days.
- `bad_param` with `author_query` in the message: the name has a format
  error. Check the quotes around the name, for example `"O'Brien"`. Remove
  `*`, `~N`, `^N`, `MAYBE`, `NEAR/N`, and `NOTNEAR/N`. Replace `|` with `OR`.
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
