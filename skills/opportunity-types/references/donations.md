# Donations

## Goal

Find groups that ask for donations or recognize donors. For each result, show
the group, what it asks for, and how to get in touch.

## What this type finds

- Donation request pages. Some pages give a request form and the rules.
- In-kind donation programs that take goods, products, or services. Some
  ask for items for a prize table or an auction.
- Donor recognition pages such as donor lists, donor walls, and honor rolls.
- Ways to give pages, for example major gifts, planned giving, and
  donor-advised funds.
- Donor research pages: who funds a cause, and which foundations give to
  which topics.
- Wish lists of the goods that a group needs now.

## The search

The type value is `philanthropy/donations`. Follow "The search" in SKILL.md
and use `opportunity_type`: `philanthropy/donations` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain what to check about each group before a gift.

- Check the date. A wish list or a request page can be out of date. Find
  a current page or a recent post.
- Check whether the group accepts money, goods, or both, and which goods it
  accepts.
- Look at the donor list of the group. Check if it shows names, levels,
  and links.
- Look for the mission, the location, and the legal status of the group.
- Add the value of the goods and the time that it takes to deliver them.
- Open the live page before reaching out. The index shows the text as it
  appeared when OppAlerts collected the page.
