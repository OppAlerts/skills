# Testimonials

## Goal

Find pages in the user's market where a customer can give a testimonial or be
featured. For each result, show the company, its testimonial page or form, and
how to participate.

## What this type finds

- Testimonial request pages: a form that asks a customer for a
  testimonial or for feedback, and release forms that give permission to
  publish a quote.
- Testimonial pages that show customer, client, member, or partner
  quotes, and lists of featured customers.
- Success story and case study pages, and pages that invite a customer
  to share its own story.
- Customer and member spotlight pages, and pages that explain how to
  become the next one.
- Review request pages that ask a customer to leave a review or to
  describe an experience.

The same search returns all of these page types. Open each result to see what
the company is asking for.

## The search

The type value is `content/testimonials`. Follow "The search" in SKILL.md and
use `opportunity_type`: `content/testimonials` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each page, explain what to check before giving a testimonial.

- Give a testimonial only for a product that they use and can praise
  with facts.
- Open the page. Check that it still exists and that the company still
  shows testimonials with a name and a company.
- Look for a release form, an approval step, or a rule on how the
  company may edit their words.
- Check if past testimonials link to the customer site, and if the link is
  followed. See `page.sections` for outbound links and their `rel` values.
  `page.link_counts` counts the follow, nofollow, sponsored, and ugc links.
- A page that their buyers read is worth more than a page with a high
  PageRank that they never see.
- A testimonial takes time and puts the user's name on the quote. Verify any
  promise the company makes in return.
