---
title: "الفئة ReplacementAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "GroupDocs.Annotation.Models.AnnotationModels.ReplacementAnnotation فئة. يمثل خصائص تعليقات الاستبدال"
type: docs
weight: 680
url: /ar/net/groupdocs.annotation.models.annotationmodels/replacementannotation/
---
## ReplacementAnnotation class

يمثل خصائص التعليق التوضيحي للاستبدال

```csharp
public class ReplacementAnnotation : AnnotationBase, IEquatable<ReplacementAnnotation>, 
    IReplacementAnnotation
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [ReplacementAnnotation](replacementannotation/)() | يُنشئ مثلاً جديداً من الفئة `ReplacementAnnotation`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/replacementannotation/backgroundcolor/) { get; set; } | الحصول أو تعيين لون خلفية تعليقات الاستبدال |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | الحصول أو تعيين تاريخ إنشاء التعليق |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/replacementannotation/fontcolor/) { get; set; } | الحصول أو تعيين لون نص تعليقات الاستبدال |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/replacementannotation/fontsize/) { get; set; } | الحصول أو تعيين حجم نص تعليقات الاستبدال |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | الحصول أو تعيين معرف فريد للتعليق. هذا الحقل يتم زيادته تلقائيًا. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | الحصول أو تعيين رسالة التعليق |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/replacementannotation/opacity/) { get; set; } | الحصول أو تعيين شفافية تعليقات الاستبدال |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | رقم الصفحة التي يجب أن يقع فيها التعليق |
| [Points](../../groupdocs.annotation.models.annotationmodels/replacementannotation/points/) { get; set; } | الحصول أو تعيين مجموعة النقاط التي تصف المستطيلات التي تحتوي على نص |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | قائمة الردود (التعليقات) المرفقة بالتعليق |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | يخزن الحالة السابقة للنص. الحالة التي كانت قبل التعليق |
| [TextToReplace](../../groupdocs.annotation.models.annotationmodels/replacementannotation/texttoreplace/) { get; set; } | الحصول أو تعيين النص الذي سيتم استبداله بـ |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | الحصول أو تعيين نوع التعليق |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | الحصول أو تعيين مؤلف التعليق |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/replacementannotation/clone/)() | يرجع كائنًا جديدًا بنفس القيم |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/replacementannotation/equals/#equals_2)(object) | يقارن التعليق البديل باستخدام طريقة Equals القياسية للكائن |
| [Equals](../../groupdocs.annotation.models.annotationmodels/replacementannotation/equals/#equals_1)(ReplacementAnnotation) | يقارن التعليق البديل باستخدام طريقة Equals الخاصة بـ IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/replacementannotation/gethashcode/)() | يعيد قيمة HashCode للتعليق البديل |

## ملاحظات

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding replacement annotations to documents of various types: [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)

### انظر أيضًا

* class [AnnotationBase](../annotationbase/)
* interface [IReplacementAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ireplacementannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


