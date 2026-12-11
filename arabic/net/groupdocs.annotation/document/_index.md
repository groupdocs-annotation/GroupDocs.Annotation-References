---
title: "الفئة Document"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "فئة GroupDocs.Annotation.Document. تمثّل خصائص مختلفة للمستند"
type: docs
weight: 50
url: /ar/net/groupdocs.annotation/document/
---
## Document class

يمثل خصائص المستندات المختلفة

```csharp
public class Document
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [Document](document/#constructor)(Stream) | يُنشئ مثيلًا جديدًا للفئة `Document`. |
| [Document](document/#constructor_1)(Stream, string) | يُنشئ مثيلًا جديدًا للفئة `Document`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Name](../../groupdocs.annotation/document/name/) { get; set; } | اسم المستند |
| [Password](../../groupdocs.annotation/document/password/) { get; } | كلمة مرور المستند |
| [Stream](../../groupdocs.annotation/document/stream/) { get; } | دفق المستند |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [AddImageToDocument](../../groupdocs.annotation/document/addimagetodocument/)(string, string, int, int) | تغيير جودة الصورة وإضافة الصورة إلى المستند |
| [GeneratePreview](../../groupdocs.annotation/document/generatepreview/)(PreviewOptions) | إنشاء معاينة لصفحات المستند (لقطات شاشة لكل صفحة). |
| [GetDocumentInfo](../../groupdocs.annotation/document/getdocumentinfo/)() | يحصل على معلومات حول المستند - نوع المستند وحجمه، عدد الصفحات والمعلومات التفصيلية عن كل صفحة. |

### انظر أيضًا

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


