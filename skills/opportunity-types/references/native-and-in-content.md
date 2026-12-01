# Native, In-Content Ads

## Goal

Find publishers in the user's market that sell native or in-content ads. For
each result, show the site, the ad offer or widget, and how to get in touch.

## What this type finds

- Native advertising offer pages: a publisher sells native ads, and says
  how to buy them.
- Recommendation widgets: boxes of recommended stories, with links to
  other pages, under or next to an article.
- In-article and in-feed ad pages: promotional units inside the text of
  an article or in a list of stories.
- Promoted posts and sponsored stories that a site shows with its own
  stories.
- Guidelines and examples: the rules for native ads, the rules for the
  ad label, and sample ads.
- Pages that carry such a widget. They show which publishers run native
  ads.

## The search

The type value is `advertising/native-and-in-content`. Follow "The search" in
SKILL.md and use `opportunity_type`: `advertising/native-and-in-content` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each publisher, explain what to check before buying.

- Check that the site marks the unit as an ad. A unit with no ad label
  can bring a risk to the brand.
- A network often sells widget placements. Find out who takes the order and
  who runs the ad.
- Open some of the pages where the unit shows. Check that the ad fits
  the content around it.
- Check what the reader sees after the click, and if the site has rules
  for it.
- Confirm the offer is still available and ask for the current price.
- Check the `similarity_score` of the result and the readers that the
  site describes.
