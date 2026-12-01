# Product Reviews

## Goal

Find sites and creators in the user's market that review products. For each
result, show the site, its review information, and how to reach the reviewer.

## What this type finds

- Review pages and review roundups, with hands-on tests and a verdict.
- Review policy and review guidelines pages that say what the site
  accepts.
- Pages that tell how to send a product, a sample, or a pitch.
- Request forms and submit forms for products to be reviewed.
- Product seeding and product sampling programs.
- Software and service review sites, which also take product listings.
- Blogs and creators that say that a product was sent to them for
  review.

The type matches the page format. The campaign puts reviewers relevant to its
market first.

## The search

The type value is `commerce/product-review-pitch`. Follow "The search" in
SKILL.md and use `opportunity_type`: `commerce/product-review-pitch` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

A high type score shows how closely the page fits the product review format.
Use these checks to decide whether to pitch the reviewer.

- Read the review policy first. Many sites refuse paid reviews, or
  accept only some product types. Do not write to a site that refuses
  the product.
- Check that the site is active. Look for a review from the last few
  months.
- Read some of its reviews. See if the reviewer tests the product, and
  how fair the verdict is.
- Look for reviewers who reach the user's buyers, even if their readership is
  smaller.
- A free sample costs the product and the shipping. A site that asks a
  fee is advertising, not a review.
- Read how the site says that a product was a gift or a sample.
