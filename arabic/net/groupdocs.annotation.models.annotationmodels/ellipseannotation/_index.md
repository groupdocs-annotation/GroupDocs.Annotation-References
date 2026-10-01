---
title: "الفئة EllipseAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "GroupDocs.Annotation.Models.AnnotationModels.EllipseAnnotation فئة. تمثل خصائص تعليقات الشكل البيضاوي"
type: docs
weight: 240
url: /ar/net/groupdocs.annotation.models.annotationmodels/ellipseannotation/
---
## EllipseAnnotation class

يمثل خصائص تعليق القطع الناقص

```csharp
public class EllipseAnnotation : AnnotationBase, IEllipseAnnotation, IEquatable<EllipseAnnotation>
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [EllipseAnnotation](ellipseannotation/)() | يُهيئ نسخة جديدة من الفئة `EllipseAnnotation`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/backgroundcolor/) { get; set; } | يحصل أو يضبط لون خلفية تعليقات الشكل البيضاوي |
| [Box](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/box/) { get; set; } | يحصل أو يضبط موضع تعليقات الشكل البيضاوي |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | الحصول أو تعيين تاريخ إنشاء التعليق |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | الحصول أو تعيين معرف فريد للتعليق. هذا الحقل يتم زيادته تلقائيًا. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | الحصول أو تعيين رسالة التعليق |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/opacity/) { get; set; } | الحصول أو تعيين شفافية التعليق |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | رقم الصفحة التي يجب أن يقع فيها التعليق |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/pencolor/) { get; set; } | يحصل أو يضبط لون قلم تعليقات الشكل البيضاوي |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/penstyle/) { get; set; } | يحصل أو يضبط نمط قلم تعليقات الشكل البيضاوي |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/penwidth/) { get; set; } | يحصل أو يضبط عرض قلم تعليقات الشكل البيضاوي |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | قائمة الردود (التعليقات) المرفقة بالتعليق |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | يخزن الحالة السابقة للنص. الحالة التي كانت قبل التعليق |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | الحصول أو تعيين نوع التعليق |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | الحصول أو تعيين مؤلف التعليق |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/clone/)() | يرجع كائنًا جديدًا بنفس القيم |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| [Equals](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/equals/#equals_1)(EllipseAnnotation) | يقارن تعليقات الشكل البيضاوي باستخدام طريقة Equals من IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/equals/#equals_2)(object) | يقارن تعليقات الشكل البيضاوي باستخدام طريقة Equals القياسية للكائن |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/gethashcode/)() | يعيد قيمة HashCode لتعليق الشكل البيضاوي |

## ملاحظات

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding ellipse annotations to documents of various types: [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)

### انظر أيضًا

* class [AnnotationBase](../annotationbase/)
* interface [IEllipseAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iellipseannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


