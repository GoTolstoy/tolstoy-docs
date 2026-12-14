---
name: store-analytics
description: Read a store's analytics report through the Tolstoy MCP server - engaged shoppers, opens, orders and attributed revenue of its Tolstoy widgets, and the events it sends with the Tolstoy SDK. Use when the user asks how the store's widgets perform, for store analytics numbers, or for counts of the store's own SDK events.
---

# Store analytics

The store analytics report is the calculation behind the merchant's Analytics
page in Tolstoy and its export. A number taken from it matches what the merchant
sees; a number built another way has another meaning and will not match.

## Prerequisites

The [Tolstoy MCP server](https://developers.gotolstoy.com/agents/connect)
must be connected to the merchant's workspace.

## Read the report

[`get_store_analytics`](https://developers.gotolstoy.com/agents/reference/store-analytics)
takes UTC dates and a list of report sections. For example, these inputs request both sections.

```json
{"dateFrom": "2026-11-01", "dateTo": "2026-11-09", "sections": ["overview", "details"]}
```

- The period is UTC days, up to 180 days. The report reads tables that build
  each night, so it covers the days before today; events sent today appear after
  the next build, from about 06:30 UTC.
- `appUrl` selects a store. The default is the largest live store in the
  workspace. The report lists the available stores in `stores`.
- `widgetIds` is a list of widget IDs. Omit it for all widgets.
- `channel` selects `web` or `app` (Tapcart). Omit it for both.
- `window` (`24h`, `3d`, `7d`, `30d`, default `24h`) sets how long after a
  widget opens an order still counts.
- The `overview` section holds `overview` (`current` and `previous` period),
  `daily`, `widgetCatalog`, `liveWidgetTypes`, `widgetTypes` and `widgets`. The
  `details` section holds `topVideos`, `topProducts`, `events`, `tryOn` and
  `chat`. A section that was not asked for is `null`.
- `null` means nothing was measured; `0` is a measured zero. Rows do not add up:
  one shopper or order can count under several widgets.

The tool description defines each metric.

## Events sent with the Tolstoy SDK

A store's developer can send the store's own events, such as clicks on a
button, with the Tolstoy SDK. The SDK is for code that the store runs on its own
pages; a Tolstoy AI widget sends its events with its analytics plugin instead.

```javascript
import { TolstoySDK } from 'https://widgets-sdk.gotolstoy.com/tolstoy-sdk.js';

const tolstoy = new TolstoySDK({ appKey: 'APP_KEY' });
tolstoy.analytics.track('expand_product_details', { productId: '123' });
```

Setup, the shopper's consent and the API:
https://developers.gotolstoy.com/storefront/tolstoy-sdk.

The report lists these events in `events` (details section) with widget type
`tolstoy-sdk`, the name `tolstoy-sdk.<name>`, and their event and shopper
counts. They are never opens, engaged shoppers, try-ons, add to carts or revenue
of Tolstoy's widgets.

To plan which events to send, to work out rates from these counts, and to judge
the numbers against benchmarks, use the `ecommerce-analytics` skill.
