---
title: "الفئة TextRedactionAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الفئة GroupDocs.Annotation.Models.AnnotationModels.TextRedactionAnnotation. تمثل خصائص التعليق الخاص بحذف النص"
type: docs
weight: 740
url: /ar/net/groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
## TextRedactionAnnotation class

يمثل خصائص التعليق التوضيحي لحجب النص

```csharp
public class TextRedactionAnnotation : AnnotationBase, IEquatable<TextRedactionAnnotation>, 
    ITextRedactionAnnotation
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [TextRedactionAnnotation](textredactionannotation/)() | يُنشئ مثيلاً جديدًا من الفئة `TextRedactionAnnotation`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | الحصول أو تعيين تاريخ إنشاء التعليق |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/fontcolor/) { get; set; } | يحصل أو يعيّن لون خط النص في التعليق الخاص بحذف النص |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | الحصول أو تعيين معرف فريد للتعليق. هذا الحقل يتم زيادته تلقائيًا. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | الحصول أو تعيين رسالة التعليق |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | رقم الصفحة التي يجب أن يقع فيها التعليق |
| [Points](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/points/) { get; set; } | الحصول أو تعيين مجموعة النقاط التي تصف المستطيلات التي تحتوي على نص |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | قائمة الردود (التعليقات) المرفقة بالتعليق |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | يخزن الحالة السابقة للنص. الحالة التي كانت قبل التعليق |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | الحصول أو تعيين نوع التعليق |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | الحصول أو تعيين مؤلف التعليق |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/clone/)() | يرجع كائنًا جديدًا بنفس القيم |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_2)(object) | يقارن التعليق الخاص بحذف النص باستخدام طريقة Equals القياسية للكائن |
| [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_1)(TextRedactionAnnotation) | يقارن التعليق الخاص بحذف النص باستخدام طريقة Equals الخاصة بـ IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/gethashcode/)() | يعيد قيمة HashCode للتعليق الخاص بحذف النص |

## ملاحظات

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding text redaction annotations to documents of various types: [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)

### انظر أيضًا

* class [AnnotationBase](../annotationbase/)
* interface [ITextRedactionAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


