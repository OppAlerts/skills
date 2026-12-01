---
name: semantic-content-analyzer
description: Compare an article, page, or draft with target taxonomy categories. Use when the user asks how well their writing fits a topic or market category, or which words and phrases could make it more relevant.
---

# Semantic Content Analyzer

## Goal

Show how closely the writing matches the target categories and which phrases
could make it more relevant.

## What to ask for

- The writing: the full text of the article, the page, or the draft. At
  most 8,192 bytes. A letter with an accent or a symbol counts as 2 or
  more bytes.
- The target categories: 1 to 3, at most one from each taxonomy.

## Find the target categories

1. If the user names a campaign, call `campaigns_list` to get its id,
   then `campaigns_settings` with that id. Its
   `campaign.taxonomy_presets` holds up to 3 categories, each with
   `taxonomy`, `category_id`, and `category_label`. Name them to the
   person and ask if you can use them.
2. Otherwise, call `taxonomy_taxonomies`. It lists each taxonomy and its
   category count. Choose the taxonomies that fit the topic, or ask the user
   to choose.
3. Call `taxonomy_categories` with `taxonomy`, `results_limit` (for example
   50), and `query`: one or two words of the topic, for example `hotel`. A
   category matches only if its name contains every term. If there are no
   matches, try fewer terms or different words.
4. Show the user the `category_label` of the categories that fit, and
   let the user pick. Keep the `category_id` of each pick.

Do not ask for a whole taxonomy unless the user asks for it. The
largest taxonomy has 5,595 categories.

## Steps

1. Call `taxonomy_semantic_content_analyzer` with `text` (the writing)
   and `target_category_ids` (1 to 3 ids from the step above).
2. If the tool refuses the writing because it is longer than 8,192
   bytes, tell the user the limit. Ask which part to analyze. Do not
   cut the writing yourself.
3. If the tool refuses 2 ids of one taxonomy, ask the user which one
   to keep.
4. Give the user the answer in the order of the next section.

## What to include in the results

For each entry of `taxonomies`, one for each target, in the order sent:

- The target: `target.category_label`, its `similarity_score` (0 to
  100), and its rank, `rank` of `rank_of` categories in that taxonomy.
- The `nearest` 10 categories of that taxonomy, each with its
  `similarity_score`. These show which categories the current text matches
  most closely.

Then, for all targets together:

- `phrases_to_add`: phrases absent from the text, in the order the tool
  returns them. It uses `relevance_weight` to put the most relevant phrases
  first. Use the weight only for ordering.
- `phrases_in_text`: the phrases that the writing uses already.

Tell the user to use the phrases that belong in the writing, and not
to try to use all of them.

## If a tool returns an error

- `bad_param`: the tool refused a value. The sentence names the field:
  a text longer than 8,192 bytes, two ids of one taxonomy, or an id
  that is not a category. Do what the steps above say for each.
- `backend_error`: a server behind the tool did not answer. Try once
  more. If it fails again, give the user the sentence.
- The daily limit has been reached (`daily_limit`). The tool returns a message
  without an error code. Call `account_calls_left` and give the user the reset
  time from `resets_at` (UTC).
- For other errors, the response starts with a short code, a colon, and a
  message. Relay the message. To look up the code, call `docs_search` with the
  code in `query`.

## Rules

- Use the scores and phrases returned by the tool. Do not estimate scores.
- Do not rewrite the writing unless the user asks for it.
- Two target categories from the same taxonomy are refused. Ask the
  person to pick one.
- These tools are not index searches. Each one has its own daily count.
- For questions about OppAlerts, including its tools, fields, limits, and
  errors, call `docs_search`, then `docs_get` with the `path` of the best
  result. Use that page to answer.
