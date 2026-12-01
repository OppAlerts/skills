# Academic Journals

## Goal

Find journal and research pages in the user's market. For each result, show
the site, the journal or paper, and its publisher.

## What this type finds

- Journal home pages: the front page of an academic, trade, or
  professional journal, with its scope, its current issue, and its
  archive.
- Editorial board pages and author guidelines that name the editors and
  explain how to submit a paper.
- Journal articles and scholarly articles: single papers on a subject of
  the market.
- Journal lists and indexing services: databases and directories that
  list the journals of a field.
- Dissertation and thesis pages, and the checklists, workshops, and
  editing services around them.
- Business and industry journals, less formal than a scholarly journal.
- Some results are publications with the word journal in their name that
  are not research journals.

## The search

The type value is `academic-journals`. Follow "The search" in SKILL.md and use
`content_type`: `academic-journals` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain how the user can use these pages.

- They show what researchers write about the market: the subjects they
  study, the words they use, and the journals the market reads.
- An editorial board page names the people who judge the work of a
  field. A journal page names its authors.
- Note authors or publishers that come up repeatedly. They may be worth
  reading, citing, or contacting.

Explain what to check on each page.

- Check that it is a research journal. Look for a stated scope, an
  editorial board, and author guidelines. A page with the word journal
  in the title can be a news site or a diary.
- Read the date of the current issue. A journal with no new issue for
  years does not show what the market studies now.
- Check whether the full paper is accessible before relying on it. Some
  journals make only the abstract available.
- Check the publisher. Look for a university, a society, or a known
  publisher. Be careful with a journal that has no record outside its
  own site.
- Match the subject to the market. A journal of a wide field can hold only a
  few papers for the user. Read the titles first.
- Check the cost. Author guidelines can state fees. Read them before a
  plan to submit a paper.
