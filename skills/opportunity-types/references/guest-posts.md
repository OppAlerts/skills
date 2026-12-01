# Guest Posts

## Goal

Find sites in the user's market that accept guest articles. For each result,
show the site, its contributor guidelines, and how to reach the editor.

## What this type finds

- Pages that invite guest writers to contribute.
- Contributor and author guidelines.
- Editorial guidelines and rules for article submissions.
- Calls for contributors, and pages that say that writers are wanted.
- Pitch guidelines that tell how to send an idea to an editor.
- Guest column pages of news and trade publications.

The sites are business blogs, community sites, and trade publications.
The type score depends on the type of page, not on its subject. A page
on a subject outside the market can score as high as a page on it. The
search with `similarity_target` `campaign` puts the pages nearest to the
market first.

## The search

The type value is `content/guest-posts`. Follow "The search" in SKILL.md and
use `opportunity_type`: `content/guest-posts` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each site, explain what to check before pitching.

- Check the date of the latest posts. A site that does not publish any
  more will not publish theirs.
- Open the guidelines. Check that they are still current and that the
  site takes new writers.
- Check the length, accepted topics, originality requirements, and rules for
  links in the article and author bio.
- Check that the readers are the people they want to reach.
- Some sites charge a fee or mark a post as sponsored. Read the page
  before the pitch.
- Read two or three posts. Check the domain PageRank (`pr_domain`) and
  the host PageRank (`pr_host`).
- To reach the editor, use the contact pages in `page.meta.contact` and
  the contacts in `page.sections`.
