# Data dictionary

Applies to `data/providers.csv`, `data/providers.json` and `data/providers.jsonl`. Other files are described further down: [founded years](#provider-founded-file), [glossary](#glossary-files), [articles](#articles-files), [comparisons](#comparisons-files), [use cases](#use-cases-files). In the CSV, list fields are joined with `|`. In JSON and JSONL they are arrays.

| Field | Type | Description | Example |
|---|---|---|---|
| `slug` | string | Stable identifier of the provider. Also the last part of its bankstore.ai profile URL. | `airwallex` |
| `name` | string | Provider name as it appears in the catalogue. | `Airwallex` |
| `category` | string | Main catalogue category: `Bank account`, `Acquiring`, `Local payment` or `Stablecoins`. | `Bank account` |
| `country` | string | Country where the provider is headquartered or licensed. In English. | `United Kingdom` |
| `main_license` | string | Short code of the primary licence. Empty when not stated. See codes below. | `EMI` |
| `regulator` | string | Regulator of the primary licence. Empty when not stated. | `FCA` |
| `licenses` | list | All licences on record. A trailing `*` marks the one flagged as primary. | `EMI*` |
| `payment_rails` | list | Payment schemes and account types the provider supports. | `SEPA`, `SWIFT`, `Faster Payments` |
| `main_scheme` | string | The main payment scheme on record. | `SEPA` |
| `services` | list | Services the provider offers, from a fixed list of about 60 service types. | `IBAN Account Services` |
| `tags` | list | Catalogue tags. They combine licence, rails and service labels for search. | `EMI`, `SEPA` |
| `currency_count` | integer | Number of supported currencies. Empty when not known. Filled for about a third of records. | `40` |
| `provider_score` | number | BankStore provider score from 0 to 5, as shown on the profile page. Empty for 1,279 records. The profile pages of those providers show 3.3 (checked on 18 December 2026), which is not copied here. | `4.6` |
| `profile_url` | string | Live profile page on bankstore.ai with the latest details. | `https://bankstore.ai/banklist/airwallex` |

## Field coverage

Snapshot of 15 December 2026, 1,379 records. An empty value means "not on record", not "none". For example, an empty `main_license` does not mean the provider is unlicensed.

| Field | Records with a value | Share |
|---|---|---|
| `slug`, `name`, `category`, `country`, `services`, `profile_url` | 1,379 | 100% |
| `tags` | 843 | 61% |
| `licenses` | 609 | 44% |
| `main_scheme` | 598 | 43% |
| `main_license` | 593 | 43% |
| `payment_rails` | 548 | 40% |
| `regulator` | 534 | 39% |
| `currency_count` | 437 | 32% |
| `provider_score` | 100 | 7% |

Because `provider_score` exists for 100 records only, do not rank providers by it or read a missing score as a low one.

## Country values

`country` holds 100 distinct values: 98 countries and territories, plus two special cases.

- `Global` (1 provider) has no single home country.
- British Virgin Islands appears under two spellings, `British Virgin Islands` and `Virgin Islands, British` (1 provider each). Treat them as one territory.

Names follow the catalogue and are not always the common English form, for example `Korea, Republic of` and `Cote D'ivoire`. `data/by-country` has one page per value, so both BVI spellings have a page.

## Licence codes

| Code | Meaning |
|---|---|
| `Bank` | Licensed credit institution |
| `EMI` | Electronic Money Institution |
| `Small EMI` | Small Electronic Money Institution |
| `PI` | Payment Institution |
| `SPI` | Small Payment Institution (UK, EU) or Standard Payment Institution (Singapore) |
| `MPI` | Major Payment Institution (Singapore, Indonesia) |
| `MSB` | Money Services Business |
| `PSP` | Payment Service Provider |
| `PA` | Payment Aggregator (mostly India) |
| `PPI` | Prepaid Payment Instrument issuer |
| `SVF` | Stored Value Facility |
| `AISP` | Account Information Service Provider |
| `VASP` | Virtual Asset Service Provider |
| `CASP` | Crypto-Asset Service Provider |
| `SRO member` | Member of a self-regulatory organisation |
| `Agent` | Registered agent of a licensed institution |
| `Card scheme` | Card scheme operator |
| `ATM operator` | ATM network operator |
| `Trust company` | Trust company licence |
| `Investment firm` | Investment firm licence |
| `Via partner` | Services offered through a licensed partner |

## Glossary files

Applies to `data/glossary.csv`, `data/glossary.json` and `data/glossary.jsonl`. `GLOSSARY.md` shows the same terms as one readable page. Snapshot of 18 December 2026, 160 terms, taken from https://bankstore.ai/glossary.

| Field | Type | Description | Example |
|---|---|---|---|
| `slug` | string | Stable identifier of the term. Also the last part of its bankstore.ai URL. | `safeguarding` |
| `term` | string | The term as displayed on the site, with its abbreviation where there is one. | `UBO` is shown as `Ultimate beneficial owner (UBO)` |
| `definition` | string | The definition text as published on the site. Wording is unchanged. Invisible zero-width spaces at the end of six definitions were removed. | |
| `url` | string | Live term page on bankstore.ai. | `https://bankstore.ai/glossary/safeguarding` |
| `date_modified` | date | Date the definition was last edited on the site, as stated in the page metadata. | `2026-12-07` |

A few concepts have two entries with different slugs, for example `ach` and `automated-clearing-house`, `bnpl` and `buy-now-pay-later`, `3-d-secure` and `3-d-secure-2`. Both are kept as they appear on the site. Entries differ in length and style, because they were written and edited at different times.

## Provider founded file

`data/provider_founded.csv` has 829 rows, one for each provider whose profile page shows a founding date. Snapshot of 18 December 2026. Join it to `providers.csv` on `slug`.

| Field | Type | Description | Example |
|---|---|---|---|
| `slug` | string | Same identifier as in `providers.csv`. | `1mm` |
| `founded_year` | integer | Year of the founding date on the profile page. The site stores every date as 1 January, so only the year is reliable. Values run from 1850 to 2025. | `2004` |

Providers with no founding date on their page are not in the file.

## Articles files

Applies to `data/articles.csv`, `data/articles.json` and `data/articles.jsonl`. `ARTICLES.md` shows the same index as one readable page. Snapshot of 18 December 2026, 75 articles, taken from https://bankstore.ai/articles. In the CSV, `tags` and `faq_questions` are joined with `|`. In JSON and JSONL they are arrays.

| Field | Type | Description | Example |
|---|---|---|---|
| `slug` | string | Stable identifier. Also the last part of the article URL. | `interchange-fees` |
| `title` | string | Article title as shown on the page. | `Interchange fees explained: why US merchants pay several times the EU's 0.2% cap, Bank Index finds` |
| `url` | string | Live article page. | `https://bankstore.ai/articles/interchange-fees` |
| `date_published` | date | Publication date shown on the page. | `2026-12-09` |
| `date_modified` | date | Date of the last update, as stated in the page metadata. | `2026-12-09` |
| `author` | string | By-line shown on the page. | `Denys Bets` |
| `reading_minutes` | integer | Reading time shown on the page. | `15` |
| `tags` | list | Tags shown on the page. Some are written as search phrases. | `interchange fees` |
| `faq_count` | integer | Number of questions in the article's FAQ block. 3 articles have none. | `5` |
| `faq_questions` | list | The FAQ questions, as written on the page. The answers are not included: open the article. | |

Several articles share a title or their FAQ block. Use `slug` and `url` to tell them apart. Six articles are BankStore's own announcements that name a news outlet in their title; see [ARTICLES.md](ARTICLES.md#announcement-posts).

## Comparisons files

Applies to `data/comparisons.csv`, `data/comparisons.json` and `data/comparisons.jsonl`. `COMPARISONS.md` shows the same index as one readable page. Snapshot of 18 December 2026, 14 comparisons.

| Field | Type | Description | Example |
|---|---|---|---|
| `slug` | string | Stable identifier. Also the last part of the page URL. | `nium-vs-thunes` |
| `title` | string | Page title as shown on the site. | `Nium vs Thunes` |
| `url` | string | Live comparison page. | `https://bankstore.ai/compare/nium-vs-thunes` |
| `date_modified` | date | Last-modified date in the site's sitemap. | `2026-11-16` |
| `summary` | string | The page description published by BankStore. | |

## Use cases files

Applies to `data/use_cases.csv`, `data/use_cases.json` and `data/use_cases.jsonl`. Readable pages in 9 languages are in `docs/<language>/use-cases.md`. Snapshot of 22 December 2026, 13 use cases, taken from https://bankstore.ai/use-cases. **All of them are illustrative scenarios, not real clients.**

| Field | Type | Description | Example |
|---|---|---|---|
| `slug` | string | Stable identifier. Also the last part of the page URL. | `uk-ecommerce-card-acquiring` |
| `title` | string | Short description written for this repository, not the page title. | `A UK online shop that needed acquiring before peak season` |
| `url` | string | Live use case page. | `https://bankstore.ai/use-cases/uk-ecommerce-card-acquiring` |
| `date_published` | date | Date shown on the site. | `2026-10-28` |
| `audience` | string | `Business`, `Startup`, `Fintech`, `VC fund` or `Investor`. | `Business` |
| `product` | string | Product the company needed. | `Acquiring` |
| `challenges` | list | What made the case hard. Joined with `\|` in the CSV. | `Chargeback history` |
| `example_days` | integer | Days in the example. Not a promise or an average. | `9` |
| `example_days_meaning` | string | What the days count: `first approval`, or `two accounts live` for one case. | `first approval` |
| `illustrative` | boolean | `true` for every record. | `true` |

## Snapshot coverage

The providers file is a snapshot of 15 December 2026. The live catalogue listed 1,394 profile pages on 18 December 2026. The 15 profile pages that are not in `providers.csv` are: `herofintechs-limitada`, `reap`, `alipay`, `chapa`, `glocash`, `paymentasia`, `projecton-solutions`, `spectra-merchant-services`, `yintran`, `moneycollect`, `elebank`, `za-bank`, `carespay`, `ctopay`, `redotpay`.

## What the dataset does not contain

- Prices, fees or FX margins.
- Approval decisions or eligibility for a specific company.
- Personal data.

Details change. For the current state of a provider, open its `profile_url`.
