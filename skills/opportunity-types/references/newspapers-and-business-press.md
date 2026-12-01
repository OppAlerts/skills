# Newspapers, Press

## Goal

Find newspapers and business journals that cover the user's market. For each
result, show the publication, its contact page, and the contacts it lists.

## What this type finds

- National newspapers with a wide audience.
- Regional and local newspapers for one region, city, or community.
  Local news sites and local radio pages can also appear.
- Business newspapers and business journals that cover the companies,
  markets, and executives of one region or industry.
- News tip and press inquiry pages that say how to send a tip or contact
  the newsroom.
- Letters to the editor pages that say how to send a letter, and what
  the paper requires.
- Advertising and circulation pages with advertising rates, print
  circulation, and classified rates.
- Editorial calendars with the planned subjects of the paper.
- Newspaper directories and media lists of a country or a region.

## The search

The type value is `media/newspapers-and-business-press`. Follow "The search"
in SKILL.md and use `opportunity_type`: `media/newspapers-and-business-press`
in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain what to check about each paper before a pitch.

- Check where the paper's readers live and whether that matches the user's
  market.
- Find the section or the desk that covers news like theirs, and the
  name of its editor.
- Look for recent coverage of companies like theirs. The News Index list
  shows it.
- Read the rules. Papers have rules for letters and tips: length, name,
  address, and deadline.
- Check for a paywall. A reader may need to pay to see the article.
- Use the advertising page to buy space and the news tip page to share a
  story. Check which the user wants.
- Circulation numbers come from the paper. Treat them as claims.
