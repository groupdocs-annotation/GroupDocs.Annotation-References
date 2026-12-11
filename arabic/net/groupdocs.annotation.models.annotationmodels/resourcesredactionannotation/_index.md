---
title: "الفئة ResourcesRedactionAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "GroupDocs.Annotation.Models.AnnotationModels.ResourcesRedactionAnnotation فئة. يمثل خصائص تعليقات إخفاء الموارد"
type: docs
weight: 690
url: /ar/net/groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/
---
## ResourcesRedactionAnnotation class

يمثل خصائص التعليق التوضيحي لحجب الموارد

```csharp
public class ResourcesRedactionAnnotation : AnnotationBase, 
    IEquatable<ResourcesRedactionAnnotation>, IResourcesRedactionAnnotation
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [ResourcesRedactionAnnotation](resourcesredactionannotation/)() | يُنشئ مثلاً جديداً من الفئة `ResourcesRedactionAnnotation`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/box/) { get; set; } | الحصول أو تعيين موضع تعليقات إخفاء الموارد |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | الحصول أو تعيين تاريخ إنشاء التعليق |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | الحصول أو تعيين معرف فريد للتعليق. هذا الحقل يتم زيادته تلقائيًا. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | الحصول أو تعيين رسالة التعليق |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | رقم الصفحة التي يجب أن يقع فيها التعليق |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | قائمة الردود (التعليقات) المرفقة بالتعليق |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | يخزن الحالة السابقة للنص. الحالة التي كانت قبل التعليق |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | الحصول أو تعيين نوع التعليق |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | الحصول أو تعيين مؤلف التعليق |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/clone/)() | يرجع كائنًا جديدًا بنفس القيم |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/equals/#equals_2)(object) | يقارن تعليقات إخفاء الموارد باستخدام طريقة Equals القياسية للكائن |
| [Equals](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/equals/#equals_1)(ResourcesRedactionAnnotation) | يقارن تعليقات إخفاء الموارد باستخدام طريقة IEquatable Equals |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/gethashcode/)() | يرجع HashCode لتعليقات إخفاء الموارد |

## ملاحظات

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding resource redaction annotations to documents of various types: [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)

### انظر أيضًا

* class [AnnotationBase](../annotationbase/)
* interface [IResourcesRedactionAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iresourcesredactionannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


