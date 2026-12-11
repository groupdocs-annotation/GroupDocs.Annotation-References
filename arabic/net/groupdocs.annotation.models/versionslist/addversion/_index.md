---
title: "VersionsList.AddVersion"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "VersionsList طريقة. إضافة قائمة الإشارات"
type: docs
weight: 40
url: /ar/net/groupdocs.annotation.models/versionslist/addversion/
---
## AddVersion(List&lt;AnnotationBase&gt;) {#addversion}

إضافة قائمة بالتعليقات التوضيحية.

```csharp
public void AddVersion(List<AnnotationBase> annotations)
```

| المعامل | النوع | الوصف |
| --- | --- | --- |
| annotations | List`1 | قائمة الإشارات لإضافتها. [`AnnotationBase`](../../../groupdocs.annotation.models.annotationmodels/annotationbase/) |

### انظر أيضًا

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)

---

## AddVersion(object, List&lt;AnnotationBase&gt;) {#addversion_1}

إضافة قائمة بالتعليقات التوضيحية لكل نسخة

```csharp
public void AddVersion(object newVersionKey, List<AnnotationBase> annotations)
```

| المعامل | النوع | الوصف |
| --- | --- | --- |
| newVersionKey | كائن | مفتاح الإصدار |
| الإشارات | List`1 | قائمة الإشارات |

### استثناءات

| استثناء | شرط |
| --- | --- |
| استثناء | يرمي استثناءً إذا كان مفتاح الإصدار موجودًا بالفعل |

### انظر أيضًا

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)


