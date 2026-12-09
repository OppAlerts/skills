---
name: site-contact-info
description: "Look up the contact details that one website publishes about itself: email addresses, phone numbers, social media accounts, and contact pages. Needs no campaign and uses no index searches. Use for link prospecting and PR research when the user asks how to reach a site, or wants the contact page or social media accounts of a domain. Use pagerank-history for the strength of a site."
---

# Contact Info

## Goal

Show the email addresses, phone numbers, social media accounts, and contact
pages that one site publishes about itself. Help the user choose the route
for the request.

## What the tool returns

- The tool returns the stored record of one host, merged from the pages
  that OppAlerts collected. Each value has the number of pages that hold
  it.
- `found`: whether a record exists for the site. When it is false, `record`
  is null. This is not an error.
- `resolved`: the host that the lookup used.
- `hosts`: the other hosts under the domain, with the page count of each.
  The main host and each subdomain have their own record.
- `truncated`: for each field that was cut to its first 1,000 members, the
  full number of members.
- `record`: the merged data of the site. It holds, among other fields:
  - `emails`: the email addresses.
  - `phones`: the phone numbers.
  - `accounts`: the social media accounts.
  - `social` and `rel_me`: links to social media pages.
  - `paths`: the paths of the site by kind, for example `contact`,
    `about`, and `partners`.
  - `locations`: the street addresses.
- The record is stored data, not a live read. OppAlerts does not check that
  an email address still accepts mail. The record has no data about
  people, such as journalist profiles or beats.
- The page count includes repeat collections of the same page. Compare the
  counts inside one field. Do not read a count as the number of pages on
  the site.

## Before the call

1. Get the site from the user. A bare domain, a subdomain, or a full URL is
   correct. Only the host is kept.
2. This tool needs no campaign. It is not an index search. It has its own
   daily count.
3. For several sites, make one call for each site.

## Steps

1. Call `siteinfo_site` with:
   - `site`: the domain, the subdomain, or the URL
2. Each list of the answer has at most 1,000 members. If `truncated` names
   a field that the user needs, tell the user that the answer shows only the
   first 1,000 members of that field, and give the full number from
   `truncated`.
3. If `hosts` lists a separate host, such as a blog host, and the user wants
   to pitch an article, offer to look up that host too. A separate blog host
   often accepts articles.

## What to include in the results

- The host in `resolved`. If it differs from what the user sent, say so.
- If `found` is false, OppAlerts has no stored contact details for the
  host. Say so. The live site may still have a contact form, or show its
  details in an image. Show nothing more for it.
- The email addresses from `emails`, the most pages first.
- The phone numbers from `phones`, the most pages first.
- The social media accounts from `accounts`, and the links in `social` and
  `rel_me`.
- The contact pages from the `contact` paths in `paths`. Show each one as
  the host in `resolved` followed by the path, for example
  `example-hotels.com/contact`.
- The about and partner pages from `paths`, when the request needs them.
- The street addresses from `locations` (`street`, `city`, `region`,
  `postal`, and `country`), when the user asks for them.
- The other hosts from `hosts`, with their page counts.

For a long field, show the 10 values with the most pages, and offer the
rest.

Explain how to use the results.

- Check each detail on the live site before writing. The record shows what
  was on the site when OppAlerts collected it.
- Follow the route for the request. An article idea can need the
  submission instructions or a form. A correction can go to an editorial
  address.
- A named person's address is often better than a general address.
- A subdomain has its own record. The details of a parent company can be
  for a different part of the business.

## If a tool returns an error

- `backend_error`: the data server did not answer. Try again in a few
  minutes. If it fails again, give the user the sentence.
- `bad_param`: a field is wrong. The error names the field. Correct it
  and call again.
- The daily limit has been reached (`daily_limit`). The tool returns a message
  without an error code. Call `account_calls_left` and give the user the reset
  time from `resets_at` (UTC).
- For other errors, the response starts with a short code, a colon, and a
  message. Relay the message. To look up the code, call `docs_search` with the
  code in `query`.

## Rules

- Show only values that the tool returned. Never guess an email address
  from a name or a pattern.
- Never ask for a password or token in the chat.
- For questions about OppAlerts, including its tools, fields, limits, and
  errors, call `docs_search`, then `docs_get` with the `path` of the best
  result. Use that page to answer. These tools don't use the daily index
  search limit.
