# Link Exchanges

## Goal

Find sites in the user's market that offer link exchanges. For each result,
show the site, the terms of the exchange, and how to apply.

## What this type finds

- Link exchange pages where a site says that it trades links, and how
  to apply.
- Link partner pages that list partner sites, often with a form to
  join.
- Reciprocal link requests that ask other sites to add a link.
- Link swap programs and networks of member sites.
- Partner link sections of a company site that link to the firms it
  works with.
- Pages that state which links a site looks for and which it refuses.

## The search

The type value is `links/link-exchange`. Follow "The search" in SKILL.md and
use `opportunity_type`: `links/link-exchange` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- Followed and nofollow outbound link counts from `page.link_counts`.
- The publication date, when available.

For each page, explain what to check before reaching out.

- Check the newest partner on the page. A page that has not changed for
  years often has no owner who answers.
- Open the page. Make sure the form works and the partner links still
  exist.
- Skip lists full of sites from unrelated markets. A link there offers little
  to the user's audience.
- Read the link counts. A page with no followed links gives no link
  value.
- Read the rules. Some pages ask for a link on a page that the user
  must make, or for a fee. Decide before the first message.
- Would a visitor to this site want to read about the user's business? If the
  answer is no, skip it.
- Choose only partners that the user would work with if there were no
  link.
