# Gotchas: Yandex rank tracker (johnvc/Scrape-Yandex)

Cost guardrails, error recovery, and input quirks for rank tracking. The agent reads this on demand when building inputs, sizing a tracking schedule, or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing, on the free plan: a setup fee of about $0.08 per run, charged only once the first page is delivered, plus about $0.05 per page of results. One page fee covers every result type you turned on for that page, so ads or a knowledge graph do not add to the bill. Paid plans pay less (Bronze about $0.07 setup and $0.035 per page). A run that returns nothing is not charged. Confirm the live price with `apify actors info "johnvc/Scrape-Yandex" --json --user-agent apify-awesome-skills/apify-yandex-rank-tracker 2>/dev/null` (look at `pricingInfo`), or on the Store card.

One keyword is one run, so each tracked keyword pays one setup fee plus one fee per page. Free-plan figures:

- One keyword, one page: about $0.13.
- One keyword, three pages deep: about $0.23.
- 20 keywords weekly at one page each: about $2.60 a week, roughly $11 a month.
- 100 keywords daily at one page each: about $13 a day. Confirm before scheduling.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

Cheap habits that matter here:

- Turn off every result type except organic. Ads, knowledge graph, inline images, inline videos, and the dedicated Images and Videos verticals do not answer a rank question, and the Images and Videos verticals run extra searches.
- Keep `max_pages` at 1 unless the site is genuinely missing from page one.
- Re-read an existing dataset with `apify datasets get-items` instead of re-running the Actor. Reading a dataset is free.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Target domain missing from `organic_results` | Site ranks deeper than `max_pages` | Raise `max_pages` by one and retry, then record "not found in N results" if it is still absent. |
| Results in the wrong language | `lr` set without matching `lang` and domain | Set `yandex_domain`, `lang`, and `lr` together. |
| Fewer pages than `max_pages` | Yandex ran out of results | Expected. Check `pagination_limit_reached` and `pages_processed` on the item. |
| Empty dataset | Query returns nothing on that domain and region | Broaden the keyword and check it manually on the chosen `yandex_domain`. |
| Run stops early with a charge-limit message | The run's spending limit cannot cover the setup fee plus one page | Raise the run's maximum charge or add funds, then retry. |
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
