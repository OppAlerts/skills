# Advertising Media Kits

## Goal

Find sites in the user's market that sell advertising. For each result, show
the site, where advertisers can find buying information, and how to contact
the site.

## What this type finds

- Advertise pages: how to advertise on a site, and who to write to.
- Media kits and media packs: the site, its audience, and its ad
  products, on a page or in a file to download.
- Rate cards and rate pages: the prices of ads, sponsorships, and other
  placements.
- Ad format pages: the sizes, the file rules, and the specifications of
  each ad.
- Audience profile pages: who the readers are, how many there are, and
  where they live.
- Sponsorship and partnership offers: pages that invite a brand to
  sponsor the site or to work with it.

Press kits and media centers aimed at journalists can also match. Read each
page to make sure it actually has information for advertisers before sharing
it as an option.

## The search

The type value is `advertising/advertise-with-us`. Follow "The search" in
SKILL.md and use `opportunity_type`: `advertising/advertise-with-us` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each site, explain what to check before buying.

- A rate card can be years old. Ask the site for the current prices.
- Open the page. Some media kit pages are old, and the offer can be
  closed.
- Sites report their own audience numbers. Ask who they count as visitors and
  subscribers and how they count them.
- Check the result's `similarity_score` before paying for reach. A large site
  can send plenty of readers who are outside the user's market.
- Check which ad formats the site offers and how it marks a paid link.
- Compare the price with the reach. Contact pages of the site are in
  `page.meta.contact`.
