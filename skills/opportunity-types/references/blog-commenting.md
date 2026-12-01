# Blog Commenting

## Goal

Find blog posts and articles in the user's market that are open for comments.
For each result, show the site, the post, and its comment form.

## What this type finds

- Blog posts with a comment form that is open.
- Posts that show a comment policy, which says what comments the site
  welcomes.
- Article pages and discussion threads on news and community sites where
  readers write comments.
- Posts that have no comments yet, so a first comment gets more
  attention.
- Pages that give advice about blog commenting, and services that sell
  it.

Skip pages that only give advice about commenting or sell it as a service.
Posts with closed comment forms can also appear, so check each result.

## The search

The type value is `community/blog-commenting`. Follow "The search" in SKILL.md
and use `opportunity_type`: `community/blog-commenting` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each page, explain what to check before commenting.

- A very old post can have a comment form that nobody reads or reviews.
  Choose posts with a recent date or recent comments.
- Open the post. Check that the form is open and that the page does not
  say that comments are closed.
- Read the comment policy. Many sites remove comments that only promote
  a business or that add a link with no value.
- Read the other comments. Real readers with real questions are a better
  sign than many short, generic comments.
- A useful comment takes time to write. Do not write the same comment on
  many sites.
- Some sites review comments before publishing them. A comment may take time
  to appear or never go live.
