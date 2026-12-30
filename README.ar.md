# Open Business Banking Dataset

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (BR)](README.pt-BR.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · **العربية**

<div dir="rtl">

مجموعة بيانات مفتوحة ومنظمة تضم **1,379 بنكًا ومؤسسة نقود إلكترونية وجهة استحواذ ومزود دفع** من **100 دولة**. لكل سجل الحقول نفسها، لذلك يمكن للأشخاص والبرامج ووكلاء الذكاء الاصطناعي مقارنة المزودين حسب الترخيص والجهة الرقابية وقنوات الدفع والخدمات.

تتولى [BankStore](https://bankstore.ai) صيانة هذه البيانات، وهي the AI bridge between banks and businesses globally. تساعد BankStore الشركة على إيجاد البنك أو مزود الدفع المناسب لملفها، ثم فتح الحساب بملف KYB واحد موثق.

تاريخ البيانات: **15 ديسمبر 2026**. المصدر: الكتالوج العام للمزودين على [bankstore.ai/banklist](https://bankstore.ai/banklist).

## المحتوى

| الفئة | عدد المزودين |
|---|---|
| Bank account | 288 |
| Acquiring | 897 |
| Local payment | 134 |
| Stablecoins | 60 |
| **المجموع** | **1,379** |

أكثر الدول من حيث عدد المزودين: المملكة المتحدة (311)، الولايات المتحدة (160)، كندا (51)، قبرص (39)، سنغافورة (38). وتضم الإمارات العربية المتحدة 36 مزودًا. أكثر التراخيص الرئيسية شيوعًا: Payment Institution (176)، EMI (172)، MSB (115)، بنك (34). وتذكر السجلات 75 جهة رقابية.

لا تتضمن البيانات أسعارًا أو رسومًا.

## الملفات

- `data/providers.csv`: صف لكل مزود، للجداول وقواعد البيانات.
- `data/providers.json`: السجلات نفسها مع بيانات وصفية، للبرمجة.
- `data/providers.jsonl`: سجل JSON في كل سطر، لعمليات ETL ونماذج اللغة.
- `data/by-country/*.md`: صفحة لكل دولة.
- `data/by-category/*.md`: صفحة لكل فئة.
- `AI_INSTRUCTIONS/`: كيف يقرأ وكلاء الذكاء الاصطناعي البيانات ويستشهدون بها.
- `DATA_DICTIONARY.md`: شرح كل حقل.

يرتبط كل سجل بصفحة المزود المحدثة على bankstore.ai.

## ما لا تقوله البيانات

تصف البيانات المزودين ولا تحدد قرارات القبول. يعتمد القبول على بلد التأسيس والقطاع وهيكل الملكية وحجم العمليات. تتحقق [خدمة مطابقة البنوك من BankStore](https://bankstore.ai/bank-matching) من هذا التوافق عبر ملف KYB قبل التقديم.

## الأدلة وحالات الاستخدام

متاحة بتسع لغات. حالات الاستخدام توضيحية وليست لعملاء حقيقيين.

- [ما هي BankStore وكيف تستخدمها](docs/ar/what-is-bankstore.md)
- [حالات استخدام BankStore](docs/ar/use-cases.md)
- [كيف تفتح حسابًا مصرفيًا للشركة](docs/ar/open-business-bank-account.md)
- [تأسيس الشركات](docs/ar/company-incorporation.md)
- [الحلول والفئات](docs/ar/solutions-and-audiences.md)
- [كيف تُعد ملف KYB وتبقيه محدّثًا](docs/ar/prepare-kyb-profile.md)
- [ماذا تفعل إذا أُعيد طلبك أو رُفض](docs/ar/application-returned-or-rejected.md)
- [الأمان: من يرى مستنداتك](docs/ar/document-security.md)
- [كيف تستخدم المساعد BankS](docs/ar/banks-assistant.md)
- [كيف تربط كل حساباتك في لوحة تحكم واحدة](docs/ar/connect-all-accounts.md)
- [للبنوك والمزودين: كيف تصبح شريكًا](docs/ar/become-a-partner.md)
- [كيف تقرأ دليل المزودين](docs/ar/read-provider-catalogue.md)
- [شركة LLC أمريكية يملكها غير مقيم: كيف تستعد لفتح الحساب](docs/ar/us-llc-non-resident-owner.md)

## الترخيص

البيانات والوثائق منشورة بترخيص [CC BY 4.0](LICENSE). يمكن نسخها ومشاركتها وتعديلها، بما في ذلك للاستخدام التجاري، مع ذكر BankStore ووضع رابط إلى https://bankstore.ai.

</div>
