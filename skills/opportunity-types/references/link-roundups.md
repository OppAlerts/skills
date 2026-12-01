# Link Roundups

## Goal

Find link roundups in the user's market. For each result, show the site, the
roundup, and how to suggest a link.

## What this type finds

- Weekly link posts with the best articles of the week.
- Monthly roundups, longer and less often.
- Industry news roundups with a link to each source.
- Reading lists for the weekend or for a topic.
- Thank-you posts that link back to the sites that linked to the site.
- Expert roundups that collect the comments of several experts.
- Submission pages that invite a link for the next edition.

## The search

The type value is `links/link-roundups`. Follow "The search" in SKILL.md and
use `opportunity_type`: `links/link-roundups` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- Followed and nofollow outbound link counts from `page.link_counts`.
- The publication date, when available.

For each roundup, explain what to check before pitching.

- Check the date of the last edition. A roundup that stopped last year
  will not publish a new link.
- Check the publication schedule. Several consecutive editions suggest the
  editor runs the roundup regularly.
- Read the link counts. A roundup that links only to its own pages is
  not a target.
- Read what the roundup links to. A relevant guide has a better chance of
  inclusion than a page selling a service.
- Find a form or an email address to suggest a link.
- A real roundup does not charge to include a link. If the page asks
  for money, treat it as an advertisement.
