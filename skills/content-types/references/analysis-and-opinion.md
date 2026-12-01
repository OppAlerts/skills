# Analysis & Opinion

## Goal

Find analysis and opinion pages in the user's market. For each result, show
the site, the piece, and its writer or outlet.

## What this type finds

- Op-eds and opinion pieces: a named writer argues a position.
- Editorials: the view of the editors of a publication, and the pages of
  the editorial board.
- Columns: regular commentary by one writer.
- Market and industry analysis: pages that study a sector, a trend, or a
  company, in financial, economic, technical, or business terms.
- Deep dives and explainers: long pages that say what an event means for
  a reader.
- Thought leadership: pages in which a company or an executive gives a
  point of view, such as "the case for" or "the case against" a choice.
- Pages that say "our take" or "our view" give the opinion of a company
  about its own market, not of an independent editor.

## The search

The type value is `analysis-and-opinion`. Follow "The search" in SKILL.md and
use `content_type`: `analysis-and-opinion` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain how the user can use these pages.

- Use these pages to see what the market debates, which positions writers
  take, and which outlets cover the subject.
- A person who writes the opinion pieces and analysis of a market is an
  expert that the market already listens to. The outlet that prints them
  is a publisher worth knowing.
- Note whom the writer quotes and whose arguments they respond to.

Explain what to check on each page.

- Separate fact from opinion. Read who wrote the page and for whom. An
  editorial and a paid company page can look alike.
- Check the date. An analysis of last year can be wrong now. The News
  Index list shows what is current.
- Check the writer's name and role, then read some of their other work.
- Read the evidence. Look for data, sources, and links in the page. A
  page with none gives only a view.
- Check the rules of the outlet. To write for it, find its page on how
  to submit an opinion piece.
- Check the audience. Read who the outlet serves. A strong site with the
  wrong readers does not help.
