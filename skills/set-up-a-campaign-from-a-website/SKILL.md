---
name: set-up-a-campaign-from-a-website
description: Set up an OppAlerts campaign from a business website. Read the site and get approval for the exact label, industry, and market description. Suggest competitors, opportunity types, and taxonomy presets. Ask for daily email details. Get a second approval before creating and finalizing the campaign. Use when the user wants a new campaign, is new to OppAlerts and has no campaign, or wants to monitor a website, a brand, its competitors, or its market.
---

# Set Up a Campaign From a Website

## Goal

Create and finalize one campaign for the user's business. Follow the order on
the New Campaign page. Start with the approved label, industry, and market
description, then add taxonomy presets, the owned brand, competitors,
opportunity types, and the daily opportunities email.

## Approval before creating a campaign

Show the user the exact label, industry, and full market description. Wait for
approval before creating the campaign. OppAlerts uses those details for
research and locks the industry and description when the campaign is
finalized.

Draft as much of the setup as you can for the user to approve. Ask the user
only for details you can't work out, including the daily email settings.

## What this setup uses

- This setup calls no tool whose name starts with `news_` or
  `prospects_`. It uses none of the daily index searches.
- Each other tool has its own daily limit. Every call counts, including
  changes.
- Only one change to the account runs at a time. Call the edit tools
  one at a time.
- The account plan sets the maximum number of active campaigns and applies
  that same limit to starts in any 24-hour period.
- Each industry can appear in only one campaign per account.

## Before you start

1. Call `campaigns_list`. It lists every campaign with its label, industry,
   state, and finalization status.
2. If an unfinished campaign looks like it's for the same business, ask
   whether to continue it. If the user agrees, read the campaign with
   `campaigns_settings`, `campaigns_organizations`, and
   `campaigns_saved_opportunities`, and complete the remaining steps. In
   `campaigns_settings`, check `missing_before_finalize` for anything still
   required.
3. Ask for the website if the user hasn't supplied it.

## Step 1. Read the website

1. If you can open web pages, read the home page title, meta tags, JSON-LD,
   and main content. The home page is usually enough. Read the About page too
   if there is one.
2. Call `siteinfo_site` with `site`: the website of the user. Do not
   send `full`. Read these parts of `record`: `titles`, `metas`
   (`description` and `og:site_name`), `paths` (for example the about
   and contact pages), and `accounts`. If `found` is false, OppAlerts
   has no stored data for the site.
3. Use only facts from the website or the user to describe the business. Ask
   the user for anything the description needs that the website doesn't cover.

## Step 2. Draft the label, industry, and market description for approval

Draft all three items.

- **Label:** the name of the campaign in every menu and report, at most
  255 characters. The name of the business is a good label.
- **Industry:** the market, not the company, in 2 to 5 words. For example
  "Boutique hotels". The tool takes 2 to 10 words and at most 255
  characters.
- **Market description:** 100 to 1,000 characters about the business.
  The tool refuses a text outside 100 to 1,000 characters. Write it for
  a stranger. Put in:
  - The products or services, by name.
  - The type of customer, in plain words.
  - The price position: budget, mid, or premium.
  - The geography, if it matters.
  - The names of the competitors.
  Do not use marketing words such as "best" or "leading". They give the
  research no information. Count the characters.

Show the label, the industry, and the whole description exactly as you
will send them, each one by itself. Then say:

"Please read the label, the industry, and the description. OppAlerts
builds the research on them. After the research starts, the industry and
the description cannot be edited. Approve these exact words, or tell me
what to edit."

Wait for approval.

- If the user requests edits, make them, show the full revised text, and wait
  for approval.
- Show any change to approved wording for another review.
- Send only the exact approved wording to the tools.

## Step 3. Get approval for the rest of the setup

Prepare the first four items and ask the user for the email settings.

- **Own brand:** the websites of the business (host names), and its brand
  names. Add old domains and microsites of the brand too.
- **Competitors:** up to 5 competitors of the business. Take them from
  these sources, in this order:
  1. The competitors the user already named, in the chat or in a file
     the user gave you.
  2. If there are none: research them. Use the website, a web search if
     you can search the web, and what you know. Mark each one as a
     suggestion.
  3. If the research finds none: ask the user for their top competitors.
  For each one: its websites and its brand names. The user approves or
  edits the list. The web page takes at most 10 competitors.
- **Opportunity types:** call `types_opportunity_types` and
  `types_content_types`. Pick up to 3 types that fit the market. Show the
  label of each one.
- **Taxonomy presets:** up to 3 categories that describe the market, at
  most one from each taxonomy. The Content Optimizer opens with them.
  Call `taxonomy_taxonomies` for the taxonomy names. Pick up to 3 that
  fit the market. For each one, call `taxonomy_categories` with
  `taxonomy`, `query` (one or two words of the market, for example
  `hotel`), and `results_limit` 50. Pick the category that fits best,
  and keep its `taxonomy`, `category_id`, and `category_label`. If no
  category fits, leave that preset out.
- **Daily opportunities email:** ask the user for all four values in
  one question: the email address, the first name for the greeting, the
  send hour, and the time zone. Suggest no value and never guess one.

Check the websites: call `linkgraph_history` with `hosts`: every host of the
own brand and of the competitors (at most 100), and `sort`: `as_sent`. If
`found` is false for a host, OppAlerts has no PageRank data for it. Ask the
user to check the spelling.

Show the five parts in one message. Then say:

"When you approve this, I create the campaign, add these parts, and
finalize it. Finalizing starts the research. Approve, or tell me what to
edit."

Wait for approval. This approval is the user's yes to finalize the campaign.
If the user says to set it up but not to finalize yet, do not finalize.

## Step 4. Create the campaign

Call `campaigns_create` with:

- `label`: the approved label
- `industry`: the approved industry
- `description`: the approved description

Keep the campaign ID from the response (`campaign.id`). Send it as `campaign`
in each later call.

The new campaign has 5 saved opportunities: Brand Mentions, Brand
Unlinked Mentions, Brand Link Gap, Competitor Mentions, and Competitor
Links. The daily opportunities email is off until step 8.

## Step 5. Set the taxonomy presets

If the user approved one or more presets, call
`campaigns_set_taxonomy_presets` with:

- `campaign`: the campaign id
- `preset_1`, `preset_2`, `preset_3`: one approved category each, as
  `{"taxonomy": ..., "category_id": ..., "category_label": ...}`

Omit any position without an approved preset. This call replaces all 3
presets.

## Step 6. Add the own brand and the competitors

Call `campaigns_organization_add` once for each organization, one call at
a time. Add the own brand first, then the competitors.

- `campaign`: the campaign id
- `hosts`: the websites of the organization
- `brand_names`: the brand names, one in each item
- `relationship`: `org_owned_brand` for the own brand, `org_competitor`
  for a competitor

Do not send `color` or `color_hex`. If the answer has `notes`, give the
person each note.

The mention searches look for the brand names and the host names on the
pages. The link searches look for links to the hosts.

## Step 7. Add the opportunity types

Call `campaigns_saved_opportunity_add` once for each approved type, one
call at a time.

For an opportunity type:

- `campaign`: the campaign id
- `label`: the label of the type, from `types_opportunity_types`
- `search`: `opportunity_type`
- `opportunity_type`: the value as `<group>/<type>`, for example
  `advertising/newsletter-ads`
- `type_score_min`: 40
- `similarity_target`: `campaign`
- `similarity_score_min`: 60

For a content type, send `search`: `content_type` and `content_type`:
the value from `types_content_types`, in place of `opportunity_type`. The
other fields are the same.

Send no other field.

## Step 8. Turn on the daily opportunities email

1. Call `campaigns_set_daily_opportunities_email` with:
   - `campaign`: the campaign id
   - `email`: the address the user gave
   - `first_name`: the first name the user gave
   - `enabled`: true
   - `send_hour`: the hour the user agreed to, 0 to 23
   - `timezone`: the time zone the user gave, for example
     `America/Los_Angeles`
2. Tell the user: "I turned on the daily opportunities email for this
   campaign. It goes to <address> every day between <hour> and <hour + 1>,
   <time zone>, with the new opportunities. It starts after the campaign
   is finalized. Tell me if you want it off or edited."

## Step 9. Verify the saved campaign

1. Call `campaigns_settings`, `campaigns_organizations`, and
   `campaigns_saved_opportunities` with the campaign id.
2. Compare the responses with the approved draft. Repeat the step for any
   missing item, starting with anything listed in `missing_before_finalize`.
3. Show the user the label, the industry, and the description as they
   are stored, the taxonomy presets, the organizations, the saved
   opportunities, and the email settings.

If the user wants to edit the label, the industry, or the description now,
write the new text, show it, and get the approval again. Then call
`campaigns_update` with `campaign`, `label` (always required), and the edited
field. These edits are available only before finalization.

## Step 10. Finalize

Approval in step 3 covers finalization.

- Call `campaigns_finalize` with the campaign id. It needs a
  description of 100 to 1,000 characters and one own brand with a host.
  Tell the user that the research takes a few hours, and that the
  Dashboard fills in as it runs.
- If the user said not to finalize yet, do not call it. Tell the
  person: "The campaign has not started. There is no research, no daily
  count, and no daily opportunities email until it is finalized."

After the research, tell the user to open Keyword Research and read
the top 20 search keywords. If they are not the market of the user,
the industry or the description is wrong.

## If a tool returns an error

- `one_at_a_time`: another change of this account is running. Wait a
  few seconds, then call the tool again.
- The daily limit has been reached (`daily_limit`). The tool returns a message
  without an error code. Call `account_calls_left` and give the user the reset
  time from `resets_at` (UTC). Stop the setup.
- `forbidden`, or HTTP 403 with `insufficient_scope`: the connection has
  no edit permissions. Ask the user to connect OppAlerts again and
  allow the edit permissions. Stop the setup.
- `no_access`: the user has no edit permissions for this campaign, or no
  permissions to create a campaign. Relay the error message. Stop the setup.
- `bad_param` or `missing_field`: the sentence names the field. Correct
  that value. If the value came from the user, ask the user.
- `db_error`: nothing was saved. Call the tool one more time. If it
  fails again, give the user the sentence.
- `backend_error`: a server behind the tool did not answer. Try again in
  a few minutes.
- `campaign_limit`: the account has the most active campaigns its plan allows.
  Relay the error message. Do not archive a campaign unless the user asks.
- `activation_limit`: the plan limit of campaigns started in the last 24
  hours is reached. Tell the user to try again in 24 hours.
- `industry_words`: the industry has fewer than 2 or more than 10 words.
  Write a new industry, show it, and get the approval again.
- `industry_taken`: another campaign of the account uses this industry.
  Write a new industry, show it, and get the approval again.
- `description_length`: the description is not 100 to 1,000 characters.
  Write a new description, show it, and get the approval again.
- `description_empty`: send the approved description.
- `campaign_finalized`: the industry and the description cannot be edited
  now. Tell the user.
- `taxonomy_twice`: two presets name the same taxonomy. Keep one
  category for each taxonomy.
- `no_hosts` or `bad_host`: a website is not valid. Ask the user for
  the correct website.
- `host_taken`: the host already belongs to another organization of this
  campaign. Call `campaigns_organizations` and tell the user which one.
- `organization_row_limit` or `organization_limit`: no more organizations fit.
  Relay the error message. Add no more.
- `bad_search`: the type value is wrong. Call `types_opportunity_types`
  or `types_content_types` again and send the exact value.
- `label_taken`: the campaign has a saved opportunity with that label.
  Send the label of the type with its value after it, in brackets.
- `type_limit`, `active_opportunity_limit`, or `opportunity_limit`: no more
  opportunity types fit. Relay the error message. Add no more.
- `bad_email` or `first_name_empty`: ask the user for the correct
  value.
- `not_ready`: the sentence lists what is missing. Do the step for each
  missing part, then call `campaigns_finalize` again.
- `already_finalized`: the campaign is already finalized. Tell the
  person.
- `campaign_archived`: the campaign is archived. Ask the user to activate it
  before finalizing.
- For other errors, the response starts with a short code, a colon, and a
  message. Relay the message. To look up the code, call `docs_search` with the
  code in `query`.

## Rules

- This setup runs no index search.
- Never ask for a password or token in the chat.
- Make no campaign before the user approves the exact label, industry,
  and description.
- Send each approved text exactly as approved.
- Call `campaigns_finalize` only after the approval of step 3, and never
  when the user said to wait.
- Never guess a value of the daily opportunities email. Ask the user.
- Do not add facts about the business from memory. Competitors from
  what you know are suggestions, and the user approves them.
- Call the edit tools one at a time, in the order of this skill.
- Never archive or delete anything unless the user asks.
- For questions about OppAlerts, including its tools, fields, limits, and
  errors, call `docs_search`, then `docs_get` with the `path` of the best
  result. Use that page to answer.
