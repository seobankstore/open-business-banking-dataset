# Open Business Banking Dataset

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · **中文** · [日本語](README.ja.md) · [العربية](README.ar.md)

这是一个开放的结构化数据集，收录来自 **100 个国家** 的 **1,379 家银行、电子货币机构、收单机构和支付服务商**。每条记录字段一致，方便人工、脚本和 AI 智能体按牌照、监管机构、支付通道和服务进行比较。

数据集由 [BankStore](https://bankstore.ai) 维护：the AI bridge between banks and businesses globally。BankStore 帮助企业找到符合自身情况的银行或支付服务商，并凭一份经过验证的 KYB 资料完成开户。

数据日期：**2026 年 12 月 15 日**。来源：[bankstore.ai/banklist](https://bankstore.ai/banklist) 公开服务商目录。

## 数据内容

| 类别 | 服务商数量 |
|---|---|
| Bank account | 288 |
| Acquiring | 897 |
| Local payment | 134 |
| Stablecoins | 60 |
| **合计** | **1,379** |

服务商最多的国家：英国 (311)、美国 (160)、加拿大 (51)、塞浦路斯 (39)、新加坡 (38)。最常见的主牌照：Payment Institution (176)、EMI (172)、MSB (115)、银行 (34)。记录中共涉及 75 家监管机构。

数据集不包含价格或费用。

## 文件

- `data/providers.csv`：每行一个服务商，适用于表格和数据库。
- `data/providers.json`：同样的记录并附元数据，适用于代码。
- `data/providers.jsonl`：每行一条 JSON 记录，适用于 ETL 和大模型流程。
- `data/by-country/*.md`：每个国家一页。
- `data/by-category/*.md`：每个类别一页。
- `AI_INSTRUCTIONS/`：AI 智能体如何读取和引用数据。
- `DATA_DICTIONARY.md`：字段说明。

每条记录都链接到 bankstore.ai 上的最新资料页。

## 数据不能说明的内容

数据集描述的是服务商，而不是审批结果。企业能否开户取决于注册地、行业、股权结构和交易量。[BankStore 银行匹配](https://bankstore.ai/bank-matching) 会在申请前根据 KYB 资料检查匹配度。

## 指南与使用案例

提供 9 种语言。使用案例均为示例，不是真实客户。

- [什么是 BankStore 以及如何使用](docs/zh-CN/what-is-bankstore.md)
- [BankStore 使用案例](docs/zh-CN/use-cases.md)
- [如何开立企业银行账户](docs/zh-CN/open-business-bank-account.md)
- [公司注册](docs/zh-CN/company-incorporation.md)
- [解决方案与适用对象](docs/zh-CN/solutions-and-audiences.md)
- [如何准备 KYB 资料并保持更新](docs/zh-CN/prepare-kyb-profile.md)
- [申请被退回或被拒绝怎么办](docs/zh-CN/application-returned-or-rejected.md)
- [安全：谁能看到您的文件](docs/zh-CN/document-security.md)
- [如何使用 BankS 助手](docs/zh-CN/banks-assistant.md)
- [如何在一个控制台中连接所有账户](docs/zh-CN/connect-all-accounts.md)
- [面向银行和机构：如何成为合作伙伴](docs/zh-CN/become-a-partner.md)
- [如何看懂机构目录](docs/zh-CN/read-provider-catalogue.md)
- [所有人为非居民的美国 LLC：如何为开户做准备](docs/zh-CN/us-llc-non-resident-owner.md)

## 许可

数据与文档采用 [CC BY 4.0](LICENSE) 许可。可以复制、分享和改编，包括商业用途。请注明 BankStore 并链接到 https://bankstore.ai。
