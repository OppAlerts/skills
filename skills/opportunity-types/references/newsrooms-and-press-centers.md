# Newsrooms

## Goal

Find newsrooms for organizations in the user's market. For each result, show
the organization, its newsroom or press page, and who speaks for it. Newsrooms
publish their own organization's news and rarely accept outside submissions.
Use them to research the organization and find press contacts.

## What this type finds

- Corporate newsrooms with the news releases, announcements, and media
  contacts of a company.
- Association newsrooms of trade bodies and professional groups.
- University newsrooms with research news and the names of experts.
- Government newsrooms with announcements and the contacts of the press
  office.
- Nonprofit newsrooms with news about the work of a charity or a group.
- Media contact and press office pages that name the user or the
  address that journalists must use.
- Press kit and media resource pages with logos, photos, fact sheets,
  and background for journalists.

## The search

The type value is `media/newsrooms-and-press-centers`. Follow "The search" in
SKILL.md and use `opportunity_type`: `media/newsrooms-and-press-centers` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain what to check about each newsroom.

- The date of the newest release shows if the newsroom is active.
- Read the releases to see what the organization chooses to announce.
- A result with an `org` key tells what the organization is to the
  campaign, for example a competitor.
- A named person is more useful than a general address.
- A university, a trade body, and a company are very different sources.
- Open the page and check that the press kit's logos and facts are current.
