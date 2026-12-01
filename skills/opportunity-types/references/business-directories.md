# Business Directories

## Goal

Find business directories in the user's market. For each result, show the
directory, the listing or submission page, and how to get listed.

## What this type finds

- General business directories: lists of companies with a search by
  name, category, or place.
- Trade and industry directories: lists of the companies of one trade or
  one industry.
- Local business directories of one city or region, and local listing
  and citation sites.
- Pages with a form to add, list, or submit a business.
- Claim pages, where a business takes control of a listing that already
  exists.
- Free listing pages, often next to a paid listing with more features.

Member directories and vendor directories can also come back. Each has
its own type in the Directories group:
`directories/association-member-listings` and
`directories/vendor-and-supplier-directories`.

## The search

The type value is `directories/business-directories`. Follow "The search" in
SKILL.md and use `opportunity_type`: `directories/business-directories` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each directory, explain what to check before listing the business.

- Open the page. Check that the directory is active, with recent
  listings and working links.
- A directory with a clear subject, an editor, and real businesses is
  better than a list of thousands of unrelated links.
- Compare the free listing with what the paid listing includes.
- Check if a listing links to the business site, and if the link is
  followed. The links out of the page are in `page.sections`, each with
  its `rel` values.
- Look for listings in the user's market. Existing competitor listings are a
  good sign.
- Use the same business name, address, and phone number in every
  listing.
