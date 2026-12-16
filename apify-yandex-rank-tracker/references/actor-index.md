# Actor index: Yandex rank tracker

The primary Actor for this skill, plus the Actors worth chaining for adjacent SERP and rank intents. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Yandex | Check or track keyword positions by region | `johnvc/Scrape-Yandex` | community | Pay per event: setup fee per run plus a fee per page. Inputs: `text` (required), `yandex_domain`, `lang`, `lr` region string, `max_pages`. Items tagged `item_type`, ranked rows nested in `organic_results`. |

## Chain with adjacent Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Bulk Yandex SERP collection across a keyword list | `johnvc/Scrape-Yandex` | Same Actor, different workflow. See the companion bulk Yandex scraper skill. |
| Find where an image appears on the Russian web | `johnvc/yandex-reverse-image-search` | Reverse image lookups. |
| Track positions in the Chinese market | `johnvc/Baidu-Search-Scraper` | Baidu equivalent. |
| Track positions in the Korean market | `johnvc/naver-search-api` | Web, news, image, video, shopping verticals. |

## How to extend

1. Search candidates: `apify actors search "yandex rank" --json --limit 20 --user-agent apify-awesome-skills/apify-yandex-rank-tracker 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/Scrape-Yandex" --input --json --user-agent apify-awesome-skills/apify-yandex-rank-tracker 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
