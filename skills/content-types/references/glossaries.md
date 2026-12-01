# Glossaries

## Goal

Find glossaries in the user's market. For each result, show the site, the
glossary, and the publisher that maintains it.

## What this type finds

- Term and definition lists: one page with many terms, each with a short
  meaning, often in alphabetical order.
- Acronym and abbreviation lists that give the long form of each short
  form that a field uses.
- Plain-language explainers that translate the jargon of a field for a
  buyer who is new to it.
- Technical dictionaries: longer reference pages that a trade body, a
  vendor, or a standards group keeps for its own field.
- Single-term pages inside a glossary: a page for one term, linked from
  an index of terms.

## The search

The type value is `glossaries`. Follow "The search" in SKILL.md and use
`content_type`: `glossaries` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain how the user can use these pages.

- Use glossaries to see which terms buyers know, which acronyms the industry
  uses, and where publishers define the same word differently.
- A publisher that keeps a full glossary has put time into the field. It
  owns the question "what is this term".
- Note the trade bodies, the vendors, and the educators in the results.
  They are candidates for outreach, quotes, and partnerships.

Explain what to check on each page.

- Check how complete the list is. A list of 20 terms is thin. A list of
  200 terms with a page for each term is a source that other sites cite.
- Check who writes it. A page by a named expert or a trade body carries
  more weight than an unsigned page.
- Check the date. Terms change. A list that no one has updated for years
  can miss the words that buyers use now.
- Compare definitions across glossaries. If publishers disagree on a term, a
  new article could explain the different meanings.
- Check the site. Look at the domain PageRank (`pr_domain`). Read the
  glossaries of the strong sites first.
