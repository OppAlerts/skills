# YouTube Channels

## Goal

Find YouTube channels and video creators in the user's market. For each
result, show the channel or list of channels, its page, and how to get in
touch.

## What this type finds

- Lists of the best, top, or most popular YouTube channels for a topic.
- Channel directories and listings.
- Pages of a channel or a video publisher, with its videos, playlists,
  and subscribe links.
- Pages about creators, educators, reviewers, and commentators who make
  video for a market.
- Pages about channels that review products.
- Pages about YouTube sponsorships, sponsored video integrations, and
  influencer marketing.

The type matches the page format. The campaign puts channels relevant to its
market first.

## The search

The type value is `audio-video/youtube-channels`. Follow "The search" in
SKILL.md and use `opportunity_type`: `audio-video/youtube-channels` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

A high type score shows how closely the page fits this type. Use these checks
to decide whether to contact the channel.

- From a page that lists channels, make a list of the channels that fit
  the market. Then open each channel and look at its videos.
- Check the latest video date and how often the channel posts.
- Look at the videos, not only the count of subscribers. A small channel
  with the right viewers can help more than a large channel with the
  wrong viewers.
- Look for other brands in its videos, and see if they are marked as
  sponsors or gifts.
- A list of the best channels can be old. Some of its channels can be
  closed.
