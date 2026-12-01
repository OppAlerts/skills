# Expert Directories

## Goal

Find expert directories and lists in the user's market. For each result, show
the list, the site, and how to get listed or whom to contact.

## What this type finds

- Expert directories: searchable lists of named specialists by topic.
- Expert networks: services that connect experts with people who need
  them.
- Find-an-expert pages, where a visitor asks for a specialist.
- Speakers bureaus and consultant directories: lists of people who speak
  or advise for a fee.
- Lists of thought leaders and key opinion leaders that a market already
  follows.
- Expert witness directories: lists of experts for legal cases.
- Expert profile and team pages, where a company or a group shows its
  own experts.

The type score measures how closely the page fits the format regardless of
subject. A search with `similarity_target` set to `campaign` puts the pages
most relevant to the market first.

## The search

The type value is `experts/expert-directories`. Follow "The search" in
SKILL.md and use `opportunity_type`: `experts/expert-directories` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each list, explain what to check before applying.

- A list of an association or a known publisher is stronger than a list
  that anyone can join.
- Look for a recent update. A list that no one updates does not send
  people.
- Find out whether listings cost money and how the directory vets experts.
- See what link a profile gets, and what type of link. See `page.sections` for
  outbound links and their `rel` values.
- The expert must meet the rules of the list, and the topic must match.
