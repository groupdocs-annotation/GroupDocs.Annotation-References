---
title: "الفئة StrikeoutAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الفئة GroupDocs.Annotation.Models.AnnotationModels.StrikeoutAnnotation. تمثل خصائص التعليق التوضيحي المشطوب"
type: docs
weight: 720
url: /ar/net/groupdocs.annotation.models.annotationmodels/strikeoutannotation/
---
## StrikeoutAnnotation class

يمثل خصائص التعليق التوضيحي للخط المشطوب

```csharp
public class StrikeoutAnnotation : AnnotationBase, IEquatable<StrikeoutAnnotation>, 
    IStrikeoutAnnotation
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [StrikeoutAnnotation](strikeoutannotation/)() | يُهيئ نسخة جديدة من الفئة `StrikeoutAnnotation`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/backgroundcolor/) { get; set; } | يحصل أو يضبط لون خلفية نص التعليق التوضيحي المشطوب |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | الحصول أو تعيين تاريخ إنشاء التعليق |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/fontcolor/) { get; set; } | يحصل أو يضبط لون خط نص التعليق التوضيحي المشطوب |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | الحصول أو تعيين معرف فريد للتعليق. هذا الحقل يتم زيادته تلقائيًا. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | الحصول أو تعيين رسالة التعليق |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/opacity/) { get; set; } | يحصل أو يضبط شفافية التعليق التوضيحي المشطوب |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | رقم الصفحة التي يجب أن يقع فيها التعليق |
| [Points](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/points/) { get; set; } | الحصول أو تعيين مجموعة النقاط التي تصف المستطيلات التي تحتوي على نص |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | قائمة الردود (التعليقات) المرفقة بالتعليق |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | يخزن الحالة السابقة للنص. الحالة التي كانت قبل التعليق |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | الحصول أو تعيين نوع التعليق |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | الحصول أو تعيين مؤلف التعليق |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/clone/)() | يرجع كائنًا جديدًا بنفس القيم |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/equals/#equals_2)(object) | يقارن التعليق التوضيحي المشطوب باستخدام طريقة Equals القياسية للكائن |
| [Equals](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/equals/#equals_1)(StrikeoutAnnotation) | يقارن التعليق التوضيحي المشطوب باستخدام طريقة Equals من IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/gethashcode/)() | يعيد HashCode للتعليق التوضيحي المشطوب |

## ملاحظات

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding strikeout annotations to documents of various types: [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)

### انظر أيضًا

* class [AnnotationBase](../annotationbase/)
* interface [IStrikeoutAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/istrikeoutannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


