# Event Calendars

## Goal

Find event calendars in the user's market. For each result, show the calendar,
its listings page, and how to add an event.

## What this type finds

- Industry event calendars of the conferences, trade shows, and
  professional events of one market.
- Event directories and databases that the visitor can filter by date
  or by place.
- Submission pages that tell how to add an event to a calendar.
- Calendars of webinars, workshops, and meetups.
- Local and business event listings of a city or a community.

This type matches pages that list multiple events.

## The search

The type value is `events/event-calendars`. Follow "The search" in SKILL.md
and use `opportunity_type`: `events/event-calendars` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- Followed and nofollow outbound link counts from `page.link_counts`.
- The publication date, when available.

For each calendar, explain what to check before submitting.

- Check for upcoming events and a recent update. If all the events have
  passed, treat the calendar as inactive.
- Open the live page. Make sure it lists events. A page about calendar
  software or a content planning calendar is not an event list.
- Read the rules: if a listing is free or paid, what the form asks for,
  and how long a review takes.
- Check if a listing gets a link to the site of the user, and if the
  link is followed or nofollow. The link counts of the page help.
- Check that the events on the list are of the market and the region
  of the user.
