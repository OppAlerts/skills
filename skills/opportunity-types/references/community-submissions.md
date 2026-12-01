# Community Submissions

## Goal

Find sites in the user's market that accept community submissions. For each
result, show the site, what it accepts, and how to submit it.

## What this type finds

- Community portals and member platforms with a form for news and
  announcements.
- Community calendars that take events.
- Job listing pages that take new jobs.
- Knowledge bases and resource libraries that take a suggested resource.
- Showcase pages and member spotlights that feature a project or a piece
  of work.
- Community newsletters that take items from readers.
- Pages with guidelines for articles, stories, and press releases.

Some pages of this type are close to guest post pages. The Guest Posts type
(`content/guest-posts`) finds pages that ask for articles. Community
Submissions covers a wider range of submissions from the community.

## The search

The type value is `community/community-submissions`. Follow "The search" in
SKILL.md and use `opportunity_type`: `community/community-submissions` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each page, explain what to check before submitting.

- Look at the dates of the last items on the page. A calendar or board
  with no new items for a year is not active.
- Open the form or the page. Check that submissions are open and that
  the form works.
- Read who can submit. Some portals take items only from members, or
  only for one region or subject.
- Check that the community includes the audience the user wants to reach and
  that the submission is useful to them.
- Check for a fee for a listing or a promoted item, and for the time
  that a review takes.
- Some sites ask for a short text, an image, or a date. Prepare the item
  before the submission.
