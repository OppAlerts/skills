# Resource Lists

## Goal

Find resource lists in the user's market. For each result, show the site, the
list, and who maintains it.

## What this type finds

- Curated link lists: a person or a team picks the best pages on a topic
  and links to them.
- Resource centers and knowledge hubs: a section of a site that holds
  the guides, the reports, and the files of one organization.
- Document and media libraries: files to download or to watch, sorted by
  topic or by type.
- Reading lists of books, articles, or papers for a field.
- Learning libraries: a collection of material for people who want to
  learn one subject.

## The search

The type value is `resource-lists`. Follow "The search" in SKILL.md and use
`content_type`: `resource-lists` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain how the user can use these pages.

- Use these lists to find the publishers, tools, and ideas people in the
  market recommend.
- The keepers of these lists are experts and influencers. A person or an
  organization that curates a field knows it well and has an audience
  that reads the list.
- A resource list can also be a place for a page of the user. Note
  each keeper, and read how each list takes new entries.

Explain what to check on each page.

- Open a few links to check whether someone still maintains the list. Many
  broken links suggest it may be out of date.
- Check the rules for entries. Some lists take only pages that they
  pick. Others have a form to suggest a page.
- Check the audience. A list for students and a list for professionals
  have different readers.
- Check who is on it. If the list links to competitors and not to the user,
  that is a lead. The links are in `page.sections`.
- Check the outbound links in `page.link_counts`. A list that links out freely
  can link to the user. A page with no outbound links will not.
