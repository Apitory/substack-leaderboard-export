# Substack Leaderboard Export — Top Publications by Category

The **top publications on Substack, ranked by category**, exported **live, at run time**, straight from Substack's own public category API:

- **No login, no credentials, no scraping.** The endpoint is the same JSON the leaderboard page itself fetches. You never hand over an account, and there is nothing to get banned for using.
- **Paste the category slugs you already know.** `technology`, `finance`, `culture` — the Actor resolves each slug to its category id at run time, then walks the leaderboard pages while Substack says there are more.
- **Two rankings per category.** `paid` = Top Bestsellers, `trending` = Rising — the same two tabs the leaderboard page shows.
- **Live at runtime.** Every record is fetched seconds before it lands in your dataset. No pre-built index, no stale snapshot.
- **Honest empty results.** An unknown category slug returns a named `category_not_found` status item; a leaderboard with no publications returns `no_results`; rate limiting stops the run openly with `rate_limited`. Status items are always free — you pay only for records actually delivered.

Built for newsletter operators, sponsors and researchers who need to know who leads a Substack category — what the top publications are, how big their audiences are, and where to look first — without running their own infrastructure.

**Run it on Apify:** https://apify.com/apitory/substack-leaderboard-export

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Record Delivered** | **$0.001 / record** | For every ranked publication record in the dataset |

No subscriptions, no monthly minimums. **$1.00 per 1,000 records.** The run summary is stored in the key-value store, never in the dataset — you are never charged for a status item or a non-record.

## Quickstart

Run it with the default input and you get the 25 bestselling publications in Technology. To export another category, paste its slug — `finance`, `culture`, `politics` — and pick `trending` for the Rising list:

```json
{
  "categories": ["technology"],
  "ranking": "paid",
  "maxPages": 1
}
```

Want the full leaderboard, not just page one? Set `"maxPages": 4` and the Actor walks pages while Substack reports more results (25 publications per page). Want several categories at once? List them — one run exports each category in turn.

**Run it on a schedule:** schedule a weekly run over the categories you track and diff each week's dataset against last week's to surface climbers and new entries — that diff is the product for a newsletter-trend report or a sponsor-scouting feed.

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `categories` | array of strings | `["technology"]` | Category slugs (e.g. `technology`, `finance`, `culture`). Resolved to ids via Substack's category list at run time. |
| `ranking` | string | `paid` | `paid` = Top Bestsellers, `trending` = Rising. |
| `maxPages` | integer | 1 | Pages of the leaderboard to walk per category (max 10; 25 publications per page). |

## Output — one record per ranked publication

| Field | Description |
|---|---|
| `categoryName` / `categorySlug` / `categoryId` | The category (name, slug, and Substack's numeric id). |
| `ranking` | Which leaderboard: `paid` (Top Bestsellers) or `trending` (Rising). |
| `rank` | Rank in the leaderboard (page order: 1–25 on page 1, 26–50 on page 2 — the API carries no explicit rank field). |
| `publicationName` / `publicationSubdomain` / `publicationUrl` | The publication (name, subdomain, and URL — custom domain where it has one). |
| `publicationDescription` | The publication's hero_text (`null` when Substack carries none — never generated). |
| `publicationLogoUrl` | Logo URL where Substack carries one. |
| `paidSubscribers` | Paid-subscriber band as Substack publishes it (order-of-magnitude string, e.g. "Tens of thousands of paid subscribers"). |
| `freeSubscribers` | Free-subscriber band as Substack publishes it (order-of-magnitude string, e.g. "Over 340,000 subscribers"). |
| `fetchedAt` | When this record was pulled live from the leaderboard API. |

A per-category run summary (outcomes, request and retry counts) is saved to the key-value store under `OUTPUT`.

### Sample record (real output)

Rank #1 in Technology (paid) — SemiAnalysis, from a live run of this Actor (2026-12-05; full record in `sample-output.json`):

```json
{
  "categoryName": "Technology",
  "categorySlug": "technology",
  "categoryId": 4,
  "ranking": "paid",
  "rank": 1,
  "publicationName": "SemiAnalysis",
  "publicationSubdomain": "semianalysis",
  "publicationUrl": "https://newsletter.semianalysis.com",
  "publicationDescription": "Bridging the gap between the world's most important industry, semiconductors, and business.",
  "paidSubscribers": "Tens of thousands of paid subscribers",
  "freeSubscribers": "Over 340,000 subscribers",
  "fetchedAt": "2026-12-05T05:26:36.312Z"
}
```

## Use cases

- **Sponsor scouting** — export a category's leaderboard to judge which publications lead it, how big their audiences are, and who to reach out to first — the record carries everything needed to qualify a sponsor target.
- **Competitive tracking** — schedule weekly runs over the categories you follow and diff for climbers and new entries; a publication entering the top 25 is a signal about what is gaining traction.
- **Newsletter research** — a category's ranked list, with descriptions and audience bands, in one structured dataset: the starting point for mapping any Substack niche.
- **Trend spotting** — compare the `paid` (Bestsellers) and `trending` (Rising) lists in the same category; the gap between them is where the next bestsellers come from.

## Limitations (stated plainly)

- **Subscriber counts are order-of-magnitude strings, not exact numbers.** Substack publishes "Tens of thousands of paid subscribers" and "Over 340,000 subscribers" — this Actor passes those strings through verbatim and never invents a precise count. If you need exact subscriber numbers, they are not available from this endpoint.
- **Rank is page order.** The API carries no explicit rank field, so rank 1–25 is page 1 in order, 26–50 is page 2, and so on.
- **Descriptions are often missing.** The description is the publication's hero_text, which Substack leaves empty for many publications — those records carry `null` rather than a generated summary.
- **Only leaderboard-enabled categories return a list.** 34 of Substack's 35 categories publish a leaderboard; a category without one returns an empty list, reported as `no_results`.
- **The endpoint is Substack's own, and it can change.** This Actor reads the per-category API the leaderboard page's own JavaScript calls (the bare `/leaderboard` route is dead — it 404s). If Substack changes that endpoint, runs fail openly with `search_failed` instead of returning a silent empty dataset.

Questions, a mode you want added, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If this Actor helped you find the top Substack publications in a category, please leave a short review — it helps other newsletter researchers discover it.*

## Related Actors

- **Substack Posts Scraper — Export Any Publication's Posts** — export every post from any Substack publication, live from its public RSS feed. Pairs with this Actor when you find a publication on a leaderboard and then want its archive.
- **Bluesky Scraper — Profiles, Posts, Followers & Search** — profiles, author posts, followers, following and actor search from Bluesky's official public API. Pairs with this Actor when you track a community across Bluesky and Substack.
- **Bluesky Lists Export — Members & Starter Packs** — export the members of any list or starter pack from Bluesky's official public API.
- **Bluesky Engagement Export — Likes & Reposts** — export who liked and reposted any Bluesky post from the official public API.
- **Telegram Channel Scraper** — scrape any public Telegram channel's posts, live. Pairs with this Actor when you track a community across Telegram and Substack.
- **Telegram News Monitor** — monitor up to 10 Telegram news channels for new posts on a schedule. Same monitoring shape as this Actor's scheduled mode, for Telegram.
- **LinkedIn Jobs — Live API** — live job postings from LinkedIn's public guest route, with the same honest status items (no silent empty results).

---

## More from Apitory

Same family, different cut:

- [Substack Posts Scraper — Export Any Publication's Posts](https://github.com/Apitory/substack-posts-scraper) — run it on Apify: https://apify.com/apitory/substack-posts-scraper
- [Bluesky Scraper — Profiles, Posts, Followers & Search](https://github.com/Apitory/bluesky-data-api) — run it on Apify: https://apify.com/apitory/bluesky-data-api
- [Bluesky Lists Export — Members & Starter Packs](https://github.com/Apitory/bluesky-lists-export) — run it on Apify: https://apify.com/apitory/bluesky-lists-export
- [Bluesky Engagement Export — Likes & Reposts](https://github.com/Apitory/bluesky-engagement-export) — run it on Apify: https://apify.com/apitory/bluesky-engagement-export
- [Telegram Channel Scraper](https://github.com/Apitory/telegram-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-channel-scraper
- [Telegram News Monitor](https://github.com/Apitory/telegram-news-monitor) — run it on Apify: https://apify.com/apitory/telegram-news-monitor
- [Telegram Crypto Channel Scraper](https://github.com/Apitory/telegram-crypto-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-crypto-channel-scraper

- [Telegram Tech Channel Scraper — Tech & AI News](https://github.com/Apitory/telegram-tech-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-tech-channel-scraper

- [Telegram Finance Channel Scraper — Markets & Investing News](https://github.com/Apitory/telegram-finance-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-finance-channel-scraper

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
