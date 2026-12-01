---
name: opportunity-types
description: Find pages for a specific opportunity type in the user's market across the News Index and Prospect Index. Each type describes an action. Examples include writing a guest post, appearing on a podcast, entering an award, sponsoring an event, speaking at a conference, getting listed in a directory, or pitching a journalist. OppAlerts has 79 opportunity types in 15 groups covering advertising, audio and video, awards, commerce, community, content, directories, events, experts, links, media, organizations, partnerships, philanthropy, and sponsorship. Use for link building, digital PR, or marketing requests for a specific opportunity type.
---

# Opportunity Types

## Goal

Find opportunities of the requested type that fit the user's market. Explain
what to check before acting on them.

## Steps

1. Match the request to a type in the list below. If two or three types fit,
   show the options and ask which one to use. If none fits, call
   `types_opportunity_types` for the full list.
2. Read the reference for that type. It explains what the search finds and
   what to include in the results.
3. Follow "Before the search" and "The search" using the type value in the
   reference.

## Before the search

1. Call `campaigns_list`. If the account has several campaigns and the user
   hasn't specified one, ask which campaign to use.
2. The search uses the campaign's market description to find relevant pages.

## The search

Run the searches in order. Each uses one search from the account's daily
limit. The fields below follow the documented request body for a type search.

1. Start with the Prospect Index. It covers the wider web and has the most
   pages of each type. Call `prospects_search` with:
   - `campaign`: the campaign id
   - `similarity_target`: `campaign`
   - `type_scores`: `[{"opportunity_type": "<the type value>", "type_score_min": 50}]`
   - `sort`: `type_score`
   - `results_limit`: 25
2. Search the News Index for recent coverage. Call `news_search` with the same
   fields. For many types, expect a short list.

Choose the date range based on how broad the search is.

- Start without a date field to search the last 7 days. The Prospect Index
  uses the date OppAlerts indexed the page. The News Index uses the
  publication date.
- Wider date ranges take longer and can miss results. A query stops after more
  than 10 seconds (`search_stopped`). When more than 5,000 pages match, the
  response covers only some of them (`partial` is true).
- Keep the query as narrow as the request allows so the results stay relevant.
- To cover more than 7 days, search one date window at a time. Each window
  uses one search from the daily limit.
  - Narrow requirements, for example a high `type_score_min` or a high
    `pr_domain_min`: the last 30 days in one search can work.
  - Wide requirements: one week at a time.
  - If one week still stops or answers `partial` true: one day at a
    time.
- To set a window, send `indexed_from` and `indexed_to` on the Prospect
  Index, or `published_from` and `published_to` on the News Index, as
  YYYY-MM-DD. For all dates, start at `2000-01-01`. Use that only with
  narrow requirements.
- Many pages of the Prospect Index have no published date. On that
  index, use `indexed_from` and `indexed_to`.
- If the search returns few pages, say so and offer to search the next window.

On request:

- Only one index: run only that one.
- Stronger matches: raise `type_score_min` to 60 or 70. More pages:
  lower it to 40, the start value of the web app.
- Larger sites: add `pr_domain_min`, for example 20.
- The pages nearest to the market first: send `sort`: `similarity`.

If `partial` is true, explain that more than 5,000 pages matched and the
response covers only some of them. Offer to raise `type_score_min` or
`pr_domain_min`, or use a shorter date range.

## If a tool returns an error

- `one_at_a_time`. The account has a search running. Wait a few seconds, then
  retry.
- `search_stopped`. The search timed out after more than 10 seconds and counts
  as 1 search. Before retrying, narrow the query with a higher `pr_domain_min`
  or a shorter date range, for example.
- The daily limit has been reached (`daily_limit`). The tool returns a message
  without an error code. Call `account_calls_left` and give the user the reset
  time from `resets_at` (UTC). Wait until that time to search again.
- For other errors, the response starts with a short code, a colon, and a
  message. Relay the message. To look up the code, call `docs_search` with the
  code in `query`.

## Rules

- Run one index search at a time.
- Every tool starting with `news_` or `prospects_` counts as an index search.
  The agent, the OppAlerts website, and the API share the account's daily
  search limit.
- Show only pages returned by the tools.
- Never ask for a password or token in the chat.
- For questions about OppAlerts, including its tools, fields, limits, and
  errors, call `docs_search`, then `docs_get` with the `path` of the best
  result. Use that page to answer. These tools don't use the daily index
  search limit.

## The 79 opportunity types

### Advertising

- Advertising Media Kits: `advertising/advertise-with-us`, [advertise-with-us.md](references/advertise-with-us.md)
- Display Ads: `advertising/banner-ads`, [banner-ads.md](references/banner-ads.md)
- Native, In-Content Ads: `advertising/native-and-in-content`, [native-and-in-content.md](references/native-and-in-content.md)
- Newsletter Ads: `advertising/newsletter-ads`, [newsletter-ads.md](references/newsletter-ads.md)
- Podcast Advertising: `advertising/podcast-ads`, [podcast-ads.md](references/podcast-ads.md)
- Sponsored Content: `advertising/sponsored-content`, [sponsored-content.md](references/sponsored-content.md)
- Video Sponsorships: `advertising/video-ads`, [video-ads.md](references/video-ads.md)

### Audio and Video

- Livestreams & Web Shows: `audio-video/web-shows`, [web-shows.md](references/web-shows.md)
- Podcast Guests: `audio-video/podcast-guesting`, [podcast-guesting.md](references/podcast-guesting.md)
- Podcasts: `audio-video/podcasts`, [podcasts.md](references/podcasts.md)
- Radio Shows: `audio-video/radio-shows`, [radio-shows.md](references/radio-shows.md)
- Television Programs: `audio-video/television-programs`, [television-programs.md](references/television-programs.md)
- Video Collaborations: `audio-video/video-collaborations`, [video-collaborations.md](references/video-collaborations.md)
- Webinars: `audio-video/webinar-series`, [webinar-series.md](references/webinar-series.md)
- YouTube Channels: `audio-video/youtube-channels`, [youtube-channels.md](references/youtube-channels.md)

### Awards

- Award Submissions: `awards/submissions`, [submissions.md](references/submissions.md)
- Awards Lists: `awards/awards-lists`, [awards-lists.md](references/awards-lists.md)

### Commerce

- Buyer Guides: `commerce/buyer-guides`, [buyer-guides.md](references/buyer-guides.md)
- Comparison Pages: `commerce/comparisons-and-alternatives`, [comparisons-and-alternatives.md](references/comparisons-and-alternatives.md)
- Product Reviews: `commerce/product-review-pitch`, [product-review-pitch.md](references/product-review-pitch.md)

### Community

- AMAs, Q&A: `community/ama-and-q-and-a`, [ama-and-q-and-a.md](references/ama-and-q-and-a.md)
- Blog Commenting: `community/blog-commenting`, [blog-commenting.md](references/blog-commenting.md)
- Community Submissions: `community/community-submissions`, [community-submissions.md](references/community-submissions.md)
- Forums, Message Boards: `community/forums`, [forums.md](references/forums.md)

### Content

- Best-Of Lists, Listicles: `content/listicle-inclusion`, [listicle-inclusion.md](references/listicle-inclusion.md)
- Collaboration: `content/collaboration`, [collaboration.md](references/collaboration.md)
- Guest Posts: `content/guest-posts`, [guest-posts.md](references/guest-posts.md)
- Infographics: `content/infographics`, [infographics.md](references/infographics.md)
- Quizzes: `content/quizzes`, [quizzes.md](references/quizzes.md)
- Slide Decks: `content/slide-decks`, [slide-decks.md](references/slide-decks.md)
- Testimonials: `content/testimonials`, [testimonials.md](references/testimonials.md)
- User-Generated Content: `content/user-generated-content`, [user-generated-content.md](references/user-generated-content.md)

### Directories

- Association Directories: `directories/association-member-listings`, [association-member-listings.md](references/association-member-listings.md)
- Business Directories: `directories/business-directories`, [business-directories.md](references/business-directories.md)
- Link Directories: `directories/link-directories`, [link-directories.md](references/link-directories.md)
- Software Directories: `directories/software-and-tool-directories`, [software-and-tool-directories.md](references/software-and-tool-directories.md)
- Vendor Directories: `directories/vendor-and-supplier-directories`, [vendor-and-supplier-directories.md](references/vendor-and-supplier-directories.md)

### Events

- Award Ceremonies: `events/award-ceremonies`, [award-ceremonies.md](references/award-ceremonies.md)
- Calls for Papers: `events/calls-for-papers`, [calls-for-papers.md](references/calls-for-papers.md)
- Conferences & Shows: `events/conferences-and-trade-shows`, [conferences-and-trade-shows.md](references/conferences-and-trade-shows.md)
- Event Calendars: `events/event-calendars`, [event-calendars.md](references/event-calendars.md)
- Event Sponsorships: `events/event-sponsorships`, [event-sponsorships.md](references/event-sponsorships.md)
- Expos, Vendor Booths: `events/expos-and-booths`, [expos-and-booths.md](references/expos-and-booths.md)
- Meetups, User Groups: `events/meetups`, [meetups.md](references/meetups.md)
- Roundtables: `events/roundtables`, [roundtables.md](references/roundtables.md)
- Speaker Proposals: `events/speaker-proposals`, [speaker-proposals.md](references/speaker-proposals.md)

### Experts

- Expert Directories: `experts/expert-directories`, [expert-directories.md](references/expert-directories.md)
- Expert Roundups: `experts/roundups-and-panels`, [roundups-and-panels.md](references/roundups-and-panels.md)
- Interview Opportunities: `experts/interviews`, [interviews.md](references/interviews.md)

### Links

- Blogrolls: `links/blogrolls`, [blogrolls.md](references/blogrolls.md)
- Link Exchanges: `links/link-exchange`, [link-exchange.md](references/link-exchange.md)
- Link Roundups: `links/link-roundups`, [link-roundups.md](references/link-roundups.md)
- Resource Pages: `links/resource-pages`, [resource-pages.md](references/resource-pages.md)
- Wiki Contributions: `links/wiki-contributions`, [wiki-contributions.md](references/wiki-contributions.md)

### Media

- Blogs: `media/blogs`, [blogs.md](references/blogs.md)
- News Sites: `media/publishers-and-news-sites`, [publishers-and-news-sites.md](references/publishers-and-news-sites.md)
- Newsletters: `media/newsletters`, [newsletters.md](references/newsletters.md)
- Newspapers, Press: `media/newspapers-and-business-press`, [newspapers-and-business-press.md](references/newspapers-and-business-press.md)
- Newsrooms: `media/newsrooms-and-press-centers`, [newsrooms-and-press-centers.md](references/newsrooms-and-press-centers.md)
- Op-Eds: `media/op-eds`, [op-eds.md](references/op-eds.md)
- Press Releases: `media/press-release-distribution`, [press-release-distribution.md](references/press-release-distribution.md)
- Trade Magazines: `media/magazines`, [magazines.md](references/magazines.md)

### Organizations

- Advocacy Groups: `orgs/advocacy-groups`, [advocacy-groups.md](references/advocacy-groups.md)
- Chambers, Local Chapters: `orgs/local-chapters`, [local-chapters.md](references/local-chapters.md)
- Nonprofits: `orgs/nonprofits`, [nonprofits.md](references/nonprofits.md)
- Trade Associations: `orgs/trade-associations`, [trade-associations.md](references/trade-associations.md)

### Partnerships

- Affiliate, Referral Partners: `partnerships/affiliate-and-referral`, [affiliate-and-referral.md](references/affiliate-and-referral.md)
- Ambassadors, Influencers: `partnerships/ambassadors-and-influencers`, [ambassadors-and-influencers.md](references/ambassadors-and-influencers.md)
- Co-Marketing Partners: `partnerships/strategic-partnerships`, [strategic-partnerships.md](references/strategic-partnerships.md)
- Media Partnerships: `partnerships/media-partnerships`, [media-partnerships.md](references/media-partnerships.md)
- Product Collaborations: `partnerships/merchandise-collabs`, [merchandise-collabs.md](references/merchandise-collabs.md)
- Research Partnerships: `partnerships/research-partnerships`, [research-partnerships.md](references/research-partnerships.md)

### Philanthropy

- Corporate Giving: `philanthropy/corporate-giving`, [corporate-giving.md](references/corporate-giving.md)
- Donations: `philanthropy/donations`, [donations.md](references/donations.md)
- Fundraisers & Events: `philanthropy/fundraisers`, [fundraisers.md](references/fundraisers.md)
- Grants and Foundations: `philanthropy/grants`, [grants.md](references/grants.md)

### Sponsorship

- Contests, Giveaways: `sponsorship/contests-and-giveaways`, [contests-and-giveaways.md](references/contests-and-giveaways.md)
- Local Sponsorships: `sponsorship/community-sponsorships`, [community-sponsorships.md](references/community-sponsorships.md)
- Sponsorship Packages: `sponsorship/sponsors`, [sponsors.md](references/sponsors.md)
