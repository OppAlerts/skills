# Radio Shows

## Goal

Find radio programs and stations in the user's market. For each result, show
the program or station, its page, and how to get in touch.

## What this type finds

- Show and program pages of terrestrial, satellite, community, and
  internet radio stations.
- Talk radio and call-in show pages, with the host, the topics, and the
  schedule.
- Station schedule pages, and pages about the hosts of a program.
- Pages that tell how to be a guest or give an interview on a show.
- Radio advertising and show sponsorship pages, with the ways to buy air
  time.
- Radio directories and lists of programs for a region or a topic.

The type matches the page format. The campaign puts shows relevant to its
market first.

## The search

The type value is `audio-video/radio-shows`. Follow "The search" in SKILL.md
and use `opportunity_type`: `audio-video/radio-shows` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

A high type score shows how closely the page fits this type. Use these checks
to decide whether to pitch the show.

- Check that the show is on the air. A schedule page can be old. Look
  for a recent episode, a recent post, or a schedule of this season.
- Check whether the show takes guests and, if so, whether to use a form or
  contact a producer.
- Read the topics and the region of the show. A show that their buyers
  do not hear does not help them.
- Air time and sponsorship cost money. An interview is usually free, but
  it needs time and a good topic.
- A small community show and a large station give different results. Use
  `pr_domain` as one sign, and read the page for the rest.
