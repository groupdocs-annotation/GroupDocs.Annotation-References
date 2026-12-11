---
title: "الفئة ArrowAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الفئة GroupDocs.Annotation.Models.AnnotationModels.ArrowAnnotation. تمثل خصائص التعليق السهمي"
type: docs
weight: 220
url: /ar/net/groupdocs.annotation.models.annotationmodels/arrowannotation/
---
## ArrowAnnotation class

يمثل خصائص تعليق السهم

```csharp
public class ArrowAnnotation : AnnotationBase, IArrowAnnotation, IEquatable<ArrowAnnotation>
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [ArrowAnnotation](arrowannotation/)() | يُنشئ مثيلاً جديدًا من الفئة `ArrowAnnotation`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/arrowannotation/box/) { get; set; } | يحصل أو يعيّن موضع التعليق السهمي |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | الحصول أو تعيين تاريخ إنشاء التعليق |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | الحصول أو تعيين معرف فريد للتعليق. هذا الحقل يتم زيادته تلقائيًا. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | الحصول أو تعيين رسالة التعليق |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/arrowannotation/opacity/) { get; set; } | يحصل أو يعيّن شفافية التعليق السهمي |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | رقم الصفحة التي يجب أن يقع فيها التعليق |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/arrowannotation/pencolor/) { get; set; } | يحصل أو يعيّن لون قلم التعليق السهمي |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/arrowannotation/penstyle/) { get; set; } | يحصل أو يعيّن نمط قلم التعليق السهمي |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/arrowannotation/penwidth/) { get; set; } | يحصل أو يعيّن عرض قلم التعليق السهمي |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | قائمة الردود (التعليقات) المرفقة بالتعليق |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | يخزن الحالة السابقة للنص. الحالة التي كانت قبل التعليق |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | الحصول أو تعيين نوع التعليق |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | الحصول أو تعيين مؤلف التعليق |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/arrowannotation/clone/)() | يعيد مثيلاً جديدًا بنفس القيم |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| [Equals](../../groupdocs.annotation.models.annotationmodels/arrowannotation/equals/#equals_1)(ArrowAnnotation) | يقارن التعليق المساحي باستخدام طريقة Equals الخاصة بـ IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/arrowannotation/equals/#equals_2)(object) | يقارن التعليق السهمي باستخدام طريقة Equals القياسية للكائن |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/arrowannotation/gethashcode/)() | يعيد قيمة HashCode للتعليق السهمي |

## ملاحظات

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding arrow annotations to documents of various types: [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)

### انظر أيضًا

* class [AnnotationBase](../annotationbase/)
* interface [IArrowAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iarrowannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


