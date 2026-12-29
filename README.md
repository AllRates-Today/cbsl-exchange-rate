# Central Bank of Sri Lanka Exchange Rates API — cbsl-exchange-rate

[![npm version](https://img.shields.io/npm/v/cbsl-exchange-rate.svg)](https://www.npmjs.com/package/cbsl-exchange-rate)
[![license](https://img.shields.io/npm/l/cbsl-exchange-rate.svg)](https://github.com/AllRates-Today/cbsl-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/cbsl-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/LKR today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fcbsl%3Fsource%3DUSD%26target%3DLKR&query=%24.rate&label=USD%2FLKR%20official%2C%20Central%20Bank%20of%20Sri%20Lanka&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/cbsl/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fcbsl%3Fsource%3DUSD%26target%3DLKR&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/cbsl/)

**Official Central Bank of Sri Lanka (Sri Lanka) daily exchange rates for Node.js and TypeScript. The published central bank rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers Central Bank of Sri Lanka itself prints, every business day.**

## 🚀 Why this client?

- 🏛️ **Official rates** — Central Bank of Sri Lanka's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2010** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number Central Bank of Sri Lanka itself published, fixed once printed and carrying the central bank's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest Central Bank of Sri Lanka table](https://allratestoday.com/api/open/central-bank/cbsl/table.svg)](https://allratestoday.com/central-bank-rates-api/cbsl/)

The image is rendered live from the keyless endpoint, so it follows the central bank's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the central bank publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-12-29 by Central Bank of Sri Lanka — 72 rates, first 60 shown. Updated 2026-12-29.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AED | LKR | indicative | 90.9214 |
| AUD | LKR | buy | 212.4262 |
| AUD | LKR | indicative | 217.5044 |
| AUD | LKR | sell | 222.5145 |
| BDT | LKR | indicative | 2.6674 |
| BHD | LKR | indicative | 885.703 |
| BND | LKR | indicative | 256.7102 |
| BRL | LKR | indicative | 58.773 |
| CAD | LKR | buy | 228.1486 |
| CAD | LKR | indicative | 232.6073 |
| CAD | LKR | sell | 236.8804 |
| CHF | LKR | buy | 377.732 |
| CHF | LKR | indicative | 386.0297 |
| CHF | LKR | sell | 394.0683 |
| CNH | LKR | indicative | 50.0411 |
| CNY | LKR | buy | 48.809 |
| CNY | LKR | indicative | 50.0404 |
| CNY | LKR | sell | 51.3677 |
| CZK | LKR | indicative | 14.5266 |
| DKK | LKR | indicative | 47.6894 |
| EGP | LKR | indicative | 6.1978 |
| EUR | LKR | buy | 349.9988 |
| EUR | LKR | indicative | 356.4628 |
| EUR | LKR | sell | 362.9242 |
| GBP | LKR | buy | 419.9627 |
| GBP | LKR | indicative | 426.8604 |
| GBP | LKR | sell | 434.0298 |
| GHS | LKR | indicative | 27.9638 |
| HKD | LKR | indicative | 42.6022 |
| HUF | LKR | indicative | 0.9753 |
| IDR | LKR | indicative | 0.0181 |
| INR | LKR | indicative | 3.5717 |
| JOD | LKR | indicative | 471.0216 |
| JPY | LKR | buy | 2.0191 |
| JPY | LKR | indicative | 2.0525 |
| JPY | LKR | sell | 2.0916 |
| KES | LKR | indicative | 2.5693 |
| KRW | LKR | indicative | 0.2507 |
| KWD | LKR | indicative | 1067.8337 |
| MMK | LKR | indicative | 0.159 |
| MOP | LKR | indicative | 41.3612 |
| MUR | LKR | indicative | 7.031 |
| MVR | LKR | indicative | 21.8658 |
| MYR | LKR | indicative | 80.133 |
| NGN | LKR | indicative | 0.2392 |
| NOK | LKR | indicative | 33.6264 |
| NPR | LKR | indicative | 2.2327 |
| NZD | LKR | indicative | 179.7008 |
| OMR | LKR | indicative | 867.4138 |
| PGK | LKR | indicative | 73.7705 |
| PHP | LKR | indicative | 5.1862 |
| PKR | LKR | indicative | 1.2025 |
| PLN | LKR | indicative | 80.3547 |
| QAR | LKR | indicative | 91.6123 |
| RON | LKR | indicative | 66.6309 |
| RUB | LKR | indicative | 4.0722 |
| SAR | LKR | indicative | 89.0046 |
| SBD | LKR | indicative | 41.3101 |
| SCR | LKR | indicative | 22.9386 |
| SEK | LKR | indicative | 31.7686 |

</details>

[Full table on the Central Bank of Sri Lanka rates page](https://allratestoday.com/central-bank-rates-api/cbsl/) · Source: [Official rates published by CBSL, served by AllRatesToday](https://allratestoday.com/central-bank-rates-api/cbsl/). Rates are as printed by the central bank; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install cbsl-exchange-rate
```

```bash
yarn add cbsl-exchange-rate
```

```bash
pnpm add cbsl-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/cbsl-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbsl-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'cbsl-exchange-rate';

const pair = await getRate('USD', 'LKR', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official Central Bank of Sri Lanka rate, on the central bank's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the central bank printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the central bank does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'LKR', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'cbsl',
  name: 'Central Bank of Sri Lanka',
  rate_date: '2026-11-11',   // Central Bank of Sri Lanka's own publication date
  source: 'USD',
  target: 'LKR',
  rate: 332.3516,
  rate_type: 'indicative',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'cbsl-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'cbsl',
  name: 'Central Bank of Sri Lanka',
  rate_date: '2026-11-11',
  rates: [
    { "base": "USD", "quote": "LKR", "type": "indicative", "value": 332.3516 },
    // … the rest of the official table (55 currencies vs LKR)
  ],
  disclaimer: '…'
}
```

### Table for a date

Medium plan and up. The official table for any date since 2010 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'cbsl-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'LKR' });
```

**Response:**

```javascript
{
  bank: 'cbsl',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Medium plan and up. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'cbsl-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'LKR', from: '2026-01-01', to: '2026-11-11' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'cbsl',
  source: 'USD',
  target: 'LKR',
  from: '2026-01-01',
  to: '2026-11-11',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-11', rate: 332.3516, rate_type: 'indicative', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

Central Bank of Sri Lanka currently publishes rates covering **55 currencies** against the LKR (as of the latest table):

🇦🇪 `AED` · 🇦🇺 `AUD` · 🇧🇩 `BDT` · 🇧🇭 `BHD` · 🇧🇳 `BND` · 🇧🇷 `BRL` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇳 `CNH` · 🇨🇳 `CNY` · 🇨🇿 `CZK` · 🇩🇰 `DKK` · 🇪🇬 `EGP` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇬🇭 `GHS` · 🇭🇰 `HKD` · 🇭🇺 `HUF` · 🇮🇩 `IDR` · 🇮🇳 `INR` · 🇮🇷 `IRR` · 🇯🇴 `JOD` · 🇯🇵 `JPY` · 🇰🇪 `KES` · 🇰🇷 `KRW` · 🇰🇼 `KWD` · 🇲🇲 `MMK` · 🇲🇴 `MOP` · 🇲🇺 `MUR` · 🇲🇻 `MVR` · 🇲🇾 `MYR` · 🇳🇬 `NGN` · 🇳🇴 `NOK` · 🇳🇵 `NPR` · 🇳🇿 `NZD` · 🇴🇲 `OMR` · 🇵🇬 `PGK` · 🇵🇭 `PHP` · 🇵🇰 `PKR` · 🇵🇱 `PLN` · 🇶🇦 `QAR` · 🇷🇴 `RON` · 🇷🇺 `RUB` · 🇸🇦 `SAR` · 🇸🇧 `SBD` · 🇸🇨 `SCR` · 🇸🇪 `SEK` · 🇸🇬 `SGD` · 🇹🇭 `THB` · 🇹🇼 `TWD` · 🇺🇸 `USD` · 🇻🇳 `VND` · `XAU` · 🇿🇦 `ZAR` · 🇿🇲 `ZMW`

## 🏛️ Source

The Central Bank of Sri Lanka is Sri Lanka's monetary authority. It publishes daily indicative exchange rates for the rupee across roughly 55 currencies — one of the broadest central-bank tables anywhere, and the standard rupee reference in Sri Lankan banking and reporting.

- Publisher's own page: [Daily indicative exchange rates](https://www.cbsl.gov.lk/cbsl_custom/exrates/exrates.php) · [www.cbsl.gov.lk](https://www.cbsl.gov.lk)
- Publication: every business day; the exact schedule, freshness status and any current delay are on the [Central Bank of Sri Lanka rates page](https://allratestoday.com/central-bank-rates-api/cbsl/)
- In the API: usually by **05:15 UTC** (measured over the last 11 publications). Schedule a sync at or after that time and retry hourly until `rate_date` moves; every response carries the same figure as `available_by_utc` — see [when to poll](https://allratestoday.com/docs/#when-to-poll)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- Central Bank of Sri Lanka quotes **LKR per 1 unit of foreign currency** (e.g. `base: "USD", quote: "LKR"` means LKR per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- Precious-metal codes (`XAU`, `XAG`, `XPT`, `XPD`) are quoted **per troy ounce**.
- `rate_type` tells you which of the central bank's series a row belongs to (`indicative` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official Central Bank of Sri Lanka rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/cbsl/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('cbsl')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate cbsl ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need the [Medium plan or higher](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If Central Bank of Sri Lanka does not print a pair directly, the API resolves it from the central bank's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The central bank printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via LKR from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs the [Medium plan or higher](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by Central Bank of Sri Lanka |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'cbsl-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('cbsl-exchange-rate');

getRate('USD', 'LKR', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once per business day — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The central bank's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Medium and up | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Medium and up | Daily series since 2010 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/cbsl.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/cbsl/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [Central Bank of Sri Lanka rates page](https://allratestoday.com/central-bank-rates-api/cbsl/) — live table, publication cadence, FAQ
- [All central bank sources](https://allratestoday.com/central-bank-rates-api/) · [Full list of 141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/cbsl-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/cbsl-exchange-rate)

## 📜 License

MIT
