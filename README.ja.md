# Open Business Banking Dataset

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [中文](README.zh-CN.md) · **日本語** · [العربية](README.ar.md)

**100 か国** の **1,379 の銀行、電子マネー機関、アクワイアラー、決済事業者** を収録したオープンな構造化データセットです。すべてのレコードが同じ項目を持つため、人、スクリプト、AI エージェントがライセンス、規制当局、決済網、サービスで事業者を比較できます。

データセットは [BankStore](https://bankstore.ai)（the AI bridge between banks and businesses globally）が管理しています。BankStore は、企業のプロフィールに合う銀行や決済事業者を見つけ、検証済みの KYB プロフィール 1 つで口座開設まで進められるよう支援します。

データ時点：**2026 年 12 月 15 日**。出典：[bankstore.ai/banklist](https://bankstore.ai/banklist) の公開事業者カタログ。

## 内容

| カテゴリ | 事業者数 |
|---|---|
| Bank account | 288 |
| Acquiring | 897 |
| Local payment | 134 |
| Stablecoins | 60 |
| **合計** | **1,379** |

事業者が多い国は、英国 (311)、米国 (160)、カナダ (51)、キプロス (39)、シンガポール (38) です。主なライセンスは Payment Institution (176)、EMI (172)、MSB (115)、銀行 (34) です。レコードには 75 の規制当局が登場します。

価格や手数料は含まれていません。

## ファイル

- `data/providers.csv`：事業者ごとに 1 行。表計算ソフトやデータベース向け。
- `data/providers.json`：同じレコードとメタデータ。コード向け。
- `data/providers.jsonl`：1 行に 1 レコードの JSON。ETL や LLM パイプライン向け。
- `data/by-country/*.md`：国ごとのページ。
- `data/by-category/*.md`：カテゴリごとのページ。
- `AI_INSTRUCTIONS/`：AI エージェント向けの読み方と引用方法。
- `DATA_DICTIONARY.md`：各項目の説明。

各レコードは bankstore.ai 上の最新プロフィールにリンクしています。

## データが示さないこと

このデータは事業者を説明するもので、審査結果ではありません。審査は企業の所在地、業種、株主構成、取引量によって決まります。[BankStore のバンクマッチング](https://bankstore.ai/bank-matching) は、申請前に KYB プロフィールで適合度を確認します。

## ガイドと活用事例

9 言語で利用できます。活用事例は例示であり、実在の顧客ではありません。

- [BankStore とは何か、その使い方](docs/ja/what-is-bankstore.md)
- [BankStore の活用事例](docs/ja/use-cases.md)
- [法人口座の開設方法](docs/ja/open-business-bank-account.md)
- [会社設立](docs/ja/company-incorporation.md)
- [ソリューションと対象者](docs/ja/solutions-and-audiences.md)
- [KYB プロフィールの準備と更新の方法](docs/ja/prepare-kyb-profile.md)
- [申請が差し戻された場合、断られた場合の対応](docs/ja/application-returned-or-rejected.md)
- [セキュリティ：書類を見られるのは誰か](docs/ja/document-security.md)
- [アシスタント BankS の使い方](docs/ja/banks-assistant.md)
- [すべての口座を 1 つのダッシュボードにまとめる方法](docs/ja/connect-all-accounts.md)
- [銀行と事業者の方へ：パートナーになる方法](docs/ja/become-a-partner.md)
- [事業者カタログの読み方](docs/ja/read-provider-catalogue.md)
- [非居住者が所有する米国 LLC：口座開設の準備](docs/ja/us-llc-non-resident-owner.md)

## ライセンス

データとドキュメントは [CC BY 4.0](LICENSE) で公開しています。商用利用を含め、複製、共有、改変ができます。BankStore のクレジットと https://bankstore.ai へのリンクを記載してください。
