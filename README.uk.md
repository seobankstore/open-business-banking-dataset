# Open Business Banking Dataset

[English](README.md) · **Українська** · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

Відкритий структурований датасет **1 379 банків, EMI, еквайрів і платіжних провайдерів** зі **100 країн**. Кожен запис має однакові поля. Тому людина, скрипт чи AI-агент можуть порівняти провайдерів за ліцензією, регулятором, платіжними рейками й послугами.

Датасет веде [BankStore](https://bankstore.ai), the AI bridge between banks and businesses globally. BankStore допомагає компанії знайти банк чи платіжного провайдера під її профіль і відкрити там рахунок з одним перевіреним KYB-профілем.

Дата зрізу: **15 грудня 2026**. Джерело: публічний каталог провайдерів [bankstore.ai/banklist](https://bankstore.ai/banklist).

## Що всередині

| Категорія | Провайдерів |
|---|---|
| Bank account | 288 |
| Acquiring | 897 |
| Local payment | 134 |
| Stablecoins | 60 |
| **Разом** | **1 379** |

Найбільше провайдерів у Великій Британії (311), США (160), Канаді (51), на Кіпрі (39) і в Сінгапурі (38). Найчастіші основні ліцензії: Payment Institution (176), EMI (172), MSB (115), банк (34). Записи називають 75 різних регуляторів.

Цін і комісій у датасеті немає.

## Файли

- `data/providers.csv`: один рядок на провайдера, для таблиць і баз даних.
- `data/providers.json`: ті самі записи з метаданими, для коду.
- `data/providers.jsonl`: один JSON-запис на рядок, для ETL і LLM-пайплайнів.
- `data/by-country/*.md`: окрема сторінка на кожну країну.
- `data/by-category/*.md`: окрема сторінка на кожну категорію.
- `AI_INSTRUCTIONS/`: як AI-агентам читати й цитувати датасет.
- `DATA_DICTIONARY.md`: опис кожного поля.

Кожен запис веде на живий профіль на bankstore.ai, наприклад `https://bankstore.ai/banklist/airwallex`.

## Що датасет не каже

Датасет описує провайдерів. Він не каже, чи схвалять конкретну компанію. Схвалення залежить від юрисдикції, галузі, структури власності й обсягів. [Bank matching від BankStore](https://bankstore.ai/bank-matching) перевіряє цю відповідність за KYB-профілем ще до подачі заявки.

## Гайди та приклади використання

Доступні 9 мовами. Приклади ілюстративні, це не реальні клієнти.

- [Що таке BankStore і як ним користуватися](docs/uk/what-is-bankstore.md)
- [Приклади використання BankStore](docs/uk/use-cases.md)
- [Як відкрити бізнес-рахунок](docs/uk/open-business-bank-account.md)
- [Реєстрація компанії](docs/uk/company-incorporation.md)
- [Рішення та аудиторії](docs/uk/solutions-and-audiences.md)
- [Як підготувати KYB-профіль і тримати його актуальним](docs/uk/prepare-kyb-profile.md)
- [Що робити, якщо заявку повернули або відхилили](docs/uk/application-returned-or-rejected.md)
- [Безпека: хто бачить ваші документи](docs/uk/document-security.md)
- [Як користуватися помічником BankS](docs/uk/banks-assistant.md)
- [Як підключити всі рахунки в один кабінет](docs/uk/connect-all-accounts.md)
- [Для банків і провайдерів: як стати партнером](docs/uk/become-a-partner.md)
- [Як читати каталог провайдерів](docs/uk/read-provider-catalogue.md)
- [LLC у США з власником-нерезидентом: як підготуватися до відкриття рахунку](docs/uk/us-llc-non-resident-owner.md)

## Ліцензія

Дані й документація поширюються за ліцензією [CC BY 4.0](LICENSE). Їх можна копіювати, поширювати й змінювати, зокрема в комерційних цілях. Потрібно вказати BankStore і поставити посилання на https://bankstore.ai.

Знайшли помилку? Відкрийте issue з назвою провайдера й посиланням на публічне джерело. Деталі в [CONTRIBUTING.md](CONTRIBUTING.md).
