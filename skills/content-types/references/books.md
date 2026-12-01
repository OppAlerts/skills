# Books

## Goal

Find book recommendations in the user's market. For each result, show the
site, the reading list, and who put it together.

## What this type finds

- Best-books lists: a list of the best books on a subject.
- Reading lists from a teacher, a company, or an expert for a person who
  wants to learn the subject.
- Must-read and essential reading pages: short lists of books that a
  field treats as basic.
- Book recommendation pages, in which a person explains why they suggest
  a book.
- Further reading and suggested reading sections at the end of a page or
  a course.
- Bookshelf pages: the shelf of a person or a company.
- This type matches reading lists. Bookshops and pages for individual titles
  fall outside it.

## The search

The type value is `books`. Follow "The search" in SKILL.md and use
`content_type`: `books` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

Explain how the user can use these pages.

- Use the lists to see which books teach the basics, which authors people in
  the market cite, and which ideas keep coming up.
- An author on many lists is a recognized expert. The user or company
  that makes a good reading list knows the field well.
- Read the books first, then contact both.

Explain what to check on each page.

- Count how many lists recommend each book. Repeated recommendations show
  broader agreement about what people in the field should read.
- Check the date. Look at the year of the list and the year of each
  book. A list of old books can miss new ideas.
- Check who made the list. A teacher, an expert, and a book seller do
  not have the same aim.
- Check for paid placement. Some lists link to a shop. Read the page for
  notes about affiliate links.
- Check the fit. A reading list for students does not tell what
  practitioners read.
- Check if the page accepts a suggestion. Some list owners add books
  that readers suggest. Look for a way to send one.
