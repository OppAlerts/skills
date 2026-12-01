# Expos, Vendor Booths

## Goal

Find exhibitions in the user's market that are looking for vendors. For each
result, show the event, the exhibitor page, and how to reach the organizer.

## What this type finds

- Exhibitor prospectus pages with the booth sizes, the prices, and the
  rules.
- Exhibitor application and registration pages.
- Calls for exhibitors from events that look for vendors now.
- Exhibitor lists that name who exhibits, competitors included.
- Vendor fairs, trade fairs, and commercial exhibitions.
- Product showcases, startup showcases, and demo days.
- Exhibitor service pages: floor plans, move-in times, and booth rules.

## The search

The type value is `events/expos-and-booths`. Follow "The search" in SKILL.md
and use `opportunity_type`: `events/expos-and-booths` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each event, explain what to check before booking.

- Read the event date and the last day to apply. A prospectus for a
  past year is old.
- Add up booth costs, travel, and staff time. Use the total to decide how many
  leads would justify exhibiting.
- Read the exhibitor list. Check that the exhibitors sell products like
  the user's, or sell to the same buyers.
- Check whether buyers attend in addition to other vendors.
- Read the rules for products, booth setup, and sales on the floor.
