---
name: content-types
description: Find pages by content type in the user's market across the News Index and Prospect Index. OppAlerts has 18 content types, including statistics pages, case studies, how-to guides, glossaries, industry reports, resource lists, white papers, tools or calculators, and templates. Use when the user wants a particular kind of page to cite or sites that publish that kind of content. Use when the user needs content ideas or pages that link to resources.
---

# Content Types

## Goal

Find pages of the requested content type that fit the user's market. Explain
how the user can use them.

## Steps

1. Match the request to a type in the list below. If two or three types fit,
   show the options and ask which one to use. If none fits, call
   `types_content_types` for the full list.
2. Read the reference for that type. It explains what the search finds and
   what to include in the results.
3. Follow "Before the search" and "The search" using the type value in the
   reference.

## Before the search

1. Call `campaigns_list`. If the account has several campaigns and the user
   hasn't specified one, ask which campaign to use.
2. The search uses the campaign's market description to find relevant pages.

## The search

Run the searches in order. Each uses one search from the account's daily
limit. The fields below follow the documented request body for a type search.

1. Start with the Prospect Index. It covers the wider web and has the most
   pages of each type. Call `prospects_search` with:
   - `campaign`: the campaign id
   - `similarity_target`: `campaign`
   - `type_scores`: `[{"content_type": "<the type value>", "type_score_min": 50}]`
   - `sort`: `type_score`
   - `results_limit`: 25
2. Search the News Index for recent coverage. Call `news_search` with the same
   fields. For many types, expect a short list.

Choose the date range based on how broad the search is.

- Start without a date field to search the last 7 days. The Prospect Index
  uses the date OppAlerts indexed the page. The News Index uses the
  publication date.
- Wider date ranges take longer and can miss results. A query stops after more
  than 10 seconds (`search_stopped`). When more than 5,000 pages match, the
  response covers only some of them (`partial` is true).
- Keep the query as narrow as the request allows so the results stay relevant.
- To cover more than 7 days, search one date window at a time. Each window
  uses one search from the daily limit.
  - Narrow requirements, for example a high `type_score_min` or a high
    `pr_domain_min`: the last 30 days in one search can work.
  - Wide requirements: one week at a time.
  - If one week still stops or answers `partial` true: one day at a
    time.
- To set a window, send `indexed_from` and `indexed_to` on the Prospect
  Index, or `published_from` and `published_to` on the News Index, as
  YYYY-MM-DD. For all dates, start at `2000-01-01`. Use that only with
  narrow requirements.
- Many pages of the Prospect Index have no published date. On that
  index, use `indexed_from` and `indexed_to`.
- If the search returns few pages, say so and offer to search the next window.

On request:

- Only one index: run only that one.
- Stronger matches: raise `type_score_min` to 60 or 70. More pages:
  lower it to 40, the start value of the web app.
- Larger sites: add `pr_domain_min`, for example 20.
- The pages nearest to the market first: send `sort`: `similarity`.

If `partial` is true, explain that more than 5,000 pages matched and the
response covers only some of them. Offer to raise `type_score_min` or
`pr_domain_min`, or use a shorter date range.

## If a tool returns an error

- `one_at_a_time`. The account has a search running. Wait a few seconds, then
  retry.
- `search_stopped`. The search timed out after more than 10 seconds and counts
  as 1 search. Before retrying, narrow the query with a higher `pr_domain_min`
  or a shorter date range, for example.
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

## The 18 content types

- Academic Journals: `academic-journals`, [academic-journals.md](references/academic-journals.md)
- Analysis & Opinion: `analysis-and-opinion`, [analysis-and-opinion.md](references/analysis-and-opinion.md)
- Best Practices & Guides: `best-practices-and-guides`, [best-practices-and-guides.md](references/best-practices-and-guides.md)
- Blogs: `blogs`, [blogs.md](references/blogs.md)
- Books: `books`, [books.md](references/books.md)
- Case Studies: `case-studies`, [case-studies.md](references/case-studies.md)
- Certifications: `certifications`, [certifications.md](references/certifications.md)
- Courses & Training: `courses-and-training`, [courses-and-training.md](references/courses-and-training.md)
- FAQs and Q&A: `faqs-and-q-and-a`, [faqs-and-q-and-a.md](references/faqs-and-q-and-a.md)
- Glossaries: `glossaries`, [glossaries.md](references/glossaries.md)
- How-To Guides: `how-to-articles`, [how-to-articles.md](references/how-to-articles.md)
- Industry Reports: `industry-reports`, [industry-reports.md](references/industry-reports.md)
- Resource Lists: `resource-lists`, [resource-lists.md](references/resource-lists.md)
- Statistics: `statistics`, [statistics.md](references/statistics.md)
- Templates & Checklists: `templates-and-checklists`, [templates-and-checklists.md](references/templates-and-checklists.md)
- Tools & Calculators: `tools-and-calculators`, [tools-and-calculators.md](references/tools-and-calculators.md)
- Trends & Forecasts: `trends-and-forecasts`, [trends-and-forecasts.md](references/trends-and-forecasts.md)
- White Papers & Ebooks: `white-papers-and-ebooks`, [white-papers-and-ebooks.md](references/white-papers-and-ebooks.md)
