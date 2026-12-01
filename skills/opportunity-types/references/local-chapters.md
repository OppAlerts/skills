# Chambers, Local Chapters

## Goal

Find chambers of commerce and local chapters in the areas the user serves. For
each result, show the chamber or chapter, its page, and how to get in touch.

## What this type finds

- Local, county, regional, and state chambers of commerce, with their
  member pages and join pages.
- Local, regional, and state chapters of national associations,
  societies, and nonprofits.
- Chapter directories and locator pages of one national group.
- Chapter events, meetings, and leadership pages.
- Sponsorship and membership pages of a chapter, with dues and forms.
- Pages that tell how to start a chapter.

## The search

The type value is `orgs/local-chapters`. Follow "The search" in SKILL.md and
use `opportunity_type`: `orgs/local-chapters` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

A high type score tells you how closely the page fits the type. Use the checks
below to decide whether the opportunity suits the user. Explain what to check
before acting on the results.

- Look for chapters in the user's service area, where membership can offer a
  local benefit.
- Look for events or news from the past few months to see whether the chapter
  is active.
- Read the dues and the member rules. Some groups need a business
  license, or accept only some businesses.
- Find out if members get a listing in a member directory, and if the
  listing has a link.
- Compare the benefits to the cost. Ask what each sponsor tier
  includes.
- Find the volunteer officer who handles members or sponsors.
