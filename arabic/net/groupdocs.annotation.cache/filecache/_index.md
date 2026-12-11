---
title: "الفئة FileCache"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الفئة GroupDocs.Annotation.Cache.FileCache. الفئة التي تسمح بالعمل مع ذاكرة التخزين المؤقت المحلية على القرص"
type: docs
weight: 30
url: /ar/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

فئة تسمح بالعمل مع التخزين المؤقت المحلي على القرص.

```csharp
public class FileCache : ICache
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [FileCache](filecache/#constructor)() | يُنشئ مثلاً جديداً من الفئة `FileCache`. |
| [FileCache](filecache/#constructor_1)(string) | يُنشئ مثلاً جديداً من الفئة `FileCache`. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | يرجع جميع أسماء الملفات التي تحتوي على الفلتر في اسم الملف. |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | يسلسِل البيانات إلى القرص المحلي. |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | يفك تسلسل البيانات المرتبطة بهذا المفتاح إذا كانت موجودة. |

### انظر أيضًا

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


