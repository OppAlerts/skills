# Podcast Guests

## Goal

Find podcasts in the user's market that invite guests. For each result, show
the podcast, its guest invitation, and how to get in touch.

## What this type finds

- Guest application and submission forms on the site of a show.
- Pitch guidelines covering what the host is looking for, how long the pitch
  should be, and where to send it.
- Pages that say the show looks for guests, often with the topics.
- Booking pages, and the user who books the guests.
- Lists of podcasts that take pitches.
- Pages of past guests.

## The search

The type value is `audio-video/podcast-guesting`. Follow "The search" in
SKILL.md and use `opportunity_type`: `audio-video/podcast-guesting` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain what to check about each show before a pitch.

- Listen to one or two recent episodes. Check that the show is active
  and has guests like them.
- Read the guest form and the rules first. A pitch that ignores them is
  often not read.
- Review the show's audience figures and see whether it reaches the user's
  buyers.
- A call for guests from years ago can be closed. Open the page.
- A show that asks guests to pay is an advertisement, not a guest
  opportunity.
- Prepare an idea for one episode that fits the show.
