# Speaker Proposals

## Goal

Find events in the user's market that invite speakers. For each result, show
the event, the call or application form, and how to reach the organizer.

## What this type finds

- Calls for speakers, presentations, and sessions.
- Calls for workshops and panels.
- Calls for papers and abstracts, often for research or technical
  events.
- Speaker application forms and proposal guidelines, with the length
  limits and the rules.
- Webinar speaker pages of online events that look for presenters.
- Speaker bureau pages and lists of places where a person can speak.

## The search

The type value is `events/speaker-proposals`. Follow "The search" in SKILL.md
and use `opportunity_type`: `events/speaker-proposals` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each call, explain what to check before applying.

- Check the deadline. If applications have closed, note the event and look for
  its next call.
- Read the date and the place. Check if the user can travel, or if the event
  is online.
- Check that the topic and the audience are the people that the user wants to
  reach.
- Read the terms: a free ticket for speakers, travel costs, and if the
  event asks speakers to pay or to sponsor.
- Check the abstract length, the review process, and when the organizer will
  announce its decision.
