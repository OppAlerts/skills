# Corporate Giving

## Goal

Find companies that give money, goods, or matching gifts. For each result,
show the company, its program rules, and how to apply.

## What this type finds

- Giving program pages: the charitable giving of a company and the
  causes that it supports.
- Matching gift pages, and pages where a donor checks if the employer
  matches a gift.
- Employee and workplace giving pages, and programs that pay a gift for
  volunteer hours.
- Corporate foundation pages with the guidelines and the grant
  application steps.
- Community grant pages, where a company funds local projects and says
  how to apply.
- Social responsibility and impact pages. Some of them ask for donation
  requests.

## The search

The type value is `philanthropy/corporate-giving`. Follow "The search" in
SKILL.md and use `opportunity_type`: `philanthropy/corporate-giving` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain what to check about each program before an application.

- Check the date. Read the deadline and the year of the guidelines.
- Many programs accept only registered nonprofits, or only groups in the
  cities where the company works.
- Match the request to the company's funding priorities and the causes it
  supports.
- Check how to apply. Some companies accept requests only through a form, and
  some accept them only by invitation.
- For matching gifts, check the minimum gift, the maximum, and the list
  of eligible groups.
- Open the live page before reaching out. The index shows the text as it
  appeared when OppAlerts collected the page.
