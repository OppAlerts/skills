# Press Releases

## Goal

Find places that accept press releases. For each result, show the newswire or
site, its submission instructions, and how to get in touch.

## What this type finds

- Distribution services and newswires that send a release to many
  outlets. Some are free and some are paid.
- Submission pages of news sites and blogs: how to send a release or an
  announcement to an editor, and in what format.
- News tip pages, where a newsroom asks for story ideas and news tips.
- Media centers, press rooms, and press kit pages, where an organization
  keeps its own releases.
- Media alerts and announcement pages: release text that starts with a
  date line and a contact for the press.

## The search

The type value is `media/press-release-distribution`. Follow "The search" in
SKILL.md and use `opportunity_type`: `media/press-release-distribution` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each place, explain what to check before sending a release.

- A high type score tells you how closely the page fits the type. Use the
  checks below to decide whether the opportunity suits the user.
- Read the outlet's submission rules, including accepted topics, length
  limits, and exclusions.
- Check what the distribution service charges, what the fee covers, and which
  outcomes it leaves open.
- Look at the releases that the site already runs. Recent releases about
  the market are a good sign.
- A site that has run no release for a year can be inactive. Open the
  page to check that it is live.
- Check the domain PageRank (`pr_domain`), the host PageRank
  (`pr_host`), and the topics of the site.
- The result lists the links of the page in `page.sections`. Then read
  how the outlet treats links in a release.
