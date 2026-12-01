# Association Directories

## Goal

Find association directories in the user's market. For each result, show the
organization, the directory or membership page, and how to join.

## What this type finds

- Member directories: searchable lists and rosters of the members of an
  association, a society, or a chamber of commerce.
- Lists of corporate members, member companies, and associate members,
  with a profile for each.
- Pages that name the partners and sponsors of an organization.
- Directories of certified firms, accredited members, and approved
  providers.
- Lists of the local chapters of an organization.
- Membership pages that explain how to join, list the benefits, and hold
  the application form.

A directory page shows who is already listed. A membership page shows
how to join.

## The search

The type value is `directories/association-member-listings`. Follow "The
search" in SKILL.md and use
`opportunity_type`: `directories/association-member-listings` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each directory, explain what to check before joining.

- Check eligibility, fees, annual renewal, and whether the association needs
  to approve the application.
- Open the directory. Check that it lists current members and that a
  profile shows a link to the member site.
- Check if the listings link to member sites, and if the links are
  followed. The links out of the page are in `page.sections`, each with
  its `rel` values.
- Look for competitors and relevant peers in the directory to see whether it
  fits the user's market. In `page.sections`, a link with an `org` key points
  to an organization of the campaign, such as a competitor.
- Ask who uses the directory: buyers, journalists, or only members.
- A membership has a yearly price. Compare it with all the benefits, not
  only with the listing.
