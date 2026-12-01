# Display Ads

## Goal

Find sites in the user's market that sell display ads directly. For each
result, show the site, its advertising page, and how to get in touch.

## What this type finds

- Display advertising pages: a site sells banner ads, and says how to
  book them.
- Ad size and specification pages: the sizes of the ad units, the file
  types, and the rules for the ad files.
- Ad inventory pages: the places on the site where an ad can show, such
  as the top of a page, a sidebar, or a home page.
- Price pages: a flat fee or a price for each 1,000 views, and the
  number of views each month.
- Media kits that list the display ad units of a site.

This type is for display ads sold directly by the site.

## The search

The type value is `advertising/banner-ads`. Follow "The search" in SKILL.md
and use `opportunity_type`: `advertising/banner-ads` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each site, explain what to check before buying.

- Check that the user can make an ad for each size that the site accepts.
- A price for each 1,000 views and a flat fee for a month are different.
  Find the real cost of one click or one view.
- Sites report their own view counts. Ask how they measure views and request
  supporting data.
- A banner at the bottom of a page gets fewer views than one at the top.
  Ask where the ad shows.
- Some pages describe an ad network, not the space of the site. Check
  who sells the ad.
- Open the page. Ask for the current prices and the rules for the ad
  content.
