# Link Directories

## Goal

Find link directories in the user's market. For each result, show the
directory, its submission page, and its rules for links.

## What this type finds

- Web and link directories: general lists of sites, sorted by category.
- Niche, blog, and resource directories: lists of the sites of one
  subject or one industry.
- Pages with a form to submit a site, add a URL, or suggest a website.
- Business listing sites that list a business with its name, address,
  and website.
- Pages of useful links that the owner of a site collects, sometimes
  with a rule that asks for a link in return.
- Featured listing pages that sell a prominent place in a directory.

The search finds directories of varying quality. Review each one before
recommending it.

## The search

The type value is `directories/link-directories`. Follow "The search" in
SKILL.md and use `opportunity_type`: `directories/link-directories` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each directory, explain what to check before submitting.

- The directory must serve their subject, their trade, or their place. A
  general directory with no subject is a weak choice.
- Read the page. Look for an editor, review rules, and a clear list of
  categories. Be careful with a directory that takes any site.
- Check the links. `page.link_counts` counts the follow, nofollow,
  sponsored, and ugc links out of the page. A directory with only
  nofollow links gives less value.
- A directory that asks for a link back trades links. It does not choose
  sites on their merit.
- Check the domain PageRank (`pr_domain`). To drop the sites with little
  standing, search again with `pr_domain_min`.
- Check what a featured listing costs and how much time each form takes.
