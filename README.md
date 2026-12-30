<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=gsaelibrary-scraper"><img src="images/banner.png" alt="GSA eLibrary Scraper API by Piloterr – scrape GSA eLibrary data as JSON" width="100%"></a>
</p>

# GSA eLibrary Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=gsaelibrary-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr GSA eLibrary Scraper API** lets you extract public data from GSA eLibrary as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **GSA eLibrary Contract API** — Get a GSA eLibrary contractor record from its URL: contract number, address, contacts, SAM UEI, schedule, SINs and option period end date.
- **GSA eLibrary Search API** — Search GSA eLibrary, the US government catalog of federal contract vehicles, by keyword and get schedules, SINs and contractors with their links.

Use it for lead generation, CRM enrichment, market mapping, investment research or job market analytics.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [GSA eLibrary Contract API](#gsa-elibrary-contract-api) | `/v2/gsaelibrary/contract` | 100 | Get a GSA eLibrary contractor record from its URL |
| [GSA eLibrary Search API](#gsa-elibrary-search-api) | `/v2/gsaelibrary/search` | 100 | Search GSA eLibrary, the US government catalog of federal contract vehicles, by keyword and get schedules, SINs and contractors with their links. |

## Table of contents

- [How it works](#how-it-works)
- [GSA eLibrary Contract API](#gsa-elibrary-contract-api)
- [GSA eLibrary Search API](#gsa-elibrary-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=gsaelibrary-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## GSA eLibrary Contract API

Get a GSA eLibrary contractor record from its URL: contract number, address, contacts, SAM UEI, schedule, SINs and option period end date.

`GET | POST https://api.piloterr.com/v2/gsaelibrary/contract` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | The contractorInfo.do URL from a GSA eLibrary Search contract row. A bare contract number is accepted but can return 404, because GSA usually also needs the contractor name. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/gsaelibrary/contract",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.gsaelibrary.gsa.gov/ElibMain/contractorInfo.do?contractNumber=GS-00F-029DA&contractorName=DELOITTE+%26+TOUCHE+LLP&executeQuery=YES",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type GsaElibraryContract = {
  url?: string;
  epls?: string;
  email?: string;
  phone?: string;
  address?: string;
  sam_uei?: string;
  website?: string;
  terms_url?: unknown;
  categories?: {
    sin?: string;
    name?: string;
  }[];
  schedule_name?: string;
  socio_economic?: string;
  contract_number?: string;
  contractor_name?: string;
  schedule_number?: string;
  government_poc_name?: string;
  government_poc_email?: string;
  government_poc_phone?: string;
  current_option_period_end_date?: string;
};

const params = new URLSearchParams({
  "query": "https://www.gsaelibrary.gsa.gov/ElibMain/contractorInfo.do?contractNumber=GS-00F-029DA&contractorName=DELOITTE+%26+TOUCHE+LLP&executeQuery=YES",
});

const response = await fetch(`https://api.piloterr.com/v2/gsaelibrary/contract?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as GsaElibraryContract;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/gsaelibrary/contract
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.gsaelibrary.gsa.gov/ElibMain/contractorInfo.do?contractNumber=GS-00F-029DA&contractorName=DELOITTE+%26+TOUCHE+LLP&executeQuery=YES"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www.gsaelibrary.gsa.gov/ElibMain/contractorInfo.do?contractNumber=GS-00F-029DA&contractorName=DELOITTE+%26+TOUCHE+LLP&executeQuer…",
  "epls": "Contractor not found on the Excluded Parties List System",
  "email": "example",
  "phone": "example",
  "address": "1919 N LYNN ST, ARLINGTON, VA 22209-1742",
  "sam_uei": "F9KSDU7L9VP6",
  "website": "http://www.deloitte.com",
  "terms_url": null,
  "categories": [
    {
      "sin": "518210C",
      "name": "Cloud Computing and Cloud Related IT Professional Services"
    },
    {
      "sin": "541211",
      "name": "Auditing Services"
    }
  ],
  "schedule_name": "Multiple Award Schedule",
  "socio_economic": "Other Than Small Business",
  "contract_number": "GS-00F-029DA",
  "contractor_name": "DELOITTE & TOUCHE LLP",
  "schedule_number": "MAS",
  "government_poc_name": "Min Kim",
  "government_poc_email": "min.kim@gsa.gov",
  "government_poc_phone": "253-931-7305",
  "current_option_period_end_date": "Dec 3, 2030"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string | URL of the contractor page that was read. |
| `epls` | string | Result of the check against the Excluded Parties List System. |
| `email` | string | Contract email address of the company. |
| `phone` | string | Contract phone number, as written on the page. |
| `address` | string | Postal address of the company. |
| `sam_uei` | string | Unique Entity ID registered in SAM.gov. |
| `website` | string | Company website. |
| `terms_url` | null | Link to the contract terms when the page opens one, otherwise null. |
| `categories[]` | object[] | Awarded Special Item Numbers, each with sin and name. |
| `categories[].sin` | string |  |
| `categories[].name` | string |  |
| `schedule_name` | string | Name of the contract vehicle. |
| `socio_economic` | string | Business size and socio-economic categories, such as Small Business. |
| `contract_number` | string | Contract number; all of the company's numbers, separated by spaces, when it holds several. |
| `contractor_name` | string | Legal name of the company. |
| `schedule_number` | string | Code of the contract vehicle, such as MAS. |
| `government_poc_name` | string | Name of the GSA contracting contact. |
| `government_poc_email` | string | Email address of the GSA contact. |
| `government_poc_phone` | string | Phone number of the GSA contact. |
| `current_option_period_end_date` | string | End date of the current contract option period, such as Dec 3, 2030. |

## GSA eLibrary Search API

Search GSA eLibrary, the US government catalog of federal contract vehicles, by keyword and get schedules, SINs and contractors with their links.

`GET | POST https://api.piloterr.com/v2/gsaelibrary/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or a full search URL on gsaelibrary.gsa.gov that contains searchResults.do or searchText=. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/gsaelibrary/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "radar",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type GsaElibrarySearch = {
  results?: {
    sin?: unknown;
    url?: string;
    name?: string;
    category?: unknown;
    description?: string;
    result_type?: string;
    schedule_name?: string;
    contract_number?: unknown;
    schedule_number?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "radar",
});

const response = await fetch(`https://api.piloterr.com/v2/gsaelibrary/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as GsaElibrarySearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/gsaelibrary/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "radar"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "sin": null,
      "url": "https://www.gsaelibrary.gsa.gov/ElibMain/scheduleSummary.do?scheduleNumber=MAS",
      "name": "Multiple Award Schedule",
      "category": null,
      "description": "Available offerings include commercial goods and services organized by 12 Large Categories, corresponding Subcategories, and SINs.",
      "result_type": "schedule",
      "schedule_name": "Multiple Award Schedule",
      "contract_number": null,
      "schedule_number": "MAS"
    },
    {
      "sin": null,
      "url": "https://www.gsaelibrary.gsa.gov/ElibMain/contractorInfo.do?contractNumber=GS-07F-0239T&contractorName=US+RADAR+INC&executeQuery=YES",
      "name": "US RADAR INC",
      "category": "Contractors",
      "description": null,
      "result_type": "contract",
      "schedule_name": "Multiple Award Schedule",
      "contract_number": "GS-07F-0239T",
      "schedule_number": "MAS"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 63,
    "total_pages": 1,
    "total_results": 63
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | One entry per row: result_type (schedule, sin or contract), name, url, contract_number, schedule_number, schedule_name, sin, category and description. |
| `results[].sin` | null |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].category` | null |  |
| `results[].description` | string |  |
| `results[].result_type` | string |  |
| `results[].schedule_name` | string |  |
| `results[].contract_number` | null |  |
| `results[].schedule_number` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next. All results are on one page. |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Contract | Search |
|---|---|---|
| cURL (Bash) | [`contract`](examples/curl/contract.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`contract`](examples/php/contract.php) | [`search`](examples/php/search.php) |
| C# | [`contract`](examples/csharp/Contract.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`contract`](examples/go/contract.go) | [`search`](examples/go/search.go) |
| Java | [`contract`](examples/java/ContractExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`contract`](examples/ruby/contract.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`contract`](examples/nodejs/contract.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Lead generation** — Build target account lists from public company data.
- **CRM enrichment** — Keep firmographics, websites and descriptions up to date.
- **Market mapping** — Map competitors and segments across countries and industries.
- **Investment research** — Screen companies, funding and signals for deal flow.
- **Job market analytics** — Track hiring, roles and salaries where available.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — GSA eLibrary plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=gsaelibrary-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape GSA eLibrary?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/gsaelibrary/contract` **100**, `/v2/gsaelibrary/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=gsaelibrary-scraper) for plans.

### What data does the GSA eLibrary API return?

Each endpoint returns structured JSON: **GSA eLibrary Contract** — `url`, `epls`, `email`, `phone`, `address`, `sam_uei`; **GSA eLibrary Search** — `results[]`, `results[].sin`, `results[].url`, `results[].name`, `results[].category`, `results[].description`.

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

- [Capterra Scraper API](https://github.com/piloterr/capterra-scraper)
- [ClearedJobs Scraper API](https://github.com/piloterr/clearedjobs-scraper)
- [Company Database Scraper API](https://github.com/piloterr/company-data-api)
- [Crunchbase Scraper API](https://github.com/piloterr/crunchbase-scraper)
- [Europages Scraper API](https://github.com/piloterr/europages-scraper)
- [Fiverr Scraper API](https://github.com/piloterr/fiverr-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=gsaelibrary-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=gsaelibrary-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=gsaelibrary-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=gsaelibrary-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>GSA eLibrary is a trademark of its respective owner. This repository is not affiliated with or endorsed by GSA eLibrary. Examples are released under the MIT license.</sub>
