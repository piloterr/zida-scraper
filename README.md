<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=zida-scraper"><img src="images/banner.png" alt="4zida Scraper API by Piloterr – scrape 4zida data as JSON" width="100%"></a>
</p>

# 4zida Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=zida-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr 4zida Scraper API** lets you extract public data from 4zida as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **4zida Property API** — Read one 4zida.rs apartment listing: price, price per m², location, area, rooms, floor, heating, description, photos and seller.
- **4zida Search API** — Search apartments on 4zida.rs by location keyword or listing URL: price, price per m², area, rooms, floor and photo for the Serbian market.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [4zida Property API](#4zida-property-api) | `/v2/zida/property` | 100 | Read one 4zida.rs apartment listing |
| [4zida Search API](#4zida-search-api) | `/v2/zida/search` | 100 | Search apartments on 4zida.rs by location keyword or listing URL |

## Table of contents

- [How it works](#how-it-works)
- [4zida Property API](#4zida-property-api)
- [4zida Search API](#4zida-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=zida-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## 4zida Property API

Read one 4zida.rs apartment listing: price, price per m², location, area, rooms, floor, heating, description, photos and seller.

`GET | POST https://api.piloterr.com/v2/zida/property` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of one apartment listing on 4zida.rs. A search page URL is rejected. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/zida/property",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.4zida.rs/prodaja-stanova/karaburma-palilula-opstina-beograd/jednosoban-stan/6b20232e26a5a1bb260cb655",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type R4ZidaProperty = {
  id?: string;
  url?: string;
  name?: string;
  floor?: string;
  image?: string;
  price?: number;
  rooms?: number;
  images?: string[];
  address?: string;
  heating?: string;
  area_sqm?: number;
  latitude?: number;
  location?: string;
  bathrooms?: number;
  condition?: string;
  longitude?: number;
  registered?: boolean;
  updated_at?: string;
  description?: string;
  seller_name?: string;
  seller_type?: string;
  total_floors?: number;
  price_display?: string;
  price_per_sqm?: number;
  property_type?: string;
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.4zida.rs/prodaja-stanova/karaburma-palilula-opstina-beograd/jednosoban-stan/6b20232e26a5a1bb260cb655",
});

const response = await fetch(`https://api.piloterr.com/v2/zida/property?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as R4ZidaProperty;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/zida/property
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.4zida.rs/prodaja-stanova/karaburma-palilula-opstina-beograd/jednosoban-stan/6b20232e26a5a1bb260cb655"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "6b20232e26a5a1bb260cb655",
  "url": "https://www.4zida.rs/prodaja-stanova/karaburma-palilula-opstina-beograd/jednosoban-stan/6b20232e26a5a1bb260cb655",
  "name": "Jednosoban stan na prodaju, Pabla Nerude, 139.000€, 45m²",
  "floor": "1",
  "image": "https://resizer2.4zida.rs/IPd_-ZlFFYndX9VUjus-Y8ys4bug6kfyTueZKv3dDQE/rs:fit:1920:1080:0/bG9jYWw6Ly8vNmIyMDIzMmUyNmE1YTFiYjI2MGNiNjU1L2Ni…",
  "price": 139000,
  "rooms": 1,
  "images": [
    "https://resizer2.4zida.rs/IPd_-ZlFFYndX9VUjus-Y8ys4bug6kfyTueZKv3dDQE/rs:fit:1920:1080:0/bG9jYWw6Ly8vNmIyMDIzMmUyNmE1YTFiYjI2MGNiNjU1L2Ni…",
    "https://resizer2.4zida.rs/TB2GSinES-zssONr2eqGoX6gDYDzEfWN3Km2VGX-JDQ/rs:fit:1920:1080:0/bG9jYWw6Ly8vNmIyMDIzMmUyNmE1YTFiYjI2MGNiNjU1L2Ew…"
  ],
  "address": "Pabla Nerude",
  "heating": "storageHeater",
  "area_sqm": 45,
  "latitude": 44.809008,
  "location": "Karaburma, Palilula opština, Beograd",
  "bathrooms": null,
  "condition": "repaired",
  "longitude": 20.5212868,
  "registered": true,
  "updated_at": "2026-12-26",
  "description": "Prodajemo kompletno renoviran stan, adaptibilan na vise nacina, zbog prostrane, zastakljene terase. Stan je uknjižen na 33m2, i ima teras…",
  "seller_name": "example",
  "seller_type": "Agencija",
  "total_floors": 5,
  "price_display": "139.000 €",
  "price_per_sqm": 3088.888888888889,
  "property_type": "Jednosoban stan"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | 24-character hexadecimal id of the listing, the same one that ends its URL. |
| `url` | string | Full URL of the listing page on 4zida.rs. |
| `name` | string | Listing title |
| `floor` | string | Floor of the apartment |
| `image` | string | First photo URL |
| `price` | integer | Asking price |
| `rooms` | integer | Number of rooms, halves included |
| `images` | string[] | All photo URLs of the listing in page order; image is the first of them. |
| `address` | string | Street of the flat as published by the seller, null when the listing gives none. |
| `heating` | string | Heating type |
| `area_sqm` | integer | Area in square metres |
| `latitude` | number | Latitude of the flat in decimal degrees. |
| `location` | string | Neighbourhood, municipality and city |
| `bathrooms` | number | Number of bathrooms |
| `condition` | string | Condition of the apartment |
| `longitude` | number | Longitude of the flat in decimal degrees. |
| `registered` | boolean | Whether the property is registered |
| `updated_at` | string | Last update date |
| `description` | string | Seller's description |
| `seller_name` | string | Agency or advertiser name |
| `seller_type` | string | Set to Agencija for an agency |
| `total_floors` | integer | Floors in the building |
| `price_display` | string | Price as text |
| `price_per_sqm` | number | Price per square metre |
| `property_type` | string | Property type in Serbian |

## 4zida Search API

Search apartments on 4zida.rs by location keyword or listing URL: price, price per m², area, rooms, floor and photo for the Serbian market.

`GET | POST https://api.piloterr.com/v2/zida/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A location keyword, searched among apartments for sale, or a 4zida listing URL, read with its filters and page number. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/zida/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "novi sad",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type R4ZidaSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    floor?: string;
    image?: string;
    price?: number;
    rooms?: number;
    area_sqm?: number;
    features?: unknown[];
    location?: string;
    furnished?: unknown;
    updated_at?: string;
    image_count?: number;
    seller_type?: string;
    registration?: string;
    price_display?: string;
    price_per_sqm?: number;
    credit_eligible?: boolean;
    price_per_sqm_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "novi sad",
});

const response = await fetch(`https://api.piloterr.com/v2/zida/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as R4ZidaSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/zida/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "novi sad"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "6abbfdf44acd121e3a07d1d9",
      "url": "https://www.4zida.rs/prodaja-stanova/nova-detelinara-detelinara-gradske-lokacije-novi-sad/dvosoban-stan/6abbfdf44acd121e3a07d1d9",
      "name": "Nova Detelinara",
      "floor": "4. sprat",
      "image": "https://resizer2.4zida.rs/yx9Um4uTVec3NIZ_-c0InLkq3ANk2uJw6ruhK-txCEU/rs:fill:420:0:0/bG9jYWw6Ly8vNmFiYmZkZjQ0YWNkMTIxZTNhMDdkMWQ5L2IxNjY…",
      "price": 142000,
      "rooms": 2,
      "area_sqm": 55,
      "features": [],
      "location": "Detelinara, Gradske lokacije, Novi Sad",
      "furnished": null,
      "updated_at": "2026-12-28",
      "image_count": 11,
      "seller_type": "Agencija",
      "registration": "Uknjiženo",
      "price_display": "142.000 €",
      "price_per_sqm": 2582,
      "credit_eligible": false,
      "price_per_sqm_display": "2.582 €/m²"
    },
    {
      "id": "6b2bd814d0926beccf07f210",
      "url": "https://www.4zida.rs/prodaja-stanova/salajka-gradske-lokacije-novi-sad/jednoiposoban-stan/6b2bd814d0926beccf07f210",
      "name": "Salajka",
      "floor": "2/3 sprata",
      "image": "https://resizer2.4zida.rs/nzNJ_KbKadAimIpyH-2E77KFdCWqFAcFXRbvSBefNzU/rs:fill:420:0:0/bG9jYWw6Ly8vNmIyYmQ4MTRkMDkyNmJlY2NmMDdmMjEwLzI2YmN…",
      "price": 100000,
      "rooms": 1.5,
      "area_sqm": 33,
      "features": [],
      "location": "Gradske lokacije, Novi Sad",
      "furnished": null,
      "updated_at": "2026-12-28",
      "image_count": 8,
      "seller_type": "Agencija",
      "registration": "Uknjiženo",
      "price_display": "100.000 €",
      "price_per_sqm": 3030,
      "credit_eligible": false,
      "price_per_sqm_display": "3.030 €/m²"
    }
  ],
  "pagination": {
    "next": "https://www.4zida.rs/prodaja-stanova/novi-sad?strana=2",
    "page": 1,
    "per_page": 20,
    "total_pages": 657,
    "total_results": 13133
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Apartments on the page: id, name, url, price, price_display, price_per_sqm, price_per_sqm_display, location, area_sqm, rooms, floor, registration, furnished, se |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].floor` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].rooms` | integer |  |
| `results[].area_sqm` | integer |  |
| `results[].features` | any[] |  |
| `results[].location` | string |  |
| `results[].furnished` | null |  |
| `results[].updated_at` | string |  |
| `results[].image_count` | integer |  |
| `results[].seller_type` | string |  |
| `results[].registration` | string |  |
| `results[].price_display` | string |  |
| `results[].price_per_sqm` | integer |  |
| `results[].credit_eligible` | boolean |  |
| `results[].price_per_sqm_display` | string |  |
| `pagination` | object | Current page, apartments per page, total results, total pages and URL of the next page. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Property | Search |
|---|---|---|
| cURL (Bash) | [`property`](examples/curl/property.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`property`](examples/php/property.php) | [`search`](examples/php/search.php) |
| C# | [`property`](examples/csharp/Property.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`property`](examples/go/property.go) | [`search`](examples/go/search.go) |
| Java | [`property`](examples/java/PropertyExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`property`](examples/ruby/property.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`property`](examples/nodejs/property.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — 4zida plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=zida-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape 4zida?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/zida/property` **100**, `/v2/zida/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=zida-scraper) for plans.

### What data does the 4zida API return?

Each endpoint returns structured JSON: **4zida Property** — `id`, `url`, `name`, `floor`, `image`, `price`; **4zida Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].floor`, `results[].image`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=zida-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=zida-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=zida-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=zida-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>4zida is a trademark of its respective owner. This repository is not affiliated with or endorsed by 4zida. Examples are released under the MIT license.</sub>
