# Blogrolls

## Goal

Find blogrolls in the user's field. For each result, show the site, the list
of recommended sites, and how to ask to be added.

## What this type finds

- Blogrolls: lists of blogs that a site owner reads and recommends, in
  a sidebar, in a footer, or on a page.
- Pages that name the blogs that the owner loves, reads, or follows.
- Recommended sites and useful links pages.
- Lists of related sites and partner blogs.
- Blogroll submission pages that tell how to ask for an addition.
- Link lists that work like a blogroll.

## The search

The type value is `links/blogrolls`. Follow "The search" in SKILL.md and use
`opportunity_type`: `links/blogrolls` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The outbound links of the page, followed and nofollow, from
  `page.link_counts`.
- The publication date, when available.

For each list, explain what to check before reaching out.

- Check that the site and the sites it recommends are relevant to the user's
  field.
- Check the date of the latest post and look for broken links in the list.
- Count the links. A page with hundreds of links to unrelated sites is
  not a list that people read.
- Read the terms: if the owner takes additions, if the owner asks for a
  link back, and who to contact.
- Check if the links are followed or nofollow, from the link counts.
