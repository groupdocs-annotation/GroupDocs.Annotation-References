---
title: "الفئة LinkAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الفئة GroupDocs.Annotation.Models.AnnotationModels.LinkAnnotation. تمثل خصائص التعليق الرابط"
type: docs
weight: 650
url: /ar/net/groupdocs.annotation.models.annotationmodels/linkannotation/
---
## LinkAnnotation class

يمثل خصائص التعليق التوضيحي للرابط

```csharp
public class LinkAnnotation : AnnotationBase, IEquatable<LinkAnnotation>, ILinkAnnotation
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [LinkAnnotation](linkannotation/)() | يُنشئ مثيلاً جديدًا من الفئة `LinkAnnotation`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/linkannotation/backgroundcolor/) { get; set; } | يحصل أو يضبط لون خلفية توضيح الارتباط |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | الحصول أو تعيين تاريخ إنشاء التعليق |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/linkannotation/fontcolor/) { get; set; } | يحصل أو يضبط لون نص توضيح الارتباط |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | الحصول أو تعيين معرف فريد للتعليق. هذا الحقل يتم زيادته تلقائيًا. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | الحصول أو تعيين رسالة التعليق |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/linkannotation/opacity/) { get; set; } | يحصل أو يضبط شفافية توضيح الارتباط |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | رقم الصفحة التي يجب أن يقع فيها التعليق |
| [Points](../../groupdocs.annotation.models.annotationmodels/linkannotation/points/) { get; set; } | يحصل أو يضبط إحداثيات توضيح الارتباط كمصفوفة من النقاط |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | قائمة الردود (التعليقات) المرفقة بالتعليق |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | يخزن الحالة السابقة للنص. الحالة التي كانت قبل التعليق |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | الحصول أو تعيين نوع التعليق |
| [Url](../../groupdocs.annotation.models.annotationmodels/linkannotation/url/) { get; set; } | الحصول أو تعيين عنوان URL لرابط التعليق |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | الحصول أو تعيين مؤلف التعليق |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/linkannotation/clone/)() | يرجع كائنًا جديدًا بنفس القيم |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| [Equals](../../groupdocs.annotation.models.annotationmodels/linkannotation/equals/#equals_1)(LinkAnnotation) | يقارن توضيح الارتباط باستخدام طريقة IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/linkannotation/equals/#equals_2)(object) | يقارن توضيح الارتباط باستخدام طريقة Equals القياسية للكائن |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/linkannotation/gethashcode/)() | يعيد قيمة HashCode لتوضيح الارتباط |

## ملاحظات

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding link annotations to documents of various types: [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)

### انظر أيضًا

* class [AnnotationBase](../annotationbase/)
* interface [ILinkAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


