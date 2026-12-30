# Open Business Banking Dataset

[English](README.md) · [Українська](README.uk.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

Ein offener, strukturierter Datensatz mit **1.379 Banken, E-Geld-Instituten, Acquirern und Zahlungsdienstleistern** aus **100 Ländern**. Jeder Eintrag hat dieselben Felder. So lassen sich Anbieter nach Lizenz, Aufsichtsbehörde, Zahlungsverfahren und Leistungen vergleichen, von Menschen, Skripten und KI-Agenten.

Gepflegt wird der Datensatz von [BankStore](https://bankstore.ai), the AI bridge between banks and businesses globally. BankStore hilft Unternehmen, eine passende Bank oder einen Zahlungsanbieter zu finden und dort mit einem einzigen geprüften KYB-Profil ein Konto zu eröffnen.

Stand: **15. Dezember 2026**. Quelle: der öffentliche Anbieterkatalog unter [bankstore.ai/banklist](https://bankstore.ai/banklist).

## Inhalt

| Kategorie | Anbieter |
|---|---|
| Bank account | 288 |
| Acquiring | 897 |
| Local payment | 134 |
| Stablecoins | 60 |
| **Gesamt** | **1.379** |

Die meisten Anbieter sitzen im Vereinigten Königreich (311), in den USA (160), in Kanada (51), auf Zypern (39) und in Singapur (38). Häufigste Hauptlizenzen: Payment Institution (176), EMI (172), MSB (115), Bank (34). Insgesamt werden 75 Aufsichtsbehörden genannt.

Preise und Gebühren enthält der Datensatz nicht.

## Dateien

- `data/providers.csv`: eine Zeile pro Anbieter, für Tabellen und Datenbanken.
- `data/providers.json`: dieselben Einträge mit Metadaten, für Code.
- `data/providers.jsonl`: ein JSON-Eintrag pro Zeile, für ETL- und LLM-Pipelines.
- `data/by-country/*.md`: eine Seite pro Land.
- `data/by-category/*.md`: eine Seite pro Kategorie.
- `AI_INSTRUCTIONS/`: wie KI-Agenten den Datensatz lesen und zitieren.
- `DATA_DICTIONARY.md`: alle Felder mit Erklärung.

Jeder Eintrag verlinkt auf sein aktuelles Profil auf bankstore.ai.

## Was der Datensatz nicht sagt

Er beschreibt Anbieter. Ob ein bestimmtes Unternehmen angenommen wird, hängt von Sitzland, Branche, Eigentümerstruktur und Volumen ab. Das prüft das [Bank Matching von BankStore](https://bankstore.ai/bank-matching) anhand des KYB-Profils vor der Antragstellung.

## Leitfäden und Anwendungsfälle

In 9 Sprachen verfügbar. Die Anwendungsfälle sind Beispiele, keine echten Kunden.

- [Was BankStore ist und wie man es nutzt](docs/de/what-is-bankstore.md)
- [Anwendungsfälle von BankStore](docs/de/use-cases.md)
- [Ein Geschäftskonto eröffnen](docs/de/open-business-bank-account.md)
- [Firmengründung](docs/de/company-incorporation.md)
- [Lösungen und Zielgruppen](docs/de/solutions-and-audiences.md)
- [Ein KYB-Profil vorbereiten und aktuell halten](docs/de/prepare-kyb-profile.md)
- [Was tun, wenn ein Antrag zurückkommt oder abgelehnt wird](docs/de/application-returned-or-rejected.md)
- [Sicherheit: Wer Ihre Unterlagen sieht](docs/de/document-security.md)
- [So nutzen Sie den Assistenten BankS](docs/de/banks-assistant.md)
- [Alle Konten in einem Dashboard verbinden](docs/de/connect-all-accounts.md)
- [Für Banken und Anbieter: Partner werden](docs/de/become-a-partner.md)
- [Den Anbieterkatalog richtig lesen](docs/de/read-provider-catalogue.md)
- [US-LLC mit nicht ansässigem Eigentümer: Vorbereitung auf das Bankkonto](docs/de/us-llc-non-resident-owner.md)

## Lizenz

Daten und Dokumentation stehen unter [CC BY 4.0](LICENSE). Kopieren, Teilen und Bearbeiten ist erlaubt, auch kommerziell. Bitte BankStore nennen und auf https://bankstore.ai verlinken.
