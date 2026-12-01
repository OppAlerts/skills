# Statistics

## Goal

Find statistics pages in the user's market. For each result, show the site,
the figures, and the publisher that produces them.

## What this type finds

- Statistics roundups: one page that gathers many numbers on one
  subject, with a source for each.
- Facts and figures pages: short pages of key numbers about a field or a
  company.
- Survey results: what a group of people answered, often with
  percentages.
- Benchmark results: numbers that let a business compare itself with its
  peers.
- Data portals and open data pages: sites that publish raw figures for
  others to use.
- Poll results: a short report of one question put to a group.

## The search

The type value is `statistics`. Follow "The search" in SKILL.md and use
`content_type`: `statistics` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain how the user can use these pages.

- Look at which figures people in the market cite, including estimates of
  market size, trends they track, and numbers that appear repeatedly.
- A company or a body that runs a survey each year is a publisher that
  others cite. Note each producer.
- A statistics roundup links to its sources. A new study by the user can earn
  a place on it.

Explain what to check on each page.

- Check the source of each number. A statistics page that does not name
  its sources is a weak page. Go to the first source.
- Check the date. A number from five years ago can be wrong today. Use
  the latest figure.
- Check the sample. A survey of 50 people says little. Look for the
  number of respondents.
- Trace repeated figures back to their original source. Several pages may all
  cite the same old study.
- Check the owner. A vendor can use numbers to sell. A trade body or a
  research firm is more neutral.
