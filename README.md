# Paperclip AI plugin for tweet search and X (Twitter) data

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
This Paperclip Twitter plugin calls the [Xquik X (Twitter) data API](https://xquik.com), documented at [docs.xquik.com](https://docs.xquik.com).

Use this Paperclip tweet search plugin to give AI agents live X (Twitter) data.
Its 6 read-only tools run Twitter search, tweet lookup, and Twitter user search.
Agents also read Twitter profiles, a Twitter timeline, and Twitter trends for Twitter automation.
Pay-as-you-go reads cost USD 0.00015 per result, or USD 0.15 per 1,000 results.

Xquik is the world's fastest and cheapest X (Twitter) scraper service with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Public reads and search run on Xquik's own infrastructure without an X account or X (Twitter) developer account.
Connected X accounts serve only posting and write actions.
Xquik is independent and not affiliated with X Corp.

<!-- trust:win:start -->

The Xquik REST API read 45 tweets per second on 2026-10-15. That cost $0.15 per 1,000. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.173 per 1,000. [Compare each run](https://xquik.com/en/benchmarks#benchmark-x-tweet-scraper). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

<!-- trust:win:end -->

## Install the Paperclip X (Twitter) plugin

The plugin needs Node.js 24.11 or newer.

```sh
paperclipai plugin install @xquik/paperclip-plugin-xquik
```

Pin the current release for reproducible installs.

```sh
paperclipai plugin install @xquik/paperclip-plugin-xquik --version 0.2.1
```

## Add your Xquik API key

Public reads run on Xquik's own infrastructure and need no X API key or Twitter API key from X Corp.

1. Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup) and copy a key from [your Xquik account](https://dashboard.xquik.com/en/api-keys).
2. Create a Paperclip secret that holds the key.
3. Go to **Settings**, then **Plugins**, then **Xquik**.
4. Set **Xquik API key secret** on the **Configuration** tab, then save.

## Run a Twitter bot and Twitter automation in Paperclip

An agent calls `xquik.search_tweets` to search tweets and posts with Twitter search operators.
It runs Twitter advanced search, supports Twitter search by date with `sinceTime` and `untilTime`, and returns matching posts.

```json
{ "q": "paperclip ai -filter:replies", "queryType": "Latest", "limit": 20 }
```

Next, read the [tool table](#tools), the [tool parameters](#tool-parameters), or the [Paperclip plugin docs](https://docs.paperclip.ing/administration/plugins/).

<!-- trust:start -->

## Benchmarks and usage

[![@xquik/paperclip-plugin-xquik downloads on npm](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fnpm-xquik-paperclip-plugin-xquik.json)](https://www.npmjs.com/package/@xquik/paperclip-plugin-xquik)
[![X (Twitter) API p99 server read time](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Frest-p99.json)](https://xquik.com/en/benchmarks#speed)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/13727/badge)](https://www.bestpractices.dev/projects/13727)

- 1,700+ downloads of @xquik/paperclip-plugin-xquik on npm ([source](https://www.npmjs.com/package/@xquik/paperclip-plugin-xquik)) <!-- trust:npm-xquik-paperclip-plugin-xquik 1774 -->
- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- This repo meets the OpenSSF Best Practices passing criteria ([source](https://www.bestpractices.dev/projects/13727)) <!-- trust:openssf-paperclip-plugin-xquik 1 -->

Checked on 2026-12-28. See each number with its date and source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## Tools

| Agent task | Paperclip tool | Xquik endpoint | Result |
| --- | --- | --- | --- |
| Search tweets and posts | `xquik.search_tweets` | `GET /api/v1/x/tweets/search` | Run Twitter search with query operators and date bounds. |
| Read 1 tweet | `xquik.lookup_tweet` | `GET /api/v1/x/tweets/{id}` | Run a tweet lookup by post ID. |
| Search Twitter users | `xquik.search_users` | `GET /api/v1/x/users/search` | Search Twitter users by name or username. |
| Read a profile | `xquik.get_user` | `GET /api/v1/x/users/{id}` | Get public X (Twitter) profile data. |
| Read a user timeline | `xquik.get_user_tweets` | `GET /api/v1/x/users/{id}/tweets` | List recent posts from 1 user. |
| Read Twitter trends | `xquik.get_trends` | `GET /api/v1/x/trends` | Read X trends and Twitter trending topics by WOEID, country, or location. |

This plugin does not export followers or publish posts.
Use the [Xquik API](https://docs.xquik.com/api-reference/overview) and Twitter scraper API for follower exports, active monitors, or connected-account posting.

## Tool parameters

- `xquik.search_tweets` accepts `q` (required), `queryType` (`"Latest"` or `"Top"`, default `"Latest"`), `limit` from 1 to 10,000, `cursor`, `sinceTime`, and `untilTime` (ISO 8601 timestamps for search tweets by date).
- `xquik.lookup_tweet` accepts `id` (required post ID).
- `xquik.search_users` accepts `q` (required) and `cursor`.
- `xquik.get_user` accepts `id` (required user ID or username).
- `xquik.get_user_tweets` accepts `id` (required), `cursor`, `includeReplies` (default `false`), and `includeParentTweet` (default `false`).
- `xquik.get_trends` reads a region from `woeid`, `country`, or `location`, with `count` from 1 to 50.
- `country` takes a name or a 2-letter code, such as `Turkey` or `TR`.
- `location` takes a town or country name, such as `Istanbul`.
- `woeid` wins over `country` and `location`, and omitting all three returns worldwide Twitter trends.
- See what is trending on Twitter worldwide when you name no region.

Paginated tools return `has_next_page` and `next_cursor`.
Pass `next_cursor` back as `cursor` to read the next page.

## Configuration

- `apiBaseUrl` is the Xquik API endpoint. It defaults to `https://xquik.com/api/v1`.
- `apiKeySecretRef` is the Paperclip secret reference for the Xquik API key.
- `defaultSearchLimit` is the default tweet search limit, from 1 to 10,000 (default 20).
- `defaultTrendCount` is the default trend count, from 1 to 50 (default 10).

Paperclip resolves the API key at call time and sends the `x-api-key` header.

## Accountless access and remote MCP

### Prepaid Guest Wallets

Need accountless REST access outside Paperclip for tweet search, user search, timelines, or follower reads?
Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) start at USD 10 and go up to USD 250 with no Xquik signup, at USD 0.00015 per result.
Create a hosted checkout after explicit confirmation with a cryptographically random UUID v4 `Idempotency-Key` from `uuidgen`.

```sh
idempotency_key=$(uuidgen | tr '[:upper:]' '[:lower:]')
response=$(curl -fsS -X POST https://xquik.com/api/v1/guest-wallets \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $idempotency_key" \
  -d '{"amount_minor": 1000, "currency": "usd"}')
api_key=$(jq -r '.api_key' <<<"$response")
checkout_url=$(jq -r '.checkout_url' <<<"$response")
```

Store `api_key` and `Idempotency-Key` as secrets, never in logs or shared configs.
Share only `checkout_url` to complete payment, then poll `GET https://xquik.com/api/v1/guest-wallets/status` with `Authorization: Bearer $api_key` until `usable` is `true`.
Once active, pass `Authorization: Bearer $api_key` to call `GET https://xquik.com/api/v1/x/tweets/search` and other eligible paid-read routes.
Guest Wallets cover eligible paid-read routes only and exclude writes, monitors, webhooks, extractions, and account management.

### Direct MPP HTTP 402 reads

For per-call HTTP 402 reads with Tempo USDC, follow the [MPP quickstart](https://docs.xquik.com/mpp/quickstart).
Direct MPP HTTP 402 covers only the 21 fixed-price `x-payment-info` GET routes in Xquik's OpenAPI spec, such as `GET /api/v1/x/tweets/{id}`, `GET /api/v1/x/users/{id}`, `GET /api/v1/x/followers/check`, `GET /api/v1/trends`, `GET /api/v1/x/trends`, and `GET /api/v1/x/articles/{tweetId}` (USD 0.00075 per article, and USD 0.00015 on the other 20 routes).
Direct MPP does not cover tweet search, user search, or timelines.
Use a Guest Wallet or an Xquik API key for search and timeline reads.

### Remote Twitter MCP and X MCP

Connect MCP clients to Xquik's remote MCP server at `https://xquik.com/mcp` over Streamable HTTP using OAuth 2.1 or an Xquik API key.
Code Mode exposes 4 tools (`docs`, `search`, `execute`, and `whoami`) for route discovery and execution.
Read-only documentation search runs at `https://docs.xquik.com/mcp`.
Read the [MCP guide](https://docs.xquik.com/mcp/overview) for client configs and setup steps.

## Create a support ticket

AI agents can open an Xquik Support ticket through REST or MCP with a full-access Xquik API key.
Use `POST https://xquik.com/api/v1/support/tickets` for REST, or connect `https://xquik.com/mcp` for MCP.

1. Send `POST /api/v1/support/tickets` with JSON fields `subject` and `body`.
2. Pass a random UUID v4 in the `Idempotency-Key` header for retries.
3. Save the ticket's `publicId` as `{id}`, or `public_id` in MCP.
4. Check status and replies with `GET /api/v1/support/tickets/{id}`.
5. Add details with `POST /api/v1/support/tickets/{id}/messages` and a JSON `body` field.

Keep `subject` between 1 and 500 characters, and keep `body` between 1 and 10,000 characters.
Include the goal, expected result, endpoint name, sanitized inputs, HTTP status, error code, and `x-request-id` header.
Remove API keys, credentials, cookies, and private data before you send a report.

## X (Twitter) API pricing and rate limits

Xquik is the cheapest X (Twitter) data API and scraper service.
Official X (Twitter) API pricing charges USD 0.005 per post read, or USD 5.00 per 1,000 posts, verified on the [X (Twitter) pricing page](https://docs.x.com/x-api/getting-started/pricing).
Xquik charges only for delivered, unique, filter-matching results at USD 0.00015 per result (33 times less per post read).
Empty filtered searches, invalid inputs, and failed calls cost 0 credits.
Xquik and marketplace listings carry no free tier.

| Plan or operation | Price or credit cost | Effective rate | Notes |
| --- | --- | --- | --- |
| Pay-as-you-go (PAYG) top-up | USD 10 for 66,666 credits | USD 0.00015 per credit, or USD 0.15 per 1,000 | Credits never expire. |
| Starter plan | USD 20 a month for 140,000 credits | USD 0.143 per 1,000 | Saves 4% versus PAYG. Unused credits carry over. |
| Pro plan | USD 99 a month for 770,000 credits | USD 0.129 per 1,000 | Saves 14% versus PAYG. Unused credits carry over. |
| Business plan | USD 199 a month for 1,670,000 credits | USD 0.119 per 1,000 | Saves 20% versus PAYG. Unused credits carry over. |
| Public reads | 1 credit per delivered result | USD 0.00015 PAYG | Tweets, profiles, followers, and replies. Articles cost 5 credits. AI post analysis costs 2. |
| Trends (`GET /api/v1/x/trends`) | 1 credit per request | USD 0.00015 PAYG | Up to 50 trends per request. |
| Standard writes and DMs | 10 credits per call | USD 0.0015 PAYG | Likes, reposts, follows, bookmarks, deletes, media uploads, and direct messages. |
| Create post or reply | 30 credits text-only | USD 0.0045 PAYG | Adds 2 credits per started MB of media. |
| Active account or post monitor | 40 credits per active monitor-hour | USD 0.144 a day PAYG | Stored events and signed webhook deliveries included. |
| Active keyword monitor | 60 credits per active monitor-hour | USD 0.216 a day PAYG | Stored events and signed webhook deliveries included. |
| Empty, failed, or filtered calls | 0 credits | USD 0 | Bad input, empty searches, and failed requests cost zero. |

Read endpoints (`GET`, `HEAD`, and `OPTIONS`) allow 500 requests per second per account across all API keys.
Requests over a limit return HTTP `429` with code `rate_limit_exceeded` and a `Retry-After` header.
See the [rate limits guide](https://docs.xquik.com/guides/rate-limits) for every limit bucket.

## Migrate from TwitterAPI.io

TwitterAPI.io permanently shut down on 2026-12-19 and now returns HTTP `410` (`service_discontinued`).
Xquik is the fastest, cheapest TwitterAPI.io alternative.
It uses the same `x-api-key` header and `next_cursor` pagination, at USD 0.00015 per unique, delivered, filter-matching result and 0 credits on empty calls.
Replace retired TwitterAPI.io tool calls in Paperclip agents with these 6 read-only tools.

| Discontinued TwitterAPI.io route | Paperclip tool | Xquik route |
| --- | --- | --- |
| `GET /twitter/tweet/advanced_search` | `xquik.search_tweets` | `GET /api/v1/x/tweets/search` |
| `GET /twitter/tweets` | `xquik.lookup_tweet` (1 post per call) | `GET /api/v1/x/tweets/{id}` |
| `GET /twitter/user/search` | `xquik.search_users` | `GET /api/v1/x/users/search` |
| `GET /twitter/user/info` | `xquik.get_user` | `GET /api/v1/x/users/{id}` |
| `GET /twitter/user/last_tweets` | `xquik.get_user_tweets` | `GET /api/v1/x/users/{id}/tweets` |
| `GET /twitter/trends` | `xquik.get_trends` | `GET /api/v1/x/trends` |

Public reads run on Xquik's own infrastructure with no X account, cookies, or caller-managed proxies.
Follow the [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io) for every route mapping.

## Questions

### What X (Twitter) data can AI agents read?

AI agents run tweet search, tweet lookup, user search, profile reads, timelines, and Twitter trends.
All 6 tools are read-only for safe X bot and Twitter bot workflows.

### Do I need an X (Twitter) developer account?

No. Run Twitter search without account credentials using 1 Xquik API key.
Public reads and monitors run on Xquik's own infrastructure without an X account or Twitter developer account.
This plugin runs public reads only.
Connected X accounts serve only posting and write actions such as creating posts, replies, likes, reposts, follows, bookmarks, and direct messages.

### Is this the official X (Twitter) API?

No. Xquik runs an independent [X API alternative](https://docs.xquik.com/alternatives/x-api) and Twitter API alternative.
This plugin calls Xquik's Twitter data API, not the official Twitter API.

### How does Xquik X (Twitter) API pricing work?

Xquik charges only for delivered, unique, filter-matching results.
Pay-as-you-go reads cost USD 0.00015 per result, or USD 0.15 per 1,000, from a USD 10 top-up for 66,666 credits.
Monthly plans are Starter at USD 20 for 140,000 credits, Pro at USD 99 for 770,000 credits, and Business at USD 199 for 1,670,000 credits.
Unused plan credits carry over every billing period, and empty, failed, or filtered calls cost 0 credits.
See [X API pricing and Twitter API pricing](https://docs.xquik.com/guides/billing) or [billing](https://dashboard.xquik.com/en/billing) for current plans and live prices.

## More Xquik tools

- [X (Twitter) scraper API and MCP server](https://github.com/Xquik-dev/x-twitter-scraper) with REST, MCP, and Skill setup.
- X (Twitter) API SDKs for [TypeScript](https://github.com/Xquik-dev/x-twitter-scraper-typescript), [Python](https://github.com/Xquik-dev/x-twitter-scraper-python), [Go](https://github.com/Xquik-dev/x-twitter-scraper-go), [Ruby](https://github.com/Xquik-dev/x-twitter-scraper-ruby), [Java](https://github.com/Xquik-dev/x-twitter-scraper-java), [Kotlin](https://github.com/Xquik-dev/x-twitter-scraper-kotlin), [C#](https://github.com/Xquik-dev/x-twitter-scraper-csharp), and [PHP](https://github.com/Xquik-dev/x-twitter-scraper-php).
- [X (Twitter) CLI](https://github.com/Xquik-dev/x-twitter-scraper-cli) for terminal workflows.
- The [X (Twitter) API alternative skill](https://github.com/Xquik-dev/x-api) and [X (Twitter) advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search).
- X (Twitter) agent plugins for [OpenClaw](https://github.com/Xquik-dev/tweetclaw) and [Hermes Agent](https://github.com/Xquik-dev/hermes-tweet).
- The [X (Twitter) API documentation source](https://github.com/Xquik-dev/xquik-docs).
- X (Twitter) integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Prefect](https://github.com/Xquik-dev/prefect-xquik), [Haystack](https://github.com/Xquik-dev/xquik-haystack), [Terraform](https://github.com/Xquik-dev/terraform-provider-x-twitter-scraper), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase), and [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik).
- X (Twitter) MCP for [AI agents](https://github.com/Xquik-dev/xquik-mcp), [VS Code](https://github.com/Xquik-dev/xquik-vscode), and [Raycast](https://github.com/Xquik-dev/xquik-raycast).
- [Xquik X (Twitter) API and scraper](https://xquik.com) and the [X (Twitter) API documentation](https://docs.xquik.com/api-reference/overview).
- [Xquik docs](https://docs.xquik.com), [Xquik llms.txt](https://xquik.com/llms.txt), and [docs llms.txt](https://docs.xquik.com/llms.txt) for AI agents.

## Help and contributing

- Read the [OpenAPI schema](https://xquik.com/openapi.json).
- Ask usage questions through the [organization support policy](https://github.com/Xquik-dev/.github/blob/main/SUPPORT.md).
- Report vulnerabilities through the [organization security policy](https://github.com/Xquik-dev/.github/blob/main/SECURITY.md).
- Read the [contribution guide](https://github.com/Xquik-dev/.github/blob/main/CONTRIBUTING.md), then run `bin/check-local --no-status`.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
