---
name: pagerank-history
description: Show monthly OppAlerts PageRank for one or more websites. Include the latest score and the change since the first recorded month. Requires no campaign and uses no index searches. Use when the user asks how established a site is, when its score changed, or how sites, prospects, or competitors compare over time.
---

# PageRank History

## Goal

Show each site's latest PageRank, the change since its first recorded month,
and the history in between. That history helps the user see how established
the site is and how its score has changed.

## What the tool returns

- For each host: the PageRank and the PRoT of each month, at three
  levels: the host itself, its www variant, and its registrable domain.
- `pr_newest`: the newest PageRank of each level.
- `pr_change`: the change of the PageRank since the first month that
  held one, at each level.
- OppAlerts calculates PageRank on a scale of 0 to 100 for a host or domain
  based on the sites that link to it. Monthly measurements go back to
  July 2017. It is not a traffic estimate, not a topic score, and not a Google
  score.
- PRoT (PageRank over Time) is the sum of the monthly PageRank values.
  A high PRoT comes from a high PageRank, a long history, or both.

## Before the call

1. Get the sites from the user. A bare host, a subdomain, or a full
   URL is correct. Only the host is kept, and a leading www. is
   removed.
2. The tool rejects lists with more than 100 hosts. If the user provides more,
   explain the limit and ask before splitting the list. Each batch uses one
   call.
3. This tool needs no campaign. If the user asks for the sites of a
   campaign, call `campaigns_organizations` with the campaign id from
   `campaigns_list`, and use the hosts that it answers.

## Steps

1. Call `linkgraph_history` with:
   - `hosts`: the list of hosts

   Do not send `sort`. The answer is always in the order of `hosts`. For
   another order, sort `results` yourself after the answer:
   `results[x].pr_newest.domain` to compare several sites, the strongest
   domain first. `results[x].pr_newest.host` when the user asks about the
   host itself, for example a blog on its own subdomain.
   `results[x].pr_change.domain` when the user asks which sites grew or
   fell the most.

This tool has its own daily limit, separate from the index search limit and
the one-search-at-a-time rule. Check `account_calls_left` under `tools`.

## What to include in the results

For each host, in the order of the answer, or in the order that you sorted
`results`:

- The host as the user sent it (`query`).
- If `found` is false, the PageRank database has no data for the host.
  Say so, and show nothing more for it.
- The first and the last month with a score (`first_month`,
  `last_month`).
- The newest PageRank of the domain, the host, and the www variant
  (`pr_newest`), and the change of each since the first month
  (`pr_change`). A level with no data is null. Say "no data".
- The history from `months`. For a long history, show the first month,
  the last month, and the months with a large change, unless the user
  asks for every month. Each month has `domain`, `host`, and `www`,
  each with `pr` and `prot`, or null.

For several hosts, a short table with one row for each host: the host,
the newest domain PageRank, the change, and the first month.

Explain what to look for in the history.

- A long, steady line: an established site.
- A sudden jump: usually a redirect, a merger, or a relaunch.
- A long decline: check that the site still publishes.
- An empty month: no measurement for that month.
- The host and the domain can differ by a lot. A strong domain can
  carry a weak subdomain.

## If a tool returns an error

- `backend_error`: the PageRank database did not answer. Try again in a
  few minutes. If it fails again, give the user the sentence.
- The daily limit has been reached (`daily_limit`). The tool returns a message
  without an error code. Call `account_calls_left` and give the user the reset
  time from `resets_at` (UTC).
- For other errors, the response starts with a short code, a colon, and a
  message. Relay the message. To look up the code, call `docs_search` with the
  code in `query`.

## Rules

- Show only hosts and numbers that the tool answered. Do not add
  numbers from memory.
- Never ask for a password or token in the chat.
- For questions about OppAlerts, including its tools, fields, limits, and
  errors, call `docs_search`, then `docs_get` with the `path` of the best
  result. Use that page to answer. These tools don't use the daily index
  search limit.
