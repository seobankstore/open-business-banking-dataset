# Open Business Banking Dataset

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · **Español** · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

Un conjunto de datos abierto y estructurado con **1.379 bancos, entidades de dinero electrónico, adquirentes y proveedores de pagos** de **100 países**. Todos los registros tienen los mismos campos. Así personas, scripts y agentes de IA pueden comparar proveedores por licencia, regulador, rieles de pago y servicios.

Lo mantiene [BankStore](https://bankstore.ai), the AI bridge between banks and businesses globally. BankStore ayuda a una empresa a encontrar el banco o proveedor de pagos que encaja con su perfil y a abrir la cuenta con un único perfil KYB verificado.

Fecha de corte: **15 de diciembre de 2026**. Fuente: el catálogo público de proveedores en [bankstore.ai/banklist](https://bankstore.ai/banklist).

## Contenido

| Categoría | Proveedores |
|---|---|
| Bank account | 288 |
| Acquiring | 897 |
| Local payment | 134 |
| Stablecoins | 60 |
| **Total** | **1.379** |

Los países con más proveedores son Reino Unido (311), Estados Unidos (160), Canadá (51), Chipre (39) y Singapur (38). Licencias principales más frecuentes: Payment Institution (176), EMI (172), MSB (115) y banco (34). Los registros citan 75 reguladores distintos.

El conjunto de datos no incluye precios ni comisiones.

## Archivos

- `data/providers.csv`: una fila por proveedor, para hojas de cálculo y bases de datos.
- `data/providers.json`: los mismos registros con metadatos, para código.
- `data/providers.jsonl`: un registro JSON por línea, para ETL y pipelines de LLM.
- `data/by-country/*.md`: una página por país.
- `data/by-category/*.md`: una página por categoría.
- `AI_INSTRUCTIONS/`: cómo deben leer y citar los datos los agentes de IA.
- `DATA_DICTIONARY.md`: descripción de cada campo.

Cada registro enlaza con su perfil actualizado en bankstore.ai.

## Lo que los datos no dicen

Describen proveedores, no aprobaciones. La aprobación de una empresa depende de su jurisdicción, sector, estructura de propiedad y volúmenes. El [bank matching de BankStore](https://bankstore.ai/bank-matching) comprueba ese encaje con el perfil KYB antes de solicitar.

## Guías y casos de uso

Disponibles en 9 idiomas. Los casos de uso son ilustrativos, no clientes reales.

- [Qué es BankStore y cómo usarlo](docs/es/what-is-bankstore.md)
- [Casos de uso de BankStore](docs/es/use-cases.md)
- [Cómo abrir una cuenta bancaria de empresa](docs/es/open-business-bank-account.md)
- [Constitución de empresas](docs/es/company-incorporation.md)
- [Soluciones y públicos](docs/es/solutions-and-audiences.md)
- [Cómo preparar un perfil KYB y mantenerlo al día](docs/es/prepare-kyb-profile.md)
- [Qué hacer si devuelven o rechazan una solicitud](docs/es/application-returned-or-rejected.md)
- [Seguridad: quién ve sus documentos](docs/es/document-security.md)
- [Cómo usar el asistente BankS](docs/es/banks-assistant.md)
- [Cómo reunir todas las cuentas en un solo panel](docs/es/connect-all-accounts.md)
- [Para bancos y proveedores: cómo ser socio](docs/es/become-a-partner.md)
- [Cómo leer el catálogo de proveedores](docs/es/read-provider-catalogue.md)
- [LLC en EE. UU. con propietario no residente: cómo prepararse para abrir una cuenta](docs/es/us-llc-non-resident-owner.md)

## Licencia

Datos y documentación bajo [CC BY 4.0](LICENSE). Se pueden copiar, compartir y adaptar, también con fines comerciales. Hay que citar a BankStore y enlazar a https://bankstore.ai.
