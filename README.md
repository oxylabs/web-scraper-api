# Web Scraper API
[![web-scraper-api](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/145-and-157-web-scraper-api.png)](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

## Table of contents

- [What is Web Scraper API?](#what-is-web-scraper-api)
- [Key Features](#key-features)
  - [All-in-One Web Data Collection](#all-in-one-web-data-collection)
  - [Dedicated Scrapers and Parsers](#dedicated-scrapers-and-parsers)
  - [JavaScript Rendering and Browser Instructions](#javascript-rendering-and-browser-instructions)
  - [Geolocation and Localization](#geolocation-and-localization)
  - [Custom Parser](#custom-parser)
  - [Scheduler](#scheduler)
  - [OxyCopilot](#oxycopilot)
- [How Does Web Scraper API Work?](#how-does-web-scraper-api-work)
  - [Integration Methods](#integration-methods)
  - [Request Example](#request-example)
- [Supported Targets](#supported-targets)
- [Web Scraper API vs. Web Unblocker vs. Agent Browser](#web-scraper-api-vs-web-unblocker-vs-agent-browser)
  - [When to Choose Each](#when-to-choose-each)
- [Practical use cases](#practical-use-cases)
- [Output Formats and Delivery](#output-formats-and-delivery)
- [Rate Limits and Batch Requests](#rate-limits-and-batch-requests)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) instead.

Welcome to the official repository overview for Oxylabs' [Web Scraper API](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877). This guide is a developer-focused, technical reference covering what Web Scraper API is, how it works, its key features, supported targets, and when it fits your web scraping pipeline. It also serves as the central hub linking to all Web Scraper API-related repositories, code examples, and integrations.

## What is Web Scraper API?

Web Scraper API is an all-in-one web data collection solution designed for extracting real-time data at scale from any public website. It combines proxies, request handling, crawling, and parsing into a single API, so you don't have to manage separate tools or maintain scraping infrastructure yourself.

The product covers every stage of web scraping – from sending requests and handling interferences with IPs and CAPTCHAs, to rendering JavaScript, parsing the response, and delivering the result to your preferred storage. You send a single API request specifying a target URL or query, and Web Scraper API returns either raw HTML or structured JSON ready for use.

Web Scraper API is built to meet enterprise standards, including SOC 2 Type II compliance, and runs on fast-adapting infrastructure maintained by Oxylabs' in-house engineering team. This makes it suitable for high-volume, production-grade data extraction across search engines, e-commerce marketplaces, travel platforms, real estate sites, and generic web pages.


## Key Features

Web Scraper API is designed around three core capabilities: reliable access request handling, accurate structured data extraction, and flexible automation for custom workflows.

### All-in-One Web Data Collection

Web Scraper API consolidates the entire scraping stack – proxy rotation, automated access management, CAPTCHA handling, JavaScript rendering, parsing, and delivery – behind a single API endpoint. There is no need to combine separate proxy providers, uninterrupted access layers, agent browser setups, and parsers. One request returns the data.

The built-in proxy rotator uses Oxylabs' ethically sourced proxy network, and IP interruptions plus CAPTCHA challenges are handled automatically as part of the request lifecycle.

### Dedicated Scrapers and Parsers

In addition to a `universal` source that works with any public website, Web Scraper API ships with dedicated sources tuned for popular targets. These return ready-to-use structured JSON without you having to write or maintain parsing logic.

Dedicated sources include search engines (Google Search, Google Ads, Google Trends, Google Lens, Google Scholar, Bing), AI platforms (ChatGPT, Google AI Mode), and major e-commerce marketplaces (Amazon, Walmart, eBay, Etsy, Best Buy, Target, Costco, AliExpress, Alibaba, Lazada, Flipkart, MercadoLibre, and many more). See the full list under our [Supported Targets](https://developers.oxylabs.io/api-targets?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877).

For our targets, you can pass either a full URL or parametrized inputs like a search query, product ID, or video ID, or set `"parse": true` to receive structured JSON instead of HTML.

### JavaScript Rendering and Browser Instructions

For dynamic, JavaScript-heavy pages, Web Scraper API supports JavaScript rendering through its Custom Browser feature. Set the `render` parameter to `html` to retrieve the rendered HTML, or to `png` to receive a Base64-encoded screenshot.

When pages require user-like interaction – clicks, form input, scrolling, or waiting for elements to load – you can pass a list of [browser instructions](https://developers.oxylabs.io/products/web-scraper-api/features/js-rendering-and-browser-control?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877#browser-instructions) in the `browser_instructions` parameter. 
Example: input `"pizza boxes"` into an eBay search field, click the submit button, then wait for results.

```json
{
  "source": "universal",
  "url": "https://www.ebay.com/",
  "render": "html",
  "browser_instructions": [
    { "type": "input", "value": "pizza boxes", "selector": { "type": "xpath", "value": "//input[@class='gh-tb ui-autocomplete-input']" } },
    { "type": "click", "selector": { "type": "xpath", "value": "//input[@type='submit']" } },
    { "type": "wait", "wait_time_s": 5 }
  ]
}
```

Browser instructions can be generated and tested without manual coding through the Web Scraper API Playground in the Oxylabs dashboard.

### Geolocation and Localization

The `geo_location` parameter lets you choose the proxy server location, returning data as if you were browsing from that country, state, or city. Its exact behavior differs by source category:

- For [SERP sources](https://developers.oxylabs.io/products/web-scraper-api/features/localization/serp-localization?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877), `geo_location` adjusts the search results page to reflect what users in that location would see.
- For [E-commerce sources](https://developers.oxylabs.io/products/web-scraper-api/features/localization/e-commerce-localization?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877), specific values are required by certain marketplaces – check the per-target documentation.

Additional `domain`, `locale`, and `results_language` parameters customize the top-level domain, interface language, and result language for region-specific extraction.

### Custom Parser

Custom Parser is a free feature that lets you define your own parsing logic on top of a raw scraping result, returning only the fields you care about in a structured format. It is configurable through the API or the dashboard, and Parser Presets let you save, manage, and reuse parsing configurations across jobs.

See the [Custom Parser](https://developers.oxylabs.io/products/web-scraper-api/features/custom-parser?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) and [Parser Presets](https://developers.oxylabs.io/products/web-scraper-api/features/custom-parser/parser-presets?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) documentation for details.

### Scheduler

Scheduler is a complimentary feature that lets you automate recurring scraping jobs. Instead of issuing identical requests on a timer from your side, you submit a schedule once – with a cron expression, target parameters, an optional end time, and optional callback or cloud storage URLs – and Web Scraper API runs the jobs on the defined cadence.

Example payload running every hour until a specified end date:

```json
{
  "cron": "0 * * * *",
  "items": [
    {
      "source": "universal",
      "url": "https://example.com",
      "parse": true,
      "render": "html"
    }
  ],
  "end_time": "2026-12-01 00:00:00"
}
```

`POST` to `https://data.oxylabs.io/v1/schedules`. See the [Scheduler](https://developers.oxylabs.io/products/web-scraper-api/features/scheduler?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) documentation for the full parameter list.

### OxyCopilot

[OxyCopilot](https://developers.oxylabs.io/products/web-scraper-api/web-scraper-api-playground/oxycopilot?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) is an AI-powered assistant inside the Scraper API Playground that generates scraping requests and parsing instructions from plain-English prompts. Describe the page you want to scrape and the fields you need, and OxyCopilot produces a ready-to-use API request along with a parsing template, including for nested or listed data. It is intended to reduce setup time for new targets and adapt quickly to layout changes.

## How Does Web Scraper API Work?

You send an authenticated HTTP request specifying what to scrape (URL or query), which source to use, and any optional parameters (geolocation, rendering, parsing, callback, storage). Web Scraper API handles proxy rotation, retries, automated request management, JavaScript rendering, and parsing as part of the request lifecycle, then returns the result either synchronously or via callback/storage.

### Integration Methods

Web Scraper API offers three integration methods, chosen per request:

| Method | Type | Endpoint | When to use it |
| --- | --- | --- | --- |
| [Realtime](https://developers.oxylabs.io/products/web-scraper-api/integration-methods/realtime?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) | Synchronous | `https://realtime.oxylabs.io/v1/queries` | One-off requests where you want results in the same connection. |
| [Push-Pull](https://developers.oxylabs.io/products/web-scraper-api/integration-methods/push-pull?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) | Asynchronous | `https://data.oxylabs.io/v1/queries` | Large workloads. Recommended for high volumes. Results remain available for at least 24 hours. |
| [Proxy Endpoint](https://developers.oxylabs.io/products/web-scraper-api/integration-methods/proxy-endpoint?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) | Synchronous | `https://realtime.oxylabs.io:60000` | URL-based scraping when you want to use Web Scraper API as a regular HTTPS proxy. Only accepts a limited set of additional parameters. |

Push-Pull supports [batch requests](https://developers.oxylabs.io/products/web-scraper-api/integration-methods/push-pull?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) – up to 5,000 `query` or `url` values in one POST to `https://data.oxylabs.io/v1/queries/batch`. Each entry is treated as a separate job and can be returned via callback or written directly to AWS S3 or Google Cloud Storage. Realtime and Proxy Endpoint do not support batch.

Authentication for all methods is HTTP Basic Auth with your dashboard `USERNAME` and `PASSWORD`.

### Request Example

Realtime request against the `universal` source:

```bash
curl 'https://realtime.oxylabs.io/v1/queries' \
  --user "USERNAME:PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{
    "source": "universal",
    "url": "https://sandbox.oxylabs.io/",
    "geo_location": "United States"
  }'
```

Realtime request against a dedicated source returning parsed JSON:

```bash
curl 'https://realtime.oxylabs.io/v1/queries' \
  --user "USERNAME:PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{
    "source": "amazon_product",
    "query": "B07FZ8S74R",
    "geo_location": "90210",
    "parse": true
  }'
```

Push-Pull request with delivery to S3:

```bash
curl 'https://data.oxylabs.io/v1/queries' \
  --user "USERNAME:PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{
    "source": "google_search",
    "query": "adidas",
    "geo_location": "California,United States",
    "parse": true,
    "callback_url": "https://your.callback.url",
    "storage_type": "s3",
    "storage_url": "s3://your.storage.bucket.url"
  }'
```

Each response includes a `job_id` (also returned in the `x-oxylabs-job-id` header), which is the identifier used for troubleshooting and result retrieval.

## Supported Targets

Web Scraper API ships with dedicated `source` values for many high-priority targets, plus a `universal` source that works against any public website. Dedicated sources accept either URLs or parametrized inputs (queries, product IDs, video IDs), and most support structured JSON output via `"parse": true`.

Categories with dedicated sources include:

- **Search engines:** Google, Bing.
- **AI platforms:** ChatGPT.
- **Video and social:** YouTube (search, video metadata, transcripts, subtitles, channel, download), TikTok Shop.
- **Global e-commerce:** Amazon, Walmart, eBay, Etsy, Best Buy, Target, Costco, Kroger, Menards, Petco, Grainger, etc.
- **International marketplaces:** Alibaba, AliExpress, Allegro, Idealo, Taobao, MediaMarkt, Rakuten, Tokopedia, Flipkart, MercadoLibre, etc.
- **Travel and real estate:** Airbnb, Zillow.
- **Anything else:** the `universal` source, for any public URL.

The full, up-to-date list of sources and their parametrized inputs is in the official [documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877).

## Web Scraper API vs. Web Unblocker vs. Agent Browser

Oxylabs offers three scraping products, each suited to a different level of control and complexity. Choose based on what you actually need from the response and how much of the scraping pipeline you want to own.

| Feature | Web Scraper API | Web Unblocker | Agent Browser |
| --- | --- | --- | --- |
| **Main purpose** | All-in-one data collection: send a request, get structured results | Proxy-style access to raw web content with automatic access | Full remote browser automation for the toughest targets |
| **Request input** | URL or query + source + optional parameters | URL via proxy connection (with optional headers) | Automation script (Puppeteer / Playwright / CDP) |
| **Output** | Raw HTML or structured JSON, Screenshot image, and Markdown | Full HTML | HTML, screenshots, network logs, anything your script extracts |
| **JavaScript rendering** | Yes, via `render` parameter | Yes | Yes (native – runs JS as a real browser) |
| **Parsing built-in** | Yes (dedicated parsers + Custom Parser) | No | No |
| **CAPTCHA handling** | Automatic | Automatic | Automatic + manual trigger support |
| **Ease of use** | Easiest – minimal code, focus on results | Intermediate – you handle HTML yourself | Advanced – you write full automation scripts |
| **Billing** | Per successful result | Per successful request traffic | Per traffic (GB) used |

### When to Choose Each

- [Web Scraper API](https://oxylabs.io/products/scraper-api/web?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) – you want ready-to-use data with a single API call. Best for e-commerce, SERP scraping, AI training data collection, and any workflow where you'd otherwise build your own proxy + uninterrupted access + parser stack.
- [Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) – you have an existing scraping pipeline and need a drop-in proxy replacement that handles anti-bot challenges automatically. You keep control of parsing.
- [Agent Browser](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) – you need full browser control for JavaScript-heavy SPAs, multi-step interactions, login flows, AI-driven web automation, or workflows that require visual rendering and stateful sessions.

For Oxylabs' AI-tuned search retrieval product (different category – LLM-grade search results rather than scraping), check out [Fast Search API](https://oxylabs.io/products/scraper-api/fast-search?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877).

## Practical use cases

Web Scraper API is the right choice when your goal is reliable, structured data from public websites at scale, without owning the scraping infrastructure. Common scenarios include:

| Use case | What you get |
| --- | --- |
| E-commerce intelligence | Pricing, stock, product details and reviews across marketplaces |
| SEO and LLM monitoring | SERP and AI-platform results, for ranking and brand-visibility tracking |
| AI training data | Structured datasets from many sources, for training and fine-tuning models |
| Real estate analytics | Listings, prices and location data for trend analysis and valuation |
| Travel insights | Flight prices, hotel availability and reviews for competitive analysis |
| Generic web extraction | Any public page through the `universal` source, rendered and parsed |

If your task requires real browser interaction (multi-step clicks, form fills, login state across pages), Agent Browser is usually the better fit. If you just need a proxy layer that gives access to targets for an existing pipeline, use Web Unblocker.

## Output Formats and Delivery

Web Scraper API can return:

- **Raw HTML** – the default when `parse` is not set.
- **Structured JSON** – when `"parse": true` is used with a [dedicated parser](https://developers.oxylabs.io/products/web-scraper-api/features/result-processing-and-storage/dedicated-parsers?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) or with [Custom Parser](https://developers.oxylabs.io/products/web-scraper-api/features/custom-parser?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877).
- **Rendered HTML** – set `"render": "html"` for JavaScript-rendered pages.
- **Screenshots** – set `"render": "png"` to receive a Base64-encoded screenshot. For image downloading workflows, see the [Download Images](https://developers.oxylabs.io/products/web-scraper-api/features/result-processing-and-storage/output-types/download-images?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) documentation.
- **Markdown** – set `"markdown": true` in your request payload. By default, this parameter is set to `false`. See the [Markdown Output](https://developers.oxylabs.io/products/web-scraper-api/features/result-processing-and-storage/output-types/markdown-output?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) documentation for more details.

Results can be delivered:

- **Synchronously** in the Realtime response body.
- **Via callback URL (Push-Pull)** – Oxylabs sends a JSON payload to your server on job completion.
- **Directly to cloud storage** – AWS S3 or Google Cloud Storage, by setting `storage_type` and `storage_url`.

Push-Pull job results are available for at least 24 hours after completion.

## Rate Limits and Batch Requests

Job-submission rate limits depend on your subscription plan. We have multiple regular and enterprise plans available, starting from Micro, Starter, Advanced, to Venture, Business, Corporate, and even Custom+ plans for you to choose based on your necessity. See the [Rate Limits](https://developers.oxylabs.io/products/web-scraper-api/usage-and-billing/rate-limits?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) documentation for current values.

For high-volume workloads, Push-Pull's [batch endpoint](https://developers.oxylabs.io/products/web-scraper-api/integration-methods/push-pull?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) accepts up to 5,000 `query` or `url` values per request. All other parameters in a batch are singular and apply to every job in the batch.

Some additional product limits worth knowing:

- The `query` parameter for `google_search` is limited to 2048 characters (multi-byte characters count as 1).
- A small list of domains is internally interrupted and not accessible via Web Scraper API. If a request to one of these returns with no reliable access, contact support – exceptions are reviewed case by case.

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Is Web Scraper API still available?

It is available to existing customers. The documentation now lists it as *Web Scraper API (Classic)*, and new projects should start on [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877), which this page links to throughout.

### What is the difference between Web Scraper API, Web Unblocker and Agent Browser?

Web Scraper API returns data from a target, Web Unblocker is a proxy layer in front of your own pipeline, and Agent Browser drives a real browser for multi-step interaction. The [comparison](#web-scraper-api-vs-web-unblocker-vs-agent-browser) section sets out when each one fits.

### How are results delivered?

Synchronously in the Realtime response, by callback to your server with Push-Pull, or straight into AWS S3 or Google Cloud Storage. [Output Formats and Delivery](#output-formats-and-delivery) covers each route.

### Can I get structured data instead of HTML?

Yes. Set `"parse": true` to use a dedicated parser for supported targets, or define your own extraction with Custom Parser. Markdown and screenshots are available from the same request.

### How many jobs can one request carry?

The Push-Pull batch endpoint accepts up to 5,000 `query` or `url` values per request. All other parameters in a batch apply to every job in it; see [Rate Limits and Batch Requests](#rate-limits-and-batch-requests).

## Learn more

For detailed configuration, advanced usage, and code examples in multiple languages, check the official documentation:

- [Get started with Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877) — the current product for new projects
- [Web Scraper API documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877)
- [Integration methods](https://developers.oxylabs.io/products/web-scraper-api/integration-methods?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraper-api&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
