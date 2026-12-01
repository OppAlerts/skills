# Interview Opportunities

## Goal

Find interview programs in the user's market. For each result, show the
program, where it invites guests, and how to apply.

## What this type finds

- Interview series: written, audio, or video features with people of an
  industry.
- Founder, executive, and author interviews.
- Guest application pages, where a person asks to be a guest of a
  podcast or a video show.
- Pitch-a-guest and suggest-an-interviewee pages that take a suggestion
  for a guest.
- Expert question and answer features: short written interviews with one
  expert.
- Media request pages, where a reporter or a program looks for people to
  talk to.

The type score measures how closely the page fits the format regardless of
subject. A search with `similarity_target` set to `campaign` puts the pages
most relevant to the market first.

## The search

The type value is `experts/interviews`. Follow "The search" in SKILL.md and
use `opportunity_type`: `experts/interviews` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each program, explain what to check before applying.

- Read the past interviews. Check who the guests were, and if they are
  at the same level.
- Look at the reach of the program: its readers, listeners, or viewers.
- Find out if they must apply, pitch, or pay. Be careful with a program
  that asks for a fee.
- Ask about the interview format, how much time it takes, and what the guest
  needs to prepare.
- See if the published interview links to their site.
