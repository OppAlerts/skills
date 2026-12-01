# Vendor Directories

## Goal

Find vendor and supplier directories in the user's market. For each result,
show the directory or buyer, its listing or registration page, and how to
apply.

## What this type finds

- Supplier and vendor directories: searchable lists of suppliers and
  vendors, sorted by product or service.
- Lists of manufacturers, contractors, and service providers.
- B2B marketplaces where a buyer compares sellers and asks for a quote.
- Pages with a form to become a vendor, a supplier, or a seller, and
  supplier registration forms.
- Lists of preferred, approved, or authorized vendors and distributors.
- Pages that let a buyer compare providers and make a shortlist.

Some of these pages belong to a buyer, for example a company or an
agency that wants new suppliers. Others belong to a marketplace or an
industry body.

## The search

The type value is `directories/vendor-and-supplier-directories`. Follow "The
search" in SKILL.md and use
`opportunity_type`: `directories/vendor-and-supplier-directories` in `type_scores`.

## What to include in the results

List results by index. For each page, include the following.

- The page title and URL.
- The site and its domain PageRank (`pr_domain`).
- The score for this type from `type_scores`.
- Any email addresses, phone numbers, and social accounts returned in
  `page.sections`.
- The publication date, when available.

For each directory, explain what to check before registering.

- Find out who uses the directory. A directory for consumers does not
  help a business that sells to companies.
- Check for registration fees, certification, minimum order sizes, insurance
  requirements, and geographic limits.
- Find out if the site charges a listing fee, a fee for each lead, or a
  commission on each sale.
- Open the page. Check that the directory has recent listings and that
  the form works.
- See if suppliers like them are listed. In `page.sections`, a link with
  an `org` key points to an organization of the campaign, such as a
  competitor.
- Check whether the buyer still accepts registrations. Look for a deadline or
  someone to contact.
