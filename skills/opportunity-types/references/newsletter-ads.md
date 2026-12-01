# Newsletter Ads

## Goal

Find newsletters in the user's market that sell ad space. For each result,
show the newsletter, its ad offer, and how to get in touch.

## What this type finds

- Sponsor pages of one newsletter: how to sponsor or advertise in it.
- Newsletter media kits: the subscribers, the open rate, the slots, and
  the prices.
- Dedicated email offers: a site sends one email to its list that holds
  only the message of the advertiser.
- Solo ads and classified ads in an email.
- Directories, marketplaces, and networks that list newsletters with ad
  space for sale.
- Pages that say how many people get the email, and how many open it.

## The search

The type value is `advertising/newsletter-ads`. Follow "The search" in
SKILL.md and use `opportunity_type`: `advertising/newsletter-ads` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each newsletter, explain what to check before buying.

- Read the last issues. Check that the newsletter is still sent, and
  that the content fits the market.
- Newsletters report their own subscriber counts and open rates. Ask how and
  when they measured both.
- Ask where each slot appears in the email and what the price includes.
- Check the dates when slots are open and how far ahead to book.
- Compare the price with the number of subscribers. Ask about a discount
  for several issues.
- Check how the newsletter marks a sponsor.
