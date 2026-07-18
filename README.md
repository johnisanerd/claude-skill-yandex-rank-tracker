# claude-skill-yandex-rank-tracker

A [Claude and agent skill](https://agentskills.io/specification) that checks and tracks where a site ranks on Yandex, powered by the [Yandex Search Scraper, per-result edition](https://apify.com/johnvc/yandex-scrape-yandex-search-results-at-scale---per-result?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it a keyword plus a Yandex domain, language, and lr region and it returns the ranked organic list with position, title, link, displayed link, and snippet, stamped with the run timestamp. Match your domain against the rows to get today's position, then repeat on a schedule to build a rank history for Moscow, Saint Petersburg, or any other region.

## Install

```bash
npx skills add johnisanerd/claude-skill-yandex-rank-tracker
```

The skill lives in the `apify-yandex-rank-tracker/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Yandex Search Scraper, per-result edition](https://apify.com/johnvc/yandex-scrape-yandex-search-results-at-scale---per-result?fpr=9n7kx3&fp_sid=skillrepo) (pay per result, MCP-ready)
- Companion skill: [claude-skill-yandex-scraper-bulk-serp](https://github.com/johnisanerd/claude-skill-yandex-scraper-bulk-serp)
