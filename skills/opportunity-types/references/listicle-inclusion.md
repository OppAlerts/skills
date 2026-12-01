# Best-Of Lists, Listicles

## Goal

Find best-of lists and listicles in the user's market. For each result, show
the list, the site, and how to request inclusion.

## What this type finds

- Best-of and top 10 lists of products, software, apps, tools, and
  services.
- Lists of the best companies, brands, and places in a market.
- Editor picks and top-rated lists.
- Buyer guides that compare options.
- Pages that say how the editors choose, with the criteria for a place
  on the list.
- Pages with a way to ask for inclusion, to nominate a business, or to
  submit a product for review.

Some editors accept requests to be added. Start with lists that publish
selection criteria or accept submissions.

## The search

The type value is `content/listicle-inclusion`. Follow "The search" in
SKILL.md and use `opportunity_type`: `content/listicle-inclusion` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each list, explain what to check before contacting the editor.

- Check when the list was last updated. A list from several years ago
  may not change. A list with the current year is more likely to be
  reviewed again.
- Open the list. Check that their business is not on it, and see which
  competitors are.
- Read the selection criteria. Check that their business meets them
  before they write to the editor.
- Check whether the list reaches the user's buyers.
- Some lists charge for a place or use paid links. Read how the page
  marks sponsored items.
- A list with independent tests is a stronger reference than a list that
  is only a set of affiliate links.
