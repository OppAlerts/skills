# Podcasts

## Goal

Find podcasts and podcast resources in the user's market. For each result,
show the podcast, the episode or list, and how to get in touch.

## What this type finds

- Podcast show pages: the home page of a show, with its description and
  its latest episodes.
- Episode pages: one episode, with its show notes, summary, or
  transcript, and a player or download link.
- Lists of the best and top podcasts of an industry.
- Podcast directories and networks: pages that list many shows, and the
  companies that run groups of shows.
- Submission pages: places to add a podcast to a list.
- Show pages that also have a guest form, a sponsor offer, or a media
  kit.

Guest forms are also in the type `audio-video/podcast-guesting`. Paid
ads on podcasts are in the type `advertising/podcast-ads`.

## The search

The type value is `audio-video/podcasts`. Follow "The search" in SKILL.md and
use `opportunity_type`: `audio-video/podcasts` in `type_scores`.

The News Index covers more than 4 million podcast feeds. Use its results to
find recently published episodes.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain what to check about each show.

- Check the date of the latest episode. A show that stopped is a bad
  target.
- Look for several episodes about the market to see whether the show covers it
  regularly.
- Check the reviews, the number of episodes, and the guests. A strong
  guest list shows that the show has reach.
- A best-of list from years ago can name shows that no longer exist.
  Check each show before use.
- Check for a guest form, a sponsor page, or a media kit.
- Listening is free. A sponsor place is paid. A show that asks guests to
  pay is an advertisement, not a guest opportunity.
