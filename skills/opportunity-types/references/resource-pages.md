# Resource Pages

## Goal

Find resource pages in the user's market. For each result, show the site, the
resource page, and how to suggest a resource.

## What this type finds

- Resource hubs and libraries of guides, tools, and documents on one
  subject.
- Short lists of useful links that the owner recommends.
- Industry resource directories of vendors, organizations, tools, and
  documents.
- Subject guides and research guides of libraries, schools, and
  universities.
- Support and community resource lists of nonprofits, public bodies,
  and community groups.
- Partner resource pages of an organization.
- Suggestion pages with a form or an address to propose a resource.

## The search

The type value is `links/resource-pages`. Follow "The search" in SKILL.md and
use `opportunity_type`: `links/resource-pages` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each page, explain what to check before suggesting a resource.

- Open the page and try a few links. Many broken links can suggest poor
  maintenance. A few may give the user a chance to suggest a working
  replacement.
- Check that the user's resource fits the topics the list covers.
- Check who is listed. A page that lists only the owner's own pages
  will not take outside pages.
- Read the rules for who can suggest a resource. Follow them.
- Check the audience. A school page serves students. A business page
  serves buyers. The resource must help those readers.
- Some resource pages sell the place. A free suggestion is the normal
  case.
