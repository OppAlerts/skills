# AMAs, Q&A

## Goal

Find AMAs and Q&A pages in the user's market. For each result, show the site,
the session or question, and how to participate.

## What this type finds

- Live ask-me-anything sessions, and the pages that announce or schedule
  them.
- Pages where a host asks for new guests, or for new sessions.
- Standing question and answer sites, where anyone posts a question and
  others post answers.
- Expert question pages and office hours, where a named expert answers
  questions.
- Live interviews, fireside chats, and town halls that take questions
  from the audience.
- Pages of questions that still wait for an answer.

A live session has a time limit. On an ongoing Q&A site, the user can look for
open questions to answer.

## The search

The type value is `community/ama-and-q-and-a`. Follow "The search" in SKILL.md
and use `opportunity_type`: `community/ama-and-q-and-a` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each page, explain what to check before taking part.

- Look for upcoming dates or a host that runs sessions regularly. Once a live
  session has ended, the user has missed that chance to join.
- Open the page. Check that the question is still open, or that the host
  still takes guests.
- Read the rules on self-promotion, links, and how to disclose a link to
  a business.
- Check that the people who read the answers are their buyers, or the
  people who influence them.
- A good answer takes time, and a live session needs preparation.
  Compare that time with the reach of the site.
- Many unanswered or old questions can mean that the community is not
  active.
