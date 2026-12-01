# Blogs

## Goal

Find blogs that cover the user's market. For each result, show the blog, the
matching page, and how to reach the writer.

## What this type finds

- Independent blogs. One person or a small team writes about a subject
  that they care about.
- Company blogs with news, advice, and thought leadership. Competitors
  and partners run these too.
- Professional blogs. Practitioners, such as lawyers, doctors, or
  engineers, write about their field.
- Niche blogs on a narrow subject, with a small and loyal audience.
- Blog directories and best-of lists that name the blogs of a field.
- Blog home and archive pages: the latest posts, the older posts, and
  the page about the author.
- Guest post invitations and guidelines for outside writers.

## The search

The type value is `media/blogs`. Follow "The search" in SKILL.md and use
`opportunity_type`: `media/blogs` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain what to check about each blog before outreach.

- Check the date of the newest post. A blog with no post for a year is
  not a target.
- Check how often it publishes. Read the dates on the archive page.
- Find out who writes the blog, and if this person is known in the
  field.
- Read the recent posts and comments to see whether the blog reaches the
  user's buyers.
- Find the rules for outside posts. Many blogs say what they accept and
  what they refuse.
- A result with an `org` key that marks the site as a competitor is a
  company blog of a competitor. It is research, not a target.
- Check the domain PageRank. Add `pr_domain_min` to drop blogs with
  little standing.
