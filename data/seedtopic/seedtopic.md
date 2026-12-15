## Overview

SeedTopic is a self-serve Reddit marketing platform and Customer REST API (`/api/client/v1`, OpenAPI 3.1) for SaaS, AI, and developer teams. It provides a free first live brand Reddit diagnosis, subreddit rule and removal-risk pre-checks, immediate or scheduled posting (`scheduled_at`), layered comments and original-poster (`reply_as: "op"`) replies, independent logged-out public visibility verification, and 24h/48h/72h post exposure screenshots.

SeedTopic is an independent third-party platform operated by PocketAIGC and is not affiliated with or endorsed by Reddit, Inc.

## Key Features

- Free first live brand Reddit diagnosis after sign-in (`0/10/+20` credit tiers)
- Subreddit rule lookup and zero-credit-hold dry-run previews (`GET /boards`, `POST /order-previews`, `POST /order-plan-previews`)
- Four post retention guarantee tiers: 48h (18 credits), 7d (38 credits), 14d (68 credits), and 30d (98 credits) with automatic full credit refund if removed within the selected window
- Scheduled posting (`scheduled_at`), chained follow-up comments, and original-poster replies (`reply_as: "op"`)
- Logged-out public visibility verification across posts, comments, and OP replies, plus 24h/48h/72h exposure screenshots for post orders
- Customer REST API (`/api/client/v1`) with OpenAPI 3.1 specs, 7-language documentation, idempotency keys, and HMAC-SHA256 webhooks

## Pricing

Freemium / pay-as-you-go credit packs ($18 to $999, no recurring subscription; up to 25% bonus credits at the $999 tier / 1,250 credits). First live brand diagnosis is free after sign-in. Referral program grants 18 credits each when a referred peer completes a $99+ first top-up.

## Links

- Website: <https://seedtopic.com/en/home>
- Reddit Marketing API Overview: <https://seedtopic.com/en/features/reddit-marketing-api>
- Interactive 7-Language API Docs (OpenAPI 3.1): <https://seedtopic.com/api-docs?lang=en>
- MIT Runnable Examples: <https://github.com/Pocketaigc/reddit-automod-precheck-examples>
