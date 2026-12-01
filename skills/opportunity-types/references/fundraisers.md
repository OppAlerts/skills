# Fundraisers & Events

## Goal

Find charity events and fundraisers in the user's market that accept sponsors,
prizes, or donations. For each result, show the event, what it asks for, and
how to reach the organizer.

## What this type finds

- Event pages: a gala, a benefit dinner, a charity ball, or a golf
  tournament with its date and its goal.
- Auction pages that ask for items, and pages that explain how to donate
  an item.
- Event sponsorship pages with the sponsor levels, the table prices, and
  the benefits for sponsors.
- Event lists of the upcoming charity events of a city or a cause. Some
  let you submit an event.
- Fundraising guides with ideas, tools, or steps to run a fundraiser.
- Cause pages: how to support a group, host a fundraiser for it, or
  give.

## The search

The type value is `philanthropy/fundraisers`. Follow "The search" in SKILL.md
and use `opportunity_type`: `philanthropy/fundraisers` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each event, explain what to check before sponsoring or donating.

- Check the event date and year, then find the deadline to sponsor or donate
  an item.
- Check who attended past events and how many people came.
- Look at the sponsor levels, and at how past sponsors were named.
- Look at the mission, the history, and the other events of the
  organizer.
- A table, an item, and a sponsor level each cost a different amount.
  Compare them with the audience.
- Open the live page before reaching out. The index shows the text as it
  appeared when OppAlerts collected the page.
