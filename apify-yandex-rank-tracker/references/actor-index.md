# Actor index: Yandex rank tracker

The primary Actor for this skill, plus the Actors worth chaining for adjacent SERP and rank intents. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Yandex | Check or track keyword positions by region, billed per result | `johnvc/yandex-scrape-yandex-search-results-at-scale---per-result` | community | Pay per dataset item. Inputs: `text` (required), `yandex_domain`, `lang`, `lr` region string, `max_pages`. Items tagged `item_type`, ranked rows nested in `organic_results`. |

## Chain with adjacent Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Read a full Yandex SERP once, billed per event | `johnvc/Scrape-Yandex` | Same data, per-run start fee plus per-page billing. Better for one-off deep reads. |
| Bulk Yandex SERP collection with a predictable per-item bill | `johnvc/yandex-scrape-yandex-search-results-at-scale---per-result` | Same Actor, different workflow. See the companion bulk Yandex scraper skill. |
| Find where an image appears on the Russian web | `johnvc/yandex-reverse-image-search` | Reverse image lookups. |
| Track positions in the Chinese market | `johnvc/Baidu-Search-Scraper` | Baidu equivalent. |
| Track positions in the Korean market | `johnvc/naver-search-api` | Web, news, image, video, shopping verticals. |

## How to extend

1. Search candidates: `apify actors search "yandex rank" --json --limit 20 --user-agent apify-awesome-skills/apify-yandex-rank-tracker 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/yandex-scrape-yandex-search-results-at-scale---per-result" --input --json --user-agent apify-awesome-skills/apify-yandex-rank-tracker 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
