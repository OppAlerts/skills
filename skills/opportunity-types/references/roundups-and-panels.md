# Expert Roundups

## Goal

Find expert roundups and requests for expert input in the user's market. For
each result, show the site, the roundup or request, and how to contribute.

## What this type finds

- Expert roundup articles: one question, with short answers from several
  named experts.
- Calls for expert contributions that ask experts to send a quote, a
  tip, or a prediction.
- Expert advice and prediction features.
- Expert panels and panel discussions, written or live.
- Requests for expert comment, where a writer looks for experts on a
  subject.

The type score measures how closely the page fits the format regardless of
subject. A search with `similarity_target` set to `campaign` puts the pages
most relevant to the market first.

## The search

The type value is `experts/roundups-and-panels`. Follow "The search" in
SKILL.md and use `opportunity_type`: `experts/roundups-and-panels` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each page, explain what to check before contributing.

- Check the deadline. If submissions have closed, note the publisher and look
  for its next call.
- Read other articles of the site. Find out who reads it.
- Be careful with a roundup with a very long list of names. An answer
  can be lost in it.
- See if contributors get a link, and what type of link. See `page.sections`
  for outbound links and their `rel` values.
- Contribute only if the user has a specific answer grounded in their
  expertise.
