---
title: "الواجهة ICache"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الواجهة GroupDocs.Annotation.Cache.ICache. تحدد الطرق المطلوبة لتخزين ذاكرة التخزين المؤقت للمستند المرسوم وموارد المستند."
type: docs
weight: 40
url: /ar/net/groupdocs.annotation.cache/icache/
---
## ICache interface

يحدد الطرق المطلوبة لتخزين المستند المُصوَّر وتخزين موارد المستند.

```csharp
public interface ICache
```

## الطرق

| الاسم | الوصف |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | يرجع جميع المفاتيح التي تطابق الفلتر. |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | يدرج مدخلاً في ذاكرة التخزين المؤقت. |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | يحصل على المدخل المرتبط بهذا المفتاح إذا كان موجوداً. |

### انظر أيضًا

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


