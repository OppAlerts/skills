# Trends & Forecasts

## Goal

Find trends and forecasts in the user's market. For each result, show the
site, the forecast, and its publisher.

## What this type finds

- Market outlook pages: a view of how a market will do in the next year
  or years.
- Trends to watch: lists of the changes that an author expects in a
  field.
- Yearly predictions for a named year, often by several experts.
- Market forecasts: reports with projected size and growth, often for a
  number of years.
- Annual trend reports that a firm or a body publishes on how a field
  changes.

## The search

The type value is `trends-and-forecasts`. Follow "The search" in SKILL.md and
use `content_type`: `trends-and-forecasts` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain how the user can use these pages.

- Use these pages to see what changes people in the market expect and which
  topics they think will get attention.
- A firm that publishes a yearly forecast is a publisher that others
  quote. Note each name.
- Many prediction pages quote several experts, so they are also a model
  for the expert outreach of the user.

Explain what to check on each page.

- Check the year. A page for a past year is history. A page for the
  coming year is current. The News Index list has the new pages.
- Check the basis. A forecast that gives its data and method is stronger
  than an opinion.
- Check the publisher's track record by comparing earlier forecasts with what
  happened, where possible.
- Check the author. A named expert or a research firm is a better source
  than an unsigned page.
- Check for bias. A vendor can forecast the growth of the thing it
  sells.
