# Paperclip AI Plugin for Tweet Search & X (Twitter) Data

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
This Paperclip Twitter plugin calls the Xquik X (Twitter) data API.

Use this Paperclip tweet search plugin to give AI agents live Twitter data.
Its 6 read-only tools run Twitter search, tweet lookup & Twitter user search.
Agents also read Twitter profiles, a Twitter timeline & Twitter trends for Twitter automation.
Pay-as-you-go reads cost $0.00015 per result.

Xquik is the world's fastest and cheapest X (Twitter) scraper service with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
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

Public reads need no X API key or Twitter API key from X Corp.

1. Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup) and copy a key from [your Xquik account](https://dashboard.xquik.com/en/api-keys).
2. Create a Paperclip secret that holds the key.
3. Go to **Settings**, then **Plugins**, then **Xquik**.
4. Set **Xquik API key secret** on the **Configuration** tab, then save.

## Run a Twitter bot & Twitter automation in Paperclip

An agent calls `xquik.search_tweets` to search Twitter with Twitter search operators.
It runs Twitter advanced search & returns the newest matching posts.

```json
{ "q": "paperclip ai -filter:replies", "queryType": "Latest", "limit": 20 }
```

Next, read the [tool table](#tools), the [tool parameters](#tool-parameters) or the [Paperclip plugin docs](https://docs.paperclip.ing/administration/plugins/).

<!-- trust:start -->

## Benchmarks & usage

[![@xquik/paperclip-plugin-xquik downloads on npm](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fnpm-xquik-paperclip-plugin-xquik.json)](https://www.npmjs.com/package/@xquik/paperclip-plugin-xquik)
[![X (Twitter) API p99 server read time](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Frest-p99.json)](https://xquik.com/en/benchmarks#speed)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/13727/badge)](https://www.bestpractices.dev/projects/13727)

- 1,700+ downloads of @xquik/paperclip-plugin-xquik on npm ([source](https://www.npmjs.com/package/@xquik/paperclip-plugin-xquik)) <!-- trust:npm-xquik-paperclip-plugin-xquik 1747 -->
- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- This repo meets the OpenSSF Best Practices passing criteria ([source](https://www.bestpractices.dev/projects/13727)) <!-- trust:openssf-paperclip-plugin-xquik 1 -->

Checked on 2026-12-21. See each number with its date & source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## Tools

| Agent task | Paperclip tool | Result |
| --- | --- | --- |
| Search tweets | `xquik.search_tweets` | Run Twitter search with query operators. |
| Read 1 tweet | `xquik.lookup_tweet` | Run a tweet lookup by post ID. |
| Search Twitter users | `xquik.search_users` | Search Twitter users by name or username. |
| Read a profile | `xquik.get_user` | Get public X (Twitter) profile data. |
| Read a user timeline | `xquik.get_user_tweets` | List recent posts from 1 user. |
| Read Twitter trends | `xquik.get_trends` | Read X trends & Twitter trending topics by WOEID, country or location. |

This plugin doesn't export followers or publish posts.
Use the [Xquik API](https://docs.xquik.com/api-reference/overview) & Twitter scraper API for follower exports or posting.

## Tool parameters

- `xquik.search_tweets` takes `limit` from 1 to 10,000.
- `xquik.get_trends` reads a region from `woeid`, `country` or `location`.
- `country` takes a name or a 2-letter code, such as `Turkey` or `TR`.
- `location` takes a town or country name, such as `Istanbul`.
- `woeid` wins over `country` & `location`.
- See what is trending on Twitter worldwide when you name no region.

## Configuration

- `apiBaseUrl` is the Xquik API endpoint. It defaults to `https://xquik.com/api/v1`.
- `apiKeySecretRef` is the Paperclip secret reference for the Xquik API key.
- `defaultSearchLimit` is the default tweet search limit, from 1 to 10,000.
- `defaultTrendCount` is the default trend count, from 1 to 50.

Paperclip resolves the API key at call time & sends the `x-api-key` header.

## Accountless access & remote MCP

Need accountless REST access outside Paperclip?
Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) start at $10 with no signup, at $0.00015 per result.
For per-call HTTP 402 reads with Tempo USDC, follow the [MPP quickstart](https://docs.xquik.com/mpp/quickstart).
For MCP clients, connect `https://xquik.com/mcp` per the [MCP guide](https://docs.xquik.com/mcp/overview).

## Questions

### What X (Twitter) data can AI agents read?

AI agents run tweet search, tweet lookup, profile reads, timelines & Twitter trends.
All 6 tools are read-only for safe X bot & Twitter bot workflows.

### Do I need an X (Twitter) developer account?

No. Run Twitter search without account credentials using 1 Xquik API key.
This plugin runs public reads only.
You need no X developer account or Twitter developer account.
X account actions like posting & bookmarking need a connected X account.

### Is this the official X (Twitter) API?

No. Xquik runs an independent [X API alternative](https://docs.xquik.com/alternatives/x-api) & Twitter API alternative.
This plugin calls Xquik's Twitter data API, not the official Twitter API.

### How does Xquik X (Twitter) API pricing work?

Xquik charges only for delivered, unique, filter-matching results.
Pay-as-you-go reads cost $0.00015 per result with a $10 minimum top-up.
Monthly plans start at $20, with up to 20% volume discounts.
See [X API pricing & Twitter API pricing](https://docs.xquik.com/guides/billing) or [billing](https://dashboard.xquik.com/en/billing) for current plans & live prices.

## More Xquik tools

- [X (Twitter) scraper API & MCP server](https://github.com/Xquik-dev/x-twitter-scraper) with REST, MCP & Skill setup.
- X (Twitter) API SDKs for [TypeScript](https://github.com/Xquik-dev/x-twitter-scraper-typescript), [Python](https://github.com/Xquik-dev/x-twitter-scraper-python), [Go](https://github.com/Xquik-dev/x-twitter-scraper-go), [Ruby](https://github.com/Xquik-dev/x-twitter-scraper-ruby), [Java](https://github.com/Xquik-dev/x-twitter-scraper-java), [Kotlin](https://github.com/Xquik-dev/x-twitter-scraper-kotlin), [C#](https://github.com/Xquik-dev/x-twitter-scraper-csharp) & [PHP](https://github.com/Xquik-dev/x-twitter-scraper-php).
- [X (Twitter) CLI](https://github.com/Xquik-dev/x-twitter-scraper-cli) for terminal workflows.
- The [X (Twitter) API alternative skill](https://github.com/Xquik-dev/x-api) & [X (Twitter) advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search).
- X (Twitter) agent plugins for [OpenClaw](https://github.com/Xquik-dev/tweetclaw) & [Hermes Agent](https://github.com/Xquik-dev/hermes-tweet).
- The [X (Twitter) API documentation source](https://github.com/Xquik-dev/xquik-docs).
- X (Twitter) integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Prefect](https://github.com/Xquik-dev/prefect-xquik), [Haystack](https://github.com/Xquik-dev/xquik-haystack), [Terraform](https://github.com/Xquik-dev/terraform-provider-x-twitter-scraper), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase) & [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik).
- X (Twitter) MCP for [AI agents](https://github.com/Xquik-dev/xquik-mcp), [VS Code](https://github.com/Xquik-dev/xquik-vscode) & [Raycast](https://github.com/Xquik-dev/xquik-raycast).
- [Xquik X (Twitter) API & scraper](https://xquik.com) and the [X (Twitter) API documentation](https://docs.xquik.com/api-reference/overview).
- [Xquik docs](https://docs.xquik.com), [Xquik llms.txt](https://xquik.com/llms.txt) & [docs llms.txt](https://docs.xquik.com/llms.txt) for AI agents.

## Help & contributing

- Read the [OpenAPI schema](https://xquik.com/openapi.json).
- Ask usage questions through the [organization support policy](https://github.com/Xquik-dev/.github/blob/main/SUPPORT.md).
- Report vulnerabilities through the [organization security policy](https://github.com/Xquik-dev/.github/blob/main/SECURITY.md).
- Read the [contribution guide](https://github.com/Xquik-dev/.github/blob/main/CONTRIBUTING.md), then run `bin/check-local --no-status`.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
