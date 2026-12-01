# Quizzes

## Goal

Find quiz pages and hubs in the user's market. For each result, show the site,
the quiz or hub, and whether the site accepts or embeds quizzes.

## What this type finds

- Online quizzes: personality, knowledge, and trivia quizzes.
- Self-assessment tools and readiness assessments that give a score.
- Skills assessments and practice tests.
- Collections and hubs that list many quizzes.
- Pages with embed code, so that other sites can show a quiz.
- Pages that take a submitted quiz.
- Quiz maker and quiz builder pages.

Read each page to see whether it offers a quiz-making tool or a place to
publish a quiz.

## The search

The type value is `content/quizzes`. Follow "The search" in SKILL.md and use
`opportunity_type`: `content/quizzes` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each page, explain what to check before making or submitting a quiz.

- Check when the quiz or the hub was last updated.
- Open the quiz. Check that it works and shows a result.
- Check if the site takes quizzes from outside, if it allows embedding,
  and what it does with the answers and the email addresses that it
  collects.
- Check that the readers who take the quiz are their market.
- Weigh the time it takes to design and test the quiz against the site's
  audience.
- Check if the result page or the embed code links back to the maker of
  the quiz.
