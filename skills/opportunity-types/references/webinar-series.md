# Webinars

## Goal

Find organizations in the user's market that run recurring webinars. For each
result, show the host, its webinar page, and how to get in touch.

## What this type finds

- Webinar series pages and webinar hubs, with the list of past and
  coming sessions.
- Webinar schedule and calendar pages.
- Registration pages for one live webinar.
- Libraries and archives of on-demand webinars and recordings.
- Pages of virtual event series and online learning events.
- Pages that invite a person to host a webinar, send a proposal, or
  speak.
- Pages that offer webinar sponsorship.

The type matches the page format. The campaign puts hosts relevant to its
market first.

## The search

The type value is `audio-video/webinar-series`. Follow "The search" in
SKILL.md and use `opportunity_type`: `audio-video/webinar-series` in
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
to decide whether to pitch the host.

- Check the date of the last webinar. A series that has not run for a
  year is probably over.
- A host takes speakers who fit its themes. Compare the topics of past
  sessions with the topic of the user.
- Read who the sessions are for. A small list of the right people can
  help more than a large list of the wrong people.
- For sponsorships or co-hosting, check the cost, who owns the registration
  list, and what the host shares.
- Check how the host promotes a session. A webinar with no promotion has
  a small audience.
