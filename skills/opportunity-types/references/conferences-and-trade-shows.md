# Conferences & Shows

## Goal

Find conferences and trade shows in the user's market. For each result, show
the event, its page, and how to reach the organizer.

## What this type finds

- Home pages of annual conferences, national conferences, and summits,
  often with the year in the title.
- Pages of trade shows, trade fairs, exhibitions, conventions, and
  business expos.
- Pages of online conferences and summits, and of events that are both
  online and in person.
- Agenda and speaker pages with the schedule, the keynote speakers, and
  the sessions.
- Exhibitor pages with the exhibitor list, the floor plan, and how to
  reserve a booth.
- Sponsor and registration pages with a sponsor prospectus, the ticket
  prices, and the early registration deadline.

Some results are event calendars that list many events. Read each page.

## The search

The type value is `events/conferences-and-trade-shows`. Follow "The search" in
SKILL.md and use `opportunity_type`: `events/conferences-and-trade-shows` in
`type_scores`.

News Index results include recent announcements and coverage of the events.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each event, explain what to check before acting on the result.

- Read the year in the title or the address. A page for a past year
  shows who took part, but they cannot join it.
- Check the date, location, and whether the event is in person, online, or
  both.
- Open the live page. Check that registration, the exhibitor form, or
  the sponsor prospectus is still open.
- Read the speaker list, the exhibitor list, and the attendee
  description. They must match the buyers of the user.
- Look for competitors. If they speak, exhibit, or sponsor, the event
  matters in the market. The links in `page.sections` can show links to
  the competitors of the campaign.
- Add the cost of the ticket, the booth or the sponsor package, the
  travel, and the staff time.
