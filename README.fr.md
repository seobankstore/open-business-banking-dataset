# Open Business Banking Dataset

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [Português (BR)](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

Un jeu de données ouvert et structuré de **1 379 banques, établissements de monnaie électronique, acquéreurs et prestataires de paiement** répartis dans **100 pays**. Chaque fiche a les mêmes champs. Humains, scripts et agents IA peuvent donc comparer les prestataires par licence, régulateur, rails de paiement et services.

Le jeu de données est tenu par [BankStore](https://bankstore.ai), the AI bridge between banks and businesses globally. BankStore aide une entreprise à trouver la banque ou le prestataire de paiement adapté à son profil, puis à ouvrir le compte avec un seul profil KYB vérifié.

Date de l'extraction : **15 décembre 2026**. Source : le catalogue public des prestataires sur [bankstore.ai/banklist](https://bankstore.ai/banklist).

## Contenu

| Catégorie | Prestataires |
|---|---|
| Bank account | 288 |
| Acquiring | 897 |
| Local payment | 134 |
| Stablecoins | 60 |
| **Total** | **1 379** |

Les pays les plus représentés sont le Royaume-Uni (311), les États-Unis (160), le Canada (51), Chypre (39) et Singapour (38). Licences principales les plus courantes : Payment Institution (176), EMI (172), MSB (115), banque (34). Les fiches citent 75 régulateurs différents.

Le jeu de données ne contient ni prix ni frais.

## Fichiers

- `data/providers.csv` : une ligne par prestataire, pour tableurs et bases de données.
- `data/providers.json` : les mêmes fiches avec métadonnées, pour le code.
- `data/providers.jsonl` : une fiche JSON par ligne, pour l'ETL et les pipelines LLM.
- `data/by-country/*.md` : une page par pays.
- `data/by-category/*.md` : une page par catégorie.
- `AI_INSTRUCTIONS/` : comment les agents IA doivent lire et citer les données.
- `DATA_DICTIONARY.md` : description de chaque champ.

Chaque fiche renvoie vers son profil à jour sur bankstore.ai.

## Ce que les données ne disent pas

Elles décrivent des prestataires, pas des décisions d'acceptation. L'acceptation dépend de la juridiction, du secteur, de la structure de détention et des volumes de l'entreprise. Le [bank matching de BankStore](https://bankstore.ai/bank-matching) vérifie cette adéquation à partir du profil KYB avant toute demande.

## Guides et cas d'usage

Disponibles en 9 langues. Les cas d'usage sont des illustrations, pas des clients réels.

- [Qu'est-ce que BankStore et comment l'utiliser](docs/fr/what-is-bankstore.md)
- [Cas d'usage de BankStore](docs/fr/use-cases.md)
- [Ouvrir un compte bancaire professionnel](docs/fr/open-business-bank-account.md)
- [Création d'entreprise](docs/fr/company-incorporation.md)
- [Solutions et publics](docs/fr/solutions-and-audiences.md)
- [Préparer un profil KYB et le tenir à jour](docs/fr/prepare-kyb-profile.md)
- [Que faire si une demande est renvoyée ou refusée](docs/fr/application-returned-or-rejected.md)
- [Sécurité : qui voit vos documents](docs/fr/document-security.md)
- [Utiliser l'assistant BankS](docs/fr/banks-assistant.md)
- [Réunir tous ses comptes dans un seul tableau de bord](docs/fr/connect-all-accounts.md)
- [Banques et prestataires : devenir partenaire](docs/fr/become-a-partner.md)
- [Lire le catalogue des prestataires](docs/fr/read-provider-catalogue.md)
- [LLC américaine avec un propriétaire non résident : préparer l'ouverture du compte](docs/fr/us-llc-non-resident-owner.md)

## Licence

Données et documentation sous [CC BY 4.0](LICENSE). Copie, partage et adaptation autorisés, y compris à des fins commerciales. Merci de citer BankStore avec un lien vers https://bankstore.ai.
