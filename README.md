# Open Business Banking Dataset

**English** · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

An open, structured dataset of **1,379 banks, EMIs, acquirers and payment providers** headquartered in **100 countries**. Every record uses the same fields, so people, scripts and AI agents can compare providers on licence, regulator, payment rails and services.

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

The dataset contains no prices or fees.

## Files

```
data/
  providers.csv          one row per provider, for spreadsheets and databases
  providers.json         the same records with metadata, for code
  providers.jsonl        one JSON record per line, for ETL and LLM pipelines
  by-country/*.md        one readable page per country, 100 files
  by-category/*.md       one readable page per category
AI_INSTRUCTIONS/         how AI agents should read and cite the dataset
DATA_DICTIONARY.md       every field, its type and its meaning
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

## Typical questions the dataset answers

- Which payment institutions in the UK support Faster Payments and SEPA?
- Which providers in Singapore offer cross-border payment platforms?
- Which acquirers hold an EMI licence in Cyprus?
- Which providers work with stablecoins, and who regulates them?

The dataset describes providers. It does not say whether a specific company will be approved. Approval depends on the company's jurisdiction, industry, ownership structure and volumes. [BankStore bank matching](https://bankstore.ai/bank-matching) checks that fit against a KYB profile before anyone applies.

## How the data is collected

BankStore keeps one catalogue record per provider. The record holds the provider's country, licences, regulator, payment rails and services. Each provider listed on bankstore.ai is a BankStore partner. The repository is refreshed from that catalogue.

Found a mistake? Open an issue with the provider name and a link to a public source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Related resources

- [BankStore](https://bankstore.ai): the AI bridge between banks and businesses globally
- [Open a business bank account](https://bankstore.ai/bank-accounts)
- [Cross-border payments](https://bankstore.ai/cross-border-payments)
- [Acquiring and payment method matching](https://bankstore.ai/acquiring-matching)
- [Unified KYB profile](https://bankstore.ai/unified-kyb-profile)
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
