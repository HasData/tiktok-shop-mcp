# TikTok Shop MCP Server

<!-- mcp-name: com.hasdata/tiktok-shop -->

A hosted [TikTok Shop MCP server](https://hasdata.com/apis/tiktok-shop-api?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp&utm_content=readme-intro) that gives Claude, Cursor, Windsurf and any other MCP client four read-only TikTok Shop tools. Search the shop by keyword, open a product with its price and stock per SKU, browse a category, and list a seller's storefront, all as structured JSON, with no TikTok seller account and no seller authorization.

It covers TikTok Shop in the United States only, with prices in US dollars. It reads public pages and does not sign in, place orders, or act as a seller.

**1,000 free credits every month, no card required**, which is 100 TikTok Shop calls.

```
https://mcp.hasdata.com/mcp?apis=tiktok_shop
```

[![Glama score](https://glama.ai/mcp/servers/HasData/tiktok-shop-mcp/badges/score.svg)](https://glama.ai/mcp/servers/HasData/tiktok-shop-mcp)
[![tool contract](https://github.com/HasData/tiktok-shop-mcp/actions/workflows/contract.yml/badge.svg)](https://github.com/HasData/tiktok-shop-mcp/actions/workflows/contract.yml)
[![MCP](https://img.shields.io/badge/MCP-remote%20%7C%20streamable%20HTTP-6366f1?style=flat-square)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/tools-4-10b981?style=flat-square)](#tools)
[![npm](https://img.shields.io/npm/v/@hasdata/tiktok-shop-mcp?style=flat-square&logo=npm&label=npm&color=cb3837)](https://www.npmjs.com/package/@hasdata/tiktok-shop-mcp)
[![PyPI](https://img.shields.io/pypi/v/hasdata-tiktok-shop-mcp?style=flat-square&logo=pypi&logoColor=white&label=PyPI&color=3775a9)](https://pypi.org/project/hasdata-tiktok-shop-mcp/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

## Contents

- [What you need](#what-you-need)
- [Quick start](#quick-start)
- [Example prompts](#example-prompts)
- [Tools](#tools)
- [Resources](#resources)
- [Errors and failure paths](#errors-and-failure-paths)
- [Pricing, free tier and limits](#pricing-free-tier-and-limits)
- [Tool selection](#tool-selection)
- [How it compares](#how-it-compares)
- [FAQ](#faq)
- [HasData links](#hasdata-links)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## What you need

An MCP client and a HasData API key from the [dashboard](https://app.hasdata.com/sign-up?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp), free to create. This is a remote server, so setup is a URL and an `x-api-key` header, with no container to run and no TikTok seller or developer account anywhere in the flow. A client that only speaks stdio reaches it through a thin launcher, published as `@hasdata/tiktok-shop-mcp` on npm and `hasdata-tiktok-shop-mcp` on PyPI, shown below.

## Quick start

The server URL is the same for every client. Each block follows that client's documented format for a remote server.

| Field | Value |
| :--- | :--- |
| URL | `https://mcp.hasdata.com/mcp?apis=tiktok_shop` |
| Transport | HTTP, streamable |
| Auth header | `x-api-key: YOUR_HASDATA_API_KEY` |

Clients with OAuth support can add the same URL as a connector and sign in without putting a key in a config file.

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http tiktok-shop "https://mcp.hasdata.com/mcp?apis=tiktok_shop" \
  --header "x-api-key: YOUR_HASDATA_API_KEY"
```

</details>

<details>
<summary><b>Claude Desktop</b></summary>

Customize, then Connectors, then Add, then Add custom connector. Paste `https://mcp.hasdata.com/mcp?apis=tiktok_shop`, continue and sign in.

For the config-file route, Claude Desktop loads only local (stdio) servers, so it reaches a remote server through a stdio launcher. The `@hasdata/tiktok-shop-mcp` package is that launcher, and it reads the key from the environment. Add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "tiktok-shop": {
      "command": "npx",
      "args": ["-y", "@hasdata/tiktok-shop-mcp"],
      "env": { "HASDATA_API_KEY": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

For Python instead of Node, swap the launcher for the PyPI package, which `uvx` runs without a manual install:

```json
{
  "mcpServers": {
    "tiktok-shop": {
      "command": "uvx",
      "args": ["hasdata-tiktok-shop-mcp"],
      "env": { "HASDATA_API_KEY": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>Cursor</b></summary>

`~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` for one:

```json
{
  "mcpServers": {
    "tiktok-shop": {
      "url": "https://mcp.hasdata.com/mcp?apis=tiktok_shop",
      "headers": { "x-api-key": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>Windsurf</b></summary>

`~/.config/devin/mcp_config.json` for every project, or `.devin/mcp_config.json` in one project. The remote server goes under `serverUrl`:

```json
{
  "mcpServers": {
    "tiktok-shop": {
      "serverUrl": "https://mcp.hasdata.com/mcp?apis=tiktok_shop",
      "headers": { "x-api-key": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>Cline</b></summary>

```json
{
  "mcpServers": {
    "tiktok-shop": {
      "url": "https://mcp.hasdata.com/mcp?apis=tiktok_shop",
      "type": "streamableHttp",
      "headers": { "x-api-key": "YOUR_HASDATA_API_KEY" },
      "disabled": false
    }
  }
}
```

</details>

<details>
<summary><b>VS Code</b></summary>

`.mcp.json` at the workspace root, or `~/.copilot/mcp-config.json` for every workspace:

```json
{
  "mcpServers": {
    "tiktok-shop": {
      "type": "http",
      "url": "https://mcp.hasdata.com/mcp?apis=tiktok_shop",
      "headers": { "x-api-key": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>Codex CLI</b></summary>

`~/.codex/config.toml`. Codex reads the key from the `HASDATA_API_KEY` environment variable:

```toml
[mcp_servers.tiktok-shop]
url = "https://mcp.hasdata.com/mcp?apis=tiktok_shop"
env_http_headers = { "x-api-key" = "HASDATA_API_KEY" }
```

</details>

<details>
<summary><b>Gemini CLI</b></summary>

`~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "tiktok-shop": {
      "httpUrl": "https://mcp.hasdata.com/mcp?apis=tiktok_shop",
      "headers": { "x-api-key": "YOUR_HASDATA_API_KEY" }
    }
  }
}
```

</details>

## Example prompts

Paste one into the client and the agent picks the tool itself. Each is annotated with the calls it takes, because in MCP the model decides how many calls to make and every successful call costs 10 credits.

> Open https://shop.tiktok.com/us/pdp/1732148099890254446 and give me the price, the stock of each variant, the shipping fee and the share of five-star ratings.

*One call, 10 credits. The product response carries every SKU with its own price and stock, the shipping block and the rating breakdown.*

> Take that product, find the store that sells it, and list what else the store sells, cheapest first.

*Two calls for the product and the first page of the store, 20 credits, plus one call for every further page. The product response names the seller, and the store tool takes that seller id. The agent should sort the listings on `extractedPrice` itself.*

> Browse the TikTok Shop Coffee category, id 700612. Give me its parent categories and the ten products with the most units sold across the first two pages.

*Two calls, 20 credits. The first page returns the breadcrumbs next to the products, and the second page is one more call with the page token.*

> Map the Drinks category, id 914824, and list every subcategory with its id.

*One call, 10 credits. A category with children returns them as `subcategories`, each with the id the category tool takes.*

> Search TikTok Shop for "matcha whisk" under $30, best sellers first, then open the top three and compare price, stock and shipping.

*Four calls, 40 credits. One search, then one product call each. TikTok applies filters loosely, so the agent should drop anything above $30 itself.*

> Compare two sellers. Pull stores 7494222678839887470 and 7495353502023781129 and set their ratings, followers, units sold and product counts side by side.

*Two calls, 20 credits. The store totals arrive with the first page, so no paging is needed.*

Paging costs a call each time. A category crawl that reads five pages is five calls and 50 credits. The free tier goes further on narrow questions than on open-ended crawls.

## Tools

| Tool | What it returns |
| --- | --- |
| `hasdata_tiktok_shop_search_searchTikTokShop` | Products for a keyword, with sort, deals, category, price and rating filters, the filter options TikTok offers for the query, and a `nextPageToken`. 10 credits a call |
| `hasdata_tiktok_shop_product_getTikTokShopProduct` | One product by id or URL, with price, rating breakdown, sold count, category path, shipping, every SKU with its price and stock, the shop and the first reviews. 10 credits a call |
| `hasdata_tiktok_shop_category_getTikTokShopCategory` | A category by id or URL, with its breadcrumbs, subcategories, a page of products, a set of reviews and a `nextPageToken`. 10 credits a call |
| `hasdata_tiktok_shop_store_getTikTokShopStore` | A seller's storefront by seller id or URL, with the store totals, the sort options, a page of products and a `nextPageToken`. 10 credits a call |

Four tools, all read-only. Samples below are trimmed from real calls, and the numbers in them move as TikTok Shop updates. Read them as shapes. Each tool name links to its endpoint reference.

The samples are the payload only. A `tools/call` result carries it twice, as one text block and as `structuredContent`. Both hold `url`, `status`, `text` and `json`, with the scraped data under `json`. From a raw JSON-RPC response read `result.structuredContent.json`, or parse `result.content[0].text` and take `.json`. A chat client unwraps that for you.

Ids chain the four tools together. Every product in a category or store listing carries its own `id` and a `seller` with the seller's `id`. A product response carries the `shop` that sells it and the id of every level of its category path. A category response carries ids for its breadcrumbs and subcategories. Each of those objects also holds a `hasdataLink`, the REST URL of the matching call, so an agent walks from a category to a product to the seller's whole storefront without constructing a URL.

### Search TikTok Shop

[`hasdata_tiktok_shop_search_searchTikTokShop`](https://docs.hasdata.com/apis/tiktok-shop/search?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp)

A keyword search over TikTok Shop US products.

| Parameter | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `q` | string | yes | The search query |
| `sort` | string | | Result order, one of `relevance`, `best_sellers` or `newest` |
| `deals` | boolean | | `true` returns only products with a deal |
| `categoryId` | string | | Comma-separated category ids from the `Categories` filter options |
| `minPrice` | number | | Minimum price in US dollars |
| `maxPrice` | number | | Maximum price in US dollars |
| `rating` | number | | `4` returns only products rated 4 stars and up. It is the one accepted value |
| `filterIds` | string | | Comma-separated TikTok filter ids, for filter options that have no parameter of their own |
| `nextPageToken` | string | | The `pagination.nextPageToken` from the previous response. Omit it for the first page |

The response holds the matching `products`, a `filters` list and `pagination.nextPageToken` for the next page. `filters` lists the options TikTok offers for the query, and each option carries a `hasdataLink` that applies it and keeps the other options of the request. Read the parameters off those links and do not build `filterIds` by hand. Products link to the product tool and sellers to the store tool.

> TikTok applies filters loosely, so a result can fall outside a filter. When a price ceiling has to hold, check `extractedPrice` on each product yourself.

### Get TikTok Shop product

[`hasdata_tiktok_shop_product_getTikTokShopProduct`](https://docs.hasdata.com/apis/tiktok-shop/product?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp)

One product by id or by URL.

| Parameter | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `productId` | string | yes, or `url` | The number at the end of a product URL. Keep it a string. The id is a 19-digit number that loses its last digits if it ever passes through a JavaScript `Number` |
| `url` | string | yes, or `productId` | The product URL on `shop.tiktok.com/us/pdp/`, in place of `productId`. The form with the title slug works as well as the bare id form |

`product` carries `title`, `price` as displayed and `extractedPrice` as a number, `currency`, `rating`, `reviewsCount`, `ratingBreakdown` with the count at each star, `soldCount`, `images`, `description`, `specifications`, `categories`, `shipping` and `skus`. Each SKU has its own `id`, `options`, `extractedPrice`, `stock` and `purchaseLimit`, so price and stock are read per variant. A product with several variants shows `price` as a range such as `$4.62 - 254.38`, with the low end in `extractedPrice` and the high end in `extractedMaxPrice`. `badges` and `extractedOriginalPrice` appear only on products that have them.

`shop` is the seller, with `rating` and the `followersCount`, `soldCount`, `productsCount`, `reviewsCount` and `videosCount` totals. `reviews` holds the first reviews on the product page, five in every call we sampled, each with `rating`, `text`, `date` and the `skuId` it was written for. `reviewerName` arrives masked, as in `O**z`, and some reviews carry none. `reviewsCount` and `ratingBreakdown` describe all of them.

> A product TikTok Shop does not sell in the US still comes back with `requestMetadata.status` set to `ok`, with an `error` string saying it is not available in the US and no `product` key. The call is billed like any other. Check that `product` is there before reading a field from it.

```json
{
  "product": {
    "id": "1732148099890254446",
    "title": "Yame First Harvest Matcha (100g)",
    "price": "$148.20",
    "extractedPrice": 148.2,
    "currency": "USD",
    "rating": 4.8,
    "reviewsCount": 456,
    "ratingBreakdown": { "1": 10, "2": 5, "3": 8, "4": 11, "5": 422 },
    "soldCount": 13016,
    "categories": [
      { "id": "700437", "name": "Food & Beverages", "level": 1, "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/category?categoryId=700437" },
      { "id": "914824", "name": "Drinks", "level": 2, "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/category?categoryId=914824" },
      { "id": "916488", "name": "Tea", "level": 3, "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/category?categoryId=916488" },
      { "id": "1346192", "name": "Green", "level": 4, "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/category?categoryId=1346192" }
    ],
    "shipping": { "freeShipping": true, "fee": "$0.00", "minDays": 4, "maxDays": 8, "estimatedDelivery": "Dec 11 - Dec 15" },
    "skus": [
      {
        "id": "1732148085430719086",
        "options": [{ "name": "Specifications", "value": "Default" }],
        "extractedPrice": 148.2,
        "currency": "USD",
        "stock": 15199,
        "purchaseLimit": 200
      }
    ]
  },
  "shop": {
    "id": "7494222678839887470",
    "name": "Nami Matcha",
    "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/store?sellerId=7494222678839887470",
    "rating": 4.8,
    "followersCount": 70604,
    "soldCount": 31175,
    "productsCount": 22
  },
  "reviews": [
    {
      "id": "7678192076682479374",
      "rating": 5,
      "text": "Aroma: It smelt really sweet and gentle like a green tea …",
      "date": "2026-08-26T04:26:48.612Z",
      "reviewerName": "O**z",
      "verifiedPurchase": true,
      "skuId": "1732148085430719086",
      "sku": "Default",
      "country": "US"
    }
  ]
}
```

### Get TikTok Shop category

[`hasdata_tiktok_shop_category_getTikTokShopCategory`](https://docs.hasdata.com/apis/tiktok-shop/category?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp)

A category page by id or by URL, with the category tree around it.

| Parameter | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `categoryId` | string | yes, or `url` | The number at the end of a category URL |
| `url` | string | yes, or `categoryId` | The category URL on `shop.tiktok.com/us/c/`, in place of `categoryId` |
| `nextPageToken` | string | | The `pagination.nextPageToken` from the previous response, sent together with the same `categoryId` or `url`. Omit it for the first page |

The first page returns `category` with its `id`, `name`, `level` and `parentId`, the `breadcrumbs` from the top level down, a page of `products`, `reviews` of products in the category, ten in every call we sampled, and `pagination`. A category with children also returns `subcategories`. Drinks returned fifteen, and the leaf category Coffee returned no such key. Later pages return only `products` and `pagination`.

Each product carries `id`, `title`, `url`, `imageUrl`, `price`, `extractedPrice`, `currency`, `reviewsCount`, `soldCount`, a `seller` and a `hasdataLink`. `rating`, `badges`, `freeShipping` and the discount fields `originalPrice`, `extractedOriginalPrice` and `discount` appear only on products that have them. The store tool returns its products in the same shape.

> The first page is not a fixed ranking. Three calls for the Coffee category returned 9, 14 and 14 products with no product in common. Key on `id` when you merge pages or repeat a call, and do not read a product's position as its rank.

> A category id TikTok Shop does not have comes back with `requestMetadata.status` set to `ok`, with an `error` string saying the category was not found and no `category` key. That call is billed too.

```json
{
  "category": {
    "id": "700612",
    "name": "Coffee",
    "level": 3,
    "parentId": "914824",
    "url": "https://shop.tiktok.com/us/c/coffee/700612"
  },
  "breadcrumbs": [
    { "id": "700437", "name": "Food & Beverages", "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/category?categoryId=700437" },
    { "id": "914824", "name": "Drinks", "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/category?categoryId=914824" },
    { "id": "700612", "name": "Coffee", "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/category?categoryId=700612" }
  ],
  "products": [
    {
      "id": "1729430892032594697",
      "title": "Hazelnut Flavored Coffee",
      "price": "$3.99",
      "extractedPrice": 3.99,
      "currency": "USD",
      "rating": 4.8,
      "reviewsCount": 143,
      "soldCount": 0,
      "seller": {
        "id": "7495353502023781129",
        "name": "Coffee Beanery",
        "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/store?sellerId=7495353502023781129"
      },
      "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/product?productId=1729430892032594697"
    }
  ],
  "reviews": [
    {
      "id": "7580163141930338103",
      "rating": 5,
      "text": "I have had a larger package of this and absolutely love it. …",
      "date": "2025-12-05T00:24:41.420Z",
      "reviewerName": "D**n",
      "product": {
        "id": "1729385057785057965",
        "title": "Micro Ingredients Organic Instant 10 in 1 Mushroom Coffee Powder",
        "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/product?productId=1729385057785057965"
      }
    }
  ],
  "pagination": { "nextPageToken": "JYzBEQQxDMIauofBOJj-G7tJ9okGCWbUtWE1Jzrx…" }
}
```

### Get TikTok Shop store

[`hasdata_tiktok_shop_store_getTikTokShopStore`](https://docs.hasdata.com/apis/tiktok-shop/store?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp)

A seller's storefront by seller id or by URL.

| Parameter | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `sellerId` | string | yes, or `url` | The number at the end of a store URL. Keep it a string, for the 19-digit reason given under the product tool |
| `url` | string | yes, or `sellerId` | The store URL on `shop.tiktok.com/us/store/`, in place of `sellerId` |
| `sort` | string | | Product order in the store, one of `best_sellers`, `new_releases`, `price_low_to_high` or `price_high_to_low`. Without it the store comes back with best sellers selected |
| `nextPageToken` | string | | The `pagination.nextPageToken` from the previous response, sent together with the same `sellerId` or `url`. Omit it for the first page |

`store` carries `name`, `url`, `logoUrl`, `description`, `rating` and the `followersCount`, `soldCount`, `productsCount`, `reviewsCount` and `videosCount` totals as integers. `sortOptions` lists the four orders, marks the active one with `selected` and gives each a `hasdataLink`. `products` is a page of listings in the shape the category tool returns. `pagination` is present while there is another page and absent on the last one, and later pages return only `products` and `pagination`.

> Chain on `id`. The store response reports `store.url` on `www.tiktok.com/shop/store/`, a form the `url` parameter rejects with a 422. The `shop.url` of a product response is on `shop.tiktok.com/us/store/` and is accepted.

> `productsCount` is the total TikTok reports and the pages can hold fewer. A store reporting 22 products paged out at 14. A price sort follows TikTok's own order and does not always match `extractedPrice`. One `price_low_to_high` page opened with 45.5, 34 and 44.2 dollars, and another store's page put three listings at 115.49 ahead of listings at 3.99. Count what you receive, and sort on `extractedPrice` yourself when the order matters.

```json
{
  "store": {
    "id": "7494222678839887470",
    "name": "Nami Matcha",
    "rating": 4.8,
    "followersCount": 70604,
    "soldCount": 31175,
    "productsCount": 22,
    "reviewsCount": 1250,
    "videosCount": 1891
  },
  "sortOptions": [
    { "name": "Best sellers", "selected": true, "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/store?sellerId=7494222678839887470" },
    { "name": "New releases", "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/store?sellerId=7494222678839887470&sort=new_releases" }
  ],
  "products": [
    {
      "id": "1732148099890254446",
      "title": "Yame First Harvest Matcha (100g)",
      "price": "$148.20",
      "extractedPrice": 148.2,
      "currency": "USD",
      "rating": 4.8,
      "reviewsCount": 456,
      "soldCount": 13016,
      "badges": ["Flash sale", "Holiday Haul"],
      "freeShipping": true,
      "hasdataLink": "https://api.hasdata.com/scrape/tiktok-shop/product?productId=1732148099890254446"
    }
  ],
  "pagination": { "nextPageToken": "MjBfV3prd0xERXdOakkxTURBd01Dd3hOemsxTnpJ…" }
}
```

## Resources

The server exposes 3 resources, one per parameter whose accepted values are a fixed list. Reading one returns the accepted values up front and costs no credits. The server defines no prompts.

| Resource | Parameter | Values | What it selects |
| --- | --- | ---: | --- |
| `hasdata://tiktok_shop_search/sort` | `sort` of the search tool | 3 | Result order, one of `relevance`, `best_sellers` or `newest` |
| `hasdata://tiktok_shop/rating` | `rating` of the search tool | 1 | Only products rated 4 stars and up. The value is `4` |
| `hasdata://tiktok_shop_store/sort` | `sort` of the store tool | 4 | Product order in the store, one of `best_sellers`, `new_releases`, `price_low_to_high` or `price_high_to_low` |

All three are served without an API key, so a client can read them before a user has signed up.

## Errors and failure paths

A failed tool call still answers HTTP 200. The MCP layer puts the failure inside the result, with `isError` set to `true` and the reason as text, so the agent reads a message where you might expect a status line. The two exceptions are a call with no key, which answers 401, and an `apis` value with no valid name, which answers 400.

**A wrong key surfaces as tool output while the connection stays up.** `tools/list` returns all four tools whatever key it is sent, so the client completes its handshake and shows green. The first tool call then comes back with `isError: true` and the text `HasData API error: 401 Unauthorized`. Watch for that string, because nothing earlier in the flow reports the problem.

**A missing key fails the call and leaves the listing working.** Tools, prompts and resources are listed without credentials. A tool call without a key is the one that fails at the HTTP level. It answers 401 with the text `Authorization is required: connect with OAuth or send an x-api-key header`.

**An argument that breaks a tool's schema is rejected before it becomes a request.** A `sort` value outside the list, or a parameter the tool does not define, comes back with `isError: true` and the text `MCP error -32602: Input validation error`, naming the offending field. Nothing is fetched and nothing is charged.

**A missing or malformed identifier returns 422.** The product, category and store tools each need an id or a `url`, and the schema marks neither as required, so the API enforces the rule. Sending neither, or a `nextPageToken` on its own, returns `HasData API error: 422 Unprocessable Entity` with a `requiredIfNotExists` error naming both fields. An id in the wrong format and a `url` that is not on `shop.tiktok.com` return the same 422 with a `regex` error naming the field.

**A lookup that finds nothing still succeeds and is billed.** A product that TikTok Shop does not sell in the US comes back with `requestMetadata.status` set to `ok`, no `product` key and an `error` string in its place. A category id that does not exist answers the same way. Each costs the usual 10 credits. Check that the key you need is present before reading from it.

**A seller id that matches no store fails the call.** The result has `isError: true`, carries no `store` key and is not billed. Take seller ids from a product's `shop.id` or a listing's `seller.id`.

Results that carry data also carry a `requestMetadata.id` worth quoting in support.

## Pricing, free tier and limits

Every TikTok Shop tool costs **10 credits per successful call**. Response size does not change the price. A product with thirty SKUs costs the same as the last page of a store with one product on it.

The free tier is **1,000 credits every month with no card**, which is 100 TikTok Shop calls. It renews every month, so a low-volume agent runs on the free tier indefinitely.

Paid plans start at **$49 a month billed annually** for 200,000 credits, which is 20,000 calls. Billed annually, the unit price falls from **$2.46 per 1,000 calls** on Startup to **$0.99** on Basic and **$0.69** on every Growth tier. Monthly billing costs more. Current figures live on the [pricing page](https://hasdata.com/prices?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp).

Your plan also sets how many requests run at once, 5 on Free and Startup, 15 on Basic and 50 to 500 on Growth. A call over the limit is refused with `429 Too Many Requests`, so cap parallel calls at your plan's limit in anything unattended.

Credits are deducted only for successful requests, so a call that returns an error status is not billed. A lookup that finds nothing counts as successful and is billed.

## Tool selection

The `apis` query parameter decides which tools your agent sees. Fewer tools means less context spent on tool definitions, and fewer chances for the model to reach for the wrong one.

```
?apis=tiktok_shop                            the four tools in this repo
?apis=tiktok_shop,tiktok                     add the six TikTok video and creator tools
?apis=tiktok_shop,amazon                     a marketplace bundle with Amazon
?apis=tiktok_shop_product,tiktok_shop_store  two tools only, product and store
```

The TikTok video and creator tools have their own repository, [HasData/tiktok-mcp](https://github.com/HasData/tiktok-mcp).

The parameter takes provider names like `tiktok_shop` and individual API names like `tiktok_shop_search`. Misspelled names are ignored. If every name is wrong the request fails with 400, and the body lists the names it did not recognise and the valid provider names. Drop the parameter and the same endpoint exposes every HasData tool.

## How it compares

The official TikTok Shop API is built for running a shop. Its [developer guide](https://partner.tiktokshop.com/docv2/page/tts-developer-guide) describes programmatic access to products, orders, fulfillment, finance and affiliate data for application and service integrators. A seller developer reaches the data of their own shop only, and an app developer reaches the data of sellers who authorized the app. [Onboarding](https://partner.tiktokshop.com/docv2/page/developer-onboarding) takes a Partner Center account, a developer registration and, for US and UK partners, a compliance and legal review that TikTok says can take three or more weeks.

TikTok's [Research Tools](https://developers.tiktok.com/products/research-api/) are another official route to shop data. They list EU-based TikTok Shops among the available data and are open by application to academic and not-for-profit researchers working on a non-commercial basis.

| | TikTok Shop API | This server |
| :--- | :--- | :--- |
| Built for | Managing a shop, with products, orders, fulfillment, finance and affiliate data | Reading public US listings, categories and storefronts |
| Whose data | Your own shop, or the shops of sellers who authorized your app | Any public product, category or store |
| Access | Partner Center account, developer registration, and a compliance and legal review for US and UK partners | One key and one URL |
| Auth | Authorization by the seller, then an access token | An `x-api-key` header |
| Writes | Yes, within the [scopes](https://partner.tiktokshop.com/docv2/page/access-scope) the seller authorized, such as editing products and managing orders | None, read-only |

This server does not place orders, return seller-side data such as orders, payouts or promotions, cover markets outside the US, or return the full review history. The product tool returns the first reviews on the page. It reads public TikTok Shop US pages.

## FAQ

### Is this an official TikTok server?

No. HasData builds and maintains it, and HasData is an independent service that is not affiliated with TikTok Shop. TikTok's own tooling for AI coding agents is the [TTS Open Toolkit](https://partner.tiktokshop.com/docv2/page/6kiauzd6), skills and a CLI for developers who build on the TikTok Shop API with a Partner Center account. This server reads public listings and needs no TikTok account of any kind.

### What is a TikTok Shop MCP server?

A server that exposes TikTok Shop data as tools an AI client can call. The client sends a tool call over the Model Context Protocol, the server fetches the data and returns structured JSON, and the model works with the result and never sees a page of HTML. This one exposes four tools and runs remotely. A client that speaks HTTP connects to the URL and starts no local process. A stdio-only client runs the launcher, a local proxy that forwards each call.

### Do I need a TikTok seller account or a developer app?

No. The only credential is your HasData key. There is no Partner Center registration and no seller authorization, because the tools read public TikTok Shop pages.

### Which countries does it cover?

The United States only. Prices come back in US dollars, and a product that TikTok Shop does not sell in the US returns an `error` string in place of the product.

### Do I need to host or run anything?

No. This is a remote MCP server on streamable HTTP, with no server to install, host or restart. A stdio-only client runs the launcher from npm or PyPI, which only forwards requests.

### Is the data live or cached?

Live. Each call fetches at request time and carries its own `requestMetadata.id`. Prices, stock and sold counts follow the page, so they move as the page moves.

### Can I track price and stock for one variant?

Yes. Every entry in `product.skus` has its own `id`, `options`, `extractedPrice` and `stock`. Match variants across calls by SKU `id`, and read the `options` to know which size, pack or colour it is.

### Does the product tool return every review?

No. `reviews` holds the first reviews shown on the product page. `product.reviewsCount` gives the total and `product.ratingBreakdown` the count at each star.

### How do I page through a search, a category or a store?

Pass `pagination.nextPageToken` back as `nextPageToken` and keep the other arguments unchanged. Stop when the response carries no token or returns the one you just sent. Every page is one call and 10 credits.

### Can I use this together with other HasData APIs?

Yes. The `apis` parameter takes a list, and `?apis=tiktok_shop,tiktok` gives your agent the four TikTok Shop tools plus the six TikTok video and creator tools. [Drop the parameter](#tool-selection) and you get everything.

### Compliance and personal data

HasData accesses publicly available data only. A platform's terms may restrict automated access, and you are responsible for your own compliance. Reviews carry the review text and, on most of them, a masked reviewer name. Where the data you collect includes personal information, make sure you have a lawful basis for it under GDPR, CCPA or the equivalent rules in your jurisdiction.

## HasData links

| | |
| :--- | :--- |
| Product page and request builder | [TikTok Shop Scraper API](https://hasdata.com/apis/tiktok-shop-api?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp) |
| Server documentation | [MCP server docs](https://docs.hasdata.com/mcp-server?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp) |
| Every HasData tool in one server | [HasData/hasdata-mcp](https://github.com/HasData/hasdata-mcp) |
| TikTok videos, creators and comments | [HasData/tiktok-mcp](https://github.com/HasData/tiktok-mcp) |
| Client walkthroughs | [MCP clients and integrations](https://hasdata.com/integrations/mcp?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp) |
| Everything else we scrape | [All HasData scraping APIs](https://hasdata.com/apis/?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp) |
| Plans and credit costs | [Plans and credit costs](https://hasdata.com/prices?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp) |
| Keys and usage | [HasData dashboard](https://app.hasdata.com?utm_source=github&utm_medium=syndication&utm_campaign=tiktok-shop-mcp) |
| Node launcher on npm | [@hasdata/tiktok-shop-mcp](https://www.npmjs.com/package/@hasdata/tiktok-shop-mcp) |
| Python launcher on PyPI | [hasdata-tiktok-shop-mcp](https://pypi.org/project/hasdata-tiktok-shop-mcp/) |

## Development

This repository is configuration and documentation for a remote server. There is no build step and nothing to containerize.

The tests in `test/` assert the tool contract, the part defined on the server that can change without a commit here. They check that `?apis=tiktok_shop` returns exactly four tools, that no name changed, that the search tool still requires `q` and the other three still require nothing, that this README states the right number of resources and names their parameters, and that the key in use is accepted. That last check calls a tool for real and costs 10 credits.

```bash
# macOS and Linux
HASDATA_API_KEY=YOUR_HASDATA_API_KEY npm test

# Windows PowerShell
$env:HASDATA_API_KEY="YOUR_HASDATA_API_KEY"; npm test
```

The same suite runs in CI on every push to `main`, on every pull request and once a week on a schedule, because the upstream tool list can change without anyone touching this repository. A failure means the tool list moved or the key stopped working, and the assertion message says which.

## Contributing

A tool table or a response sample that does not match reality is worth an issue, because those are the parts that drift. Include the call you made and the response you got. Pull requests from forks run the suite without a key, and the live checks skip instead of going red.

## License

MIT. See [LICENSE](LICENSE).
