# Open Business Banking Dataset

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · **Português (BR)** · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

Um conjunto de dados aberto e estruturado com **1.379 bancos, instituições de moeda eletrônica, adquirentes e provedores de pagamento** de **100 países**. Todos os registros têm os mesmos campos. Assim pessoas, scripts e agentes de IA podem comparar provedores por licença, regulador, trilhos de pagamento e serviços.

O conjunto é mantido pela [BankStore](https://bankstore.ai), the AI bridge between banks and businesses globally. A BankStore ajuda uma empresa a encontrar o banco ou provedor de pagamento certo para o seu perfil e a abrir a conta com um único perfil KYB verificado.

Data do recorte: **15 de dezembro de 2026**. Fonte: o catálogo público de provedores em [bankstore.ai/banklist](https://bankstore.ai/banklist).

## Conteúdo

| Categoria | Provedores |
|---|---|
| Bank account | 288 |
| Acquiring | 897 |
| Local payment | 134 |
| Stablecoins | 60 |
| **Total** | **1.379** |

Os países com mais provedores são Reino Unido (311), Estados Unidos (160), Canadá (51), Chipre (39) e Singapura (38). O Brasil tem 27. Licenças principais mais comuns: Payment Institution (176), EMI (172), MSB (115) e banco (34). Os registros citam 75 reguladores.

O conjunto não traz preços nem tarifas.

## Arquivos

- `data/providers.csv`: uma linha por provedor, para planilhas e bancos de dados.
- `data/providers.json`: os mesmos registros com metadados, para código.
- `data/providers.jsonl`: um registro JSON por linha, para ETL e pipelines de LLM.
- `data/by-country/*.md`: uma página por país.
- `data/by-category/*.md`: uma página por categoria.
- `AI_INSTRUCTIONS/`: como agentes de IA devem ler e citar os dados.
- `DATA_DICTIONARY.md`: descrição de cada campo.

Cada registro leva ao perfil atualizado em bankstore.ai.

## O que os dados não dizem

Eles descrevem provedores, não aprovações. A aprovação depende da jurisdição, do setor, da estrutura societária e dos volumes da empresa. O [bank matching da BankStore](https://bankstore.ai/bank-matching) verifica esse encaixe com o perfil KYB antes do pedido.

## Guias e casos de uso

Disponíveis em 9 idiomas. Os casos de uso são ilustrativos, não clientes reais.

- [O que é o BankStore e como usar](docs/pt-BR/what-is-bankstore.md)
- [Casos de uso do BankStore](docs/pt-BR/use-cases.md)
- [Como abrir uma conta bancária empresarial](docs/pt-BR/open-business-bank-account.md)
- [Abertura de empresa](docs/pt-BR/company-incorporation.md)
- [Soluções e públicos](docs/pt-BR/solutions-and-audiences.md)
- [Como preparar um perfil KYB e mantê-lo atualizado](docs/pt-BR/prepare-kyb-profile.md)
- [O que fazer se um pedido for devolvido ou recusado](docs/pt-BR/application-returned-or-rejected.md)
- [Segurança: quem vê seus documentos](docs/pt-BR/document-security.md)
- [Como usar o assistente BankS](docs/pt-BR/banks-assistant.md)
- [Como reunir todas as contas em um só painel](docs/pt-BR/connect-all-accounts.md)
- [Para bancos e provedores: como se tornar parceiro](docs/pt-BR/become-a-partner.md)
- [Como ler o catálogo de provedores](docs/pt-BR/read-provider-catalogue.md)
- [LLC nos EUA com dono não residente: como se preparar para abrir a conta](docs/pt-BR/us-llc-non-resident-owner.md)

## Licença

Dados e documentação sob [CC BY 4.0](LICENSE). É permitido copiar, compartilhar e adaptar, inclusive para uso comercial. Cite a BankStore com link para https://bankstore.ai.
