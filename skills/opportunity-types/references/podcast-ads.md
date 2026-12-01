# Podcast Advertising

## Goal

Find podcasts and networks in the user's market that sell ads. For each
result, show the podcast or network, where it offers ads, and how to reach the
seller.

## What this type finds

- Advertise pages of one podcast: how to sponsor that show.
- Podcast media kits: the audience, the downloads, the ad slots, and the
  prices of one show.
- Ad format pages: ads at the start, the middle, or the end of an
  episode, host-read ads, and ads that a system inserts into old
  episodes.
- Rate pages: a flat price, or a price for each 1,000 downloads.
- Networks, platforms, and agencies that sell ads on many podcasts.
- Guides that explain how to buy podcast ads.

A podcast that has no ads yet is in another type,
`audio-video/podcasts`.

## The search

The type value is `advertising/podcast-ads`. Follow "The search" in SKILL.md
and use `opportunity_type`: `advertising/podcast-ads` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each show, explain what to check before buying.

- Shows report their own download figures. Ask how they count downloads and
  what period the figures cover.
- Listen to a recent episode. Check that the show is still active and
  that the audience fits.
- If the page names past sponsors, check that they are brands that the user
  wants to stand next to.
- Ask whether the price covers a host-read ad or an inserted ad. They sound
  different and can cost different amounts.
- Some sellers need a minimum spend. Check it before the user writes.
- Ask for the current rates, and for how long the ad stays in the
  episode.
