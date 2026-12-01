# Nonprofits

## Goal

Find nonprofits in the user's market. For each result, show the nonprofit, its
page, and how to get in touch.

## What this type finds

- Nonprofit and charity sites: charitable, community, and voluntary
  organizations of the market.
- Nonprofit directories and networks.
- Partnership and sponsorship pages that ask companies for support.
- Pages for volunteers, donors, and in-kind gifts.
- Donor and partner lists that name the supporting companies.
- Resources, events, and annual reports of a nonprofit.

Giving programs have their own types in the Philanthropy group, for
example `philanthropy/corporate-giving`.

## The search

The type value is `orgs/nonprofits`. Follow "The search" in SKILL.md and use
`opportunity_type`: `orgs/nonprofits` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

A high type score tells you how closely the page fits the type. Use the checks
below to decide whether the opportunity suits the user. Explain what to check
before acting on the results.

- Check whether the nonprofit's mission aligns with the user's business and
  its customers.
- Check that the organization is real and in good standing. Read its
  annual report and its tax status, when the page states them.
- Read what a partner gets: named placement, event tickets, and use of
  the logo.
- Check the date. An old sponsor page can be out of use.
- Check what the partnership costs, how long it lasts, and how to end it.
- A gift made only for a link is easy for the public to see. Choose a
  cause that the user really supports.
