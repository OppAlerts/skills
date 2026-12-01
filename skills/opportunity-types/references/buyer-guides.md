# Buyer Guides

## Goal

Find buyer guides in the user's market. For each result, show the site, the
guide, and how to reach its author or publisher.

## What this type finds

- Buyer guides, buying guides, purchasing guides, and procurement
  guides.
- Selection guides and evaluation guides, with the criteria to use.
- How-to-choose pages, and pages about what to look for before a
  purchase.
- Vendor selection pages with checklists and questions to ask vendors.
- Comparison guides that put several products or vendors side by side.
- Guides that a vendor makes, often as a download.
- Consumer guides, such as a guide to buy a car or a home.
- Pages that invite a vendor to submit a listing.

The type matches the page format. The campaign puts guides relevant to its
market first.

## The search

The type value is `commerce/buyer-guides`. Follow "The search" in SKILL.md and
use `opportunity_type`: `commerce/buyer-guides` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

A high type score shows how closely a page fits the buyer guide format. Use
these checks to decide whether the guide is worth pursuing.

- Read the guide's criteria and see which vendors it lists, including whether
  it names the user's business.
- Check the author. An editor, a vendor, and a seller of leads write
  guides for different reasons.
- Check the date. A guide with old prices and old products can hurt the
  business if it names it wrongly.
- If the product meets the criteria, look for the way to ask for a
  listing or a correction. If it does not, learn why.
- Some guides charge a vendor for a place. Look for a note about paid
  listings.
- Use `pr_domain` and the page itself to see if real buyers read the
  guide.
