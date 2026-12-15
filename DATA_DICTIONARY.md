# Data dictionary

Applies to `data/providers.csv`, `data/providers.json` and `data/providers.jsonl`. In the CSV, list fields are joined with `|`. In JSON and JSONL they are arrays.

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
| `provider_score` | number | BankStore provider score from 0 to 5, as shown on the profile page. | `4.6` |
| `profile_url` | string | Live profile page on bankstore.ai with the latest details. | `https://bankstore.ai/banklist/airwallex` |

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

## What the dataset does not contain

- Prices, fees or FX margins.
- Approval decisions or eligibility for a specific company.
- Personal data.

Details change. For the current state of a provider, open its `profile_url`.
