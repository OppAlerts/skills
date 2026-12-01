# Wiki Contributions

## Goal

Find wikis and knowledge bases in the user's field that accept outside
references. For each result, show the wiki, the page, and the editing rules.

## What this type finds

- Community wikis that any registered person can edit.
- Community-edited encyclopedia articles that ask for better sources,
  and the help pages on how to cite them.
- Product and company knowledge bases that let users suggest a change.
- Pages that let outside people propose a change to the text.
- Contribution guidelines: how to take part, which sources are allowed,
  and how to get an account.
- Community portals with the recent changes and the open tasks.

## The search

The type value is `links/wiki-contributions`. Follow "The search" in SKILL.md
and use `opportunity_type`: `links/wiki-contributions` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- Followed and nofollow outbound link counts from `page.link_counts`.
- The publication date, when available.

For each wiki, explain what to check before editing.

- Read and follow the wiki's rules for sources, edits by people connected to
  the subject, and paid edits.
- Check that the user can edit. Some wikis need an account, a waiting time, or
  an invitation. Some pages are locked.
- Ask what a neutral reader would learn from the source. Skip sources that
  only repeat a sales claim.
- Read the link counts. Many wikis mark outside links as nofollow. A nofollow
  link still gives readers a path to the user.
- Check the date of the page. An active page has recent changes.
- Other editors can remove an edit. Keep a record of each change.
- Wiki communities remove edits that look like advertising. Add real
  value to an article, not only a link.
