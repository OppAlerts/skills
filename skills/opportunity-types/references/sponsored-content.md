# Sponsored Content

## Goal

Find publishers in the user's market that sell sponsored content. For each
result, show the site, its offer, and how to reach the publisher.

## What this type finds

- Sponsored post and article offers: a brand can pay for a post on the
  site.
- Advertorial packages: a paid article with a fixed price and a fixed
  list of what the brand gets.
- Paid guest post pages: sites that charge a fee for a contributed
  article.
- Brand studio and content studio pages for the teams that produce paid
  content.
- Partner content and paid partnership pages: how a brand works with a
  publisher.
- Guideline and disclosure pages: the rules for a sponsored post, and
  the label that marks it.
- Sponsored posts. A page that is a sponsored post shows that its site
  publishes them.

A free guest post is in another type, `content/guest-posts`.

## The search

The type value is `advertising/sponsored-content`. Follow "The search" in
SKILL.md and use `opportunity_type`: `advertising/sponsored-content` in
`type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each publisher, explain what to check before paying.

- Check how the site marks a sponsored post and its links. The result
  has the follow, nofollow, and sponsored link counts of the page in
  `page.link_counts`.
- Ask whether the price covers writing, editing, and promotion, and how long
  the post will stay live.
- Find out who approves the text, and if the user can change it.
- Read some past sponsored posts. Check their quality and the brands
  that paid for them.
- A site that sells posts on any subject can harm the brand. Check its
  audience and its other content.
- Open the page to see that the offer is open, and read the rules.
