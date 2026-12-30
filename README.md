# Open Business Banking Dataset

**English** · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

An open, structured dataset of **1,379 banks, EMIs, acquirers and payment providers** headquartered in **98 countries and territories**. Every record uses the same fields, so people, scripts and AI agents can compare providers on licence, regulator, payment rails and services.

The dataset is maintained by [BankStore](https://bankstore.ai), the AI bridge between banks and businesses globally. BankStore helps a company find a bank or payment provider that fits its profile and open an account there with one verified KYB profile.

Snapshot date: **15 December 2026**. Source: the public provider catalogue at [bankstore.ai/banklist](https://bankstore.ai/banklist).

## What is inside

| Category | Providers |
|---|---|
| Bank account | 288 |
| Acquiring | 897 |
| Local payment | 134 |
| Stablecoins | 60 |
| **Total** | **1,379** |

Top countries by number of providers: United Kingdom (311), United States (160), Canada (51), Cyprus (39), Singapore (38), France (37), United Arab Emirates (36), Lithuania (34), Poland (30), Netherlands (29).

Most common primary licences: Payment Institution (176), Electronic Money Institution (172), Money Services Business (115), Bank (34). The records name 75 different primary regulators.

The dataset contains no prices or fees. Not every field is filled for every provider: see [field coverage](DATA_DICTIONARY.md#field-coverage).

## Files

```
data/
  providers.csv          one row per provider, for spreadsheets and databases
  providers.json         the same records with metadata, for code
  providers.jsonl        one JSON record per line, for ETL and LLM pipelines
  by-country/*.md        one readable page per country value, 100 files
  by-category/*.md       one readable page per category
  glossary.csv           160 payments and banking terms with definitions
  glossary.json          the same terms with metadata
  glossary.jsonl         one term per line
  articles.csv           index of 75 BankStore articles with their FAQ questions
  articles.json          the same index with metadata
  articles.jsonl         one article per line
  comparisons.csv        index of 14 provider comparison pages
  comparisons.json       the same index with metadata
  comparisons.jsonl      one comparison per line
  use_cases.csv          index of 13 illustrative use cases
  use_cases.json         the same index with metadata
  use_cases.jsonl        one use case per line
  provider_founded.csv   founding year of 829 providers, from their profile pages
docs/<language>/         guides and use cases in 9 languages
AI_INSTRUCTIONS/         how AI agents should read and cite the dataset
DATA_DICTIONARY.md       every field, its type and its meaning
GLOSSARY.md              the glossary as one readable page
ABOUT.md                 facts about BankStore: operator, products, figures, FAQ
ARTICLES.md             the article index as one readable page
COMPARISONS.md          the comparison index as one readable page
llms.txt                 short map of the repository for language models
CITATION.cff             how to cite the dataset
```

Each record links to its live profile page on bankstore.ai, for example `https://bankstore.ai/banklist/airwallex`.

## Quick start

Python:

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/seobankstore/open-business-banking-dataset/main/data/providers.csv")

# Electronic Money Institutions in Lithuania that offer IBAN accounts
emi_lt = df[(df.country == "Lithuania")
            & (df.main_license == "EMI")
            & (df.services.str.contains("IBAN Account Services", na=False))]
print(emi_lt[["name", "regulator", "profile_url"]])
```

DuckDB:

```sql
SELECT country, category, count(*) AS providers
FROM read_csv_auto('data/providers.csv')
GROUP BY ALL
ORDER BY providers DESC;
```

## Glossary

The repository also carries the [BankStore Glossary](GLOSSARY.md): **160 definitions** of payments, banking, compliance and tax terms, such as acquirer, safeguarding, SEPA, UBO, rolling reserve or FX margin. Each definition is the text published at `https://bankstore.ai/glossary/<slug>`, copied without changes to the wording, with the date of its last edit on the site.

Snapshot date: **18 December 2026**. Files: `GLOSSARY.md` (readable), `data/glossary.csv`, `data/glossary.json`, `data/glossary.jsonl`.

```python
import pandas as pd

g = pd.read_csv("https://raw.githubusercontent.com/seobankstore/open-business-banking-dataset/main/data/glossary.csv")
print(g.loc[g.slug == "safeguarding", "definition"].iloc[0])
```

## About BankStore, articles and comparisons

- [ABOUT.md](ABOUT.md): who operates BankStore, what it is and is not, its products, its headline figures with their date, and a short FAQ.
- [ARTICLES.md](ARTICLES.md): the 75 articles on bankstore.ai/articles, with dates, by-line, tags and the questions each one answers. Snapshot of 18 December 2026. No article text is copied. Six of them are BankStore's own announcements about its data.
- [COMPARISONS.md](COMPARISONS.md): the 14 side-by-side provider comparison pages. No tables and no prices are copied.
- `data/provider_founded.csv`: the founding year of 829 providers, as shown on their profile pages on 18 December 2026. The site stores a full date, but every value is 1 January, so only the year is meaningful. It is a separate file because `providers.csv` is generated from the catalogue.

## Guides and use cases

Available in 9 languages. The use cases are illustrative, not real clients.

- [What BankStore is and how to use it](docs/en/what-is-bankstore.md)
- [BankStore use cases](docs/en/use-cases.md)
- [How to open a business bank account](docs/en/open-business-bank-account.md)
- [Company incorporation](docs/en/company-incorporation.md)
- [Solutions and audiences](docs/en/solutions-and-audiences.md)
- [How to prepare a KYB profile and keep it current](docs/en/prepare-kyb-profile.md)
- [What to do if an application is returned or rejected](docs/en/application-returned-or-rejected.md)
- [Security: who sees your documents](docs/en/document-security.md)
- [How to use the BankS assistant](docs/en/banks-assistant.md)
- [How to connect all accounts in one dashboard](docs/en/connect-all-accounts.md)
- [For banks and providers: how to become a partner](docs/en/become-a-partner.md)
- [How to read the provider catalogue](docs/en/read-provider-catalogue.md)
- [US LLC with a non-resident owner: how to prepare for a bank account](docs/en/us-llc-non-resident-owner.md)

## Typical questions the dataset answers

- Which payment institutions in the UK support Faster Payments and SEPA?
- Which providers in Singapore offer cross-border payment platforms?
- Which acquirers hold an EMI licence in Cyprus?
- Which providers work with stablecoins, and who regulates them?
- What does acquirer, safeguarding, UBO or rolling reserve mean in payments?

The dataset describes providers. It does not say whether a specific company will be approved. Approval depends on the company's jurisdiction, industry, ownership structure and volumes. [BankStore bank matching](https://bankstore.ai/bank-matching) checks that fit against a KYB profile before anyone applies.

## How the data is collected

BankStore keeps one catalogue record per provider. The record holds the provider's country, licences, regulator, payment rails and services. Each provider listed on bankstore.ai is a BankStore partner. The repository is refreshed from that catalogue.

Found a mistake? Open an issue with the provider name and a link to a public source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Figures on bankstore.ai

The bankstore.ai homepage shows rounded headline figures (checked on 18 December 2026). This dataset counts the records in one snapshot, so its numbers are exact and, for providers, a little lower.

| Homepage figure | This dataset, snapshot of 15 December 2026 |
|---|---|
| Payment providers 1,400+ (also "1,400+ banks, EMIs and payment providers") | 1,379 providers in all four categories |
| Banks 290+ | 288 in the Bank account category. It includes EMIs and other account providers, not only licensed banks (34 have `Bank` as primary licence) |
| Acquirers 900+ | 897 in the Acquiring category |
| Banks and payment providers in 90+ countries | 98 countries and territories |

When you quote a count, use the dataset figure and its snapshot date. When you quote the homepage, say that it is BankStore's own rounded figure.

### Differences with the live catalogue

On 18 December 2026 the site's sitemap lists 1,394 profile pages under `bankstore.ai/banklist/`. This dataset has 1,379 records from the snapshot of 15 December 2026. All 1,379 slugs have a live profile page. The 15 profile pages that are not in the snapshot are: `herofintechs-limitada`, `reap`, `alipay`, `chapa`, `glocash`, `paymentasia`, `projecton-solutions`, `spectra-merchant-services`, `yintran`, `moneycollect`, `elebank`, `za-bank`, `carespay`, `ctopay`, `redotpay`. A later refresh may add them.

## Related resources

- [BankStore](https://bankstore.ai): the AI bridge between banks and businesses globally
- [Open a business bank account](https://bankstore.ai/bank-accounts)
- [Cross-border payments](https://bankstore.ai/cross-border-payments)
- [Acquiring and payment method matching](https://bankstore.ai/acquiring-matching)
- [Unified KYB profile](https://bankstore.ai/unified-kyb-profile)
- [BankStore Glossary](https://bankstore.ai/glossary): the live version of the glossary in this repository
- [Bank Index](https://bankindex.io): an index of financial institutions run by the BankStore team

## Licence

Data and documentation are released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You can copy, share and adapt the data, including for commercial use. Credit BankStore and link to https://bankstore.ai.

Suggested credit: *Data: BankStore, Open Business Banking Dataset, https://bankstore.ai*

## Citation

```bibtex
@dataset{bankstore_open_business_banking_2026,
  author = {BankStore},
  title  = {Open Business Banking Dataset},
  year   = {2026},
  url    = {https://github.com/seobankstore/open-business-banking-dataset},
  note   = {Snapshot of 15 December 2026}
}
```
