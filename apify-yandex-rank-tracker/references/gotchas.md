# Gotchas: Yandex rank tracker (johnvc/yandex-scrape-yandex-search-results-at-scale---per-result)

Cost guardrails, error recovery, and input quirks for rank tracking. The agent reads this on demand when building inputs, sizing a tracking schedule, or when a run fails.

## Cost guardrails

Pricing model: pay per result, where one result means one dataset item. At the time of writing, about $0.015 per dataset item plus a start fee of about $0.00001 per run. Volume tiers on the Store card lower the per-item price. Confirm the live price with `apify actors info "johnvc/yandex-scrape-yandex-search-results-at-scale---per-result" --json --user-agent apify-awesome-skills/apify-yandex-rank-tracker 2>/dev/null` (look at `pricingInfo`), or on the Store card.

One item is one page of one result type. For an organic-only rank check, items equal pages.

- One keyword, one page: 1 item, about $0.015.
- One keyword, three pages deep: 3 items, about $0.05.
- 20 keywords weekly at one page each: 20 items per run, about $0.30 per run and roughly $1.30 a month.
- 100 keywords daily at one page each: 100 items a day, about $1.50 a day. Confirm before scheduling.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

Cheap habits that matter here:

- Turn off every result type except organic. Ads, knowledge graph, inline images, inline videos, and the dedicated Images and Videos verticals each add billable items per page and none of them answer a rank question.
- Keep `max_pages` at 1 unless the site is genuinely missing from page one.
- Re-read an existing dataset with `apify datasets get-items` instead of re-running the Actor. Reading a dataset is free.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Target domain missing from `organic_results` | Site ranks deeper than `max_pages` | Raise `max_pages` by one and retry, then record "not found in N results" if it is still absent. |
| Results in the wrong language | `lr` set without matching `lang` and domain | Set `yandex_domain`, `lang`, and `lr` together. |
| Fewer pages than `max_pages` | Yandex ran out of results | Expected. Check `pagination_limit_reached` and `pages_processed` on the item. |
| Empty dataset | Query returns nothing on that domain and region | Broaden the keyword and check it manually on the chosen `yandex_domain`. |
| Item with an `error` flag and empty arrays | Run started with no paid dataset items available | Add funds or raise the run budget, then retry. |
| Positions differ between two same-day runs | Normal SERP movement | Compare `search_location`, `search_language`, and `search_timestamp` before calling it a ranking change. |

## Actor-specific notes

- `text` is the only required input. Organic results are on by default.
- Output shape confirmed on a live run: one dataset item per page per result type, tagged with `item_type`. The ranked rows are nested in `organic_results` on that item, so this is not a flat one-row-per-result dataset. Flatten client-side for CSV or for a rank-history table.
- Organic rows seen live carry `position`, `title`, `link`, `displayed_link`, and `snippet`.
- The unused arrays (`ads_results`, `knowledge_graph`, `inline_images`, `inline_videos`, `image_results`, `video_results`) are present but empty on an organic-only run. Do not treat their presence as data.
- `lr` is a string in the input schema, so pass `"213"` rather than `213`.
- Useful `lr` values: `213` Moscow, `2` Saint Petersburg, `65` Novosibirsk, `225` Russia, `84` USA. Any of the 123,000 plus Yandex location IDs work.
- `page_number` tells you which page an item covers. `position` continues across pages, so page 2 starts around 11.
- Leave `sort_mode` at `relevance` and `period` at `all` for rank work. Sorting by date reorders the SERP and breaks comparability with earlier runs.
- Retired Yandex portals (ya.ru search, yandex.az, yandex.com.ge, yandex.co.il, and others) are gone. Target those countries by combining a supported domain with `lang` and `lr`.
- Bulk SERP collection where the goal is the dataset rather than a position belongs to the companion bulk Yandex scraper skill. Pay-per-event billing on the same data lives on `johnvc/Scrape-Yandex`.
