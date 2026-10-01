---
title: "الفئة ButtonComponent"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الفئة GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.ButtonComponent. تمثّل خصائص الزر"
type: docs
weight: 800
url: /ar/net/groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
## ButtonComponent class

يمثل خصائص **Button**

```csharp
public class ButtonComponent : AnnotationBase, IButtonComponent, IEquatable<ButtonComponent>
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [ButtonComponent](buttoncomponent/)() | ينشئ مثيلاً جديداً للفئة `ButtonComponent`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [AlternateName](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/alternatename/) { get; set; } | يحصل أو يعيّن الاسم البديل للمكوّن. يُستخدم الاسم البديل كأداة تلميح الحقل في Adobe Acrobat. |
| [BorderColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/bordercolor/) { get; set; } | يحصل أو يعيّن لون حدود التعليق |
| [BorderWidth](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/borderwidth/) { get; set; } | يحصل أو يعيّن عرض حدود التعليق |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/box/) { get; set; } | يحصل أو يعيّن موضع المكوّن |
| [ButtonColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/buttoncolor/) { get; set; } | يحصل أو يضبط لون المكوّن |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | الحصول أو تعيين تاريخ إنشاء التعليق |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | الحصول أو تعيين معرف فريد للتعليق. هذا الحقل يتم زيادته تلقائيًا. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | الحصول أو تعيين رسالة التعليق |
| [NormalCaption](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/normalcaption/) { get; set; } | يحصل أو يضبط التسمية العادية للمكوّن |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | رقم الصفحة التي يجب أن يقع فيها التعليق |
| [PartialName](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/partialname/) { get; set; } | يحصل أو يضبط الاسم الجزئي للمكوّن |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/pencolor/) { get; set; } | يحصل أو يضبط لون القلم للمكوّن |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | قائمة الردود (التعليقات) المرفقة بالتعليق |
| [RolloverCaption](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/rollovercaption/) { get; set; } | يحصل أو يضبط تسمية التمرير للزر التي ستُعرض عندما يحرك المستخدم المؤشر إلى منطقته النشطة دون الضغط على زر الفأرة. |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | يخزن الحالة السابقة للنص. الحالة التي كانت قبل التعليق |
| [Style](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/style/) { get; set; } | يحصل أو يضبط حد التعليق |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | الحصول أو تعيين نوع التعليق |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | الحصول أو تعيين مؤلف التعليق |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/clone/)() | يعيد نسخة جديدة بنفس القيم |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/equals/#equals_1)(ButtonComponent) | يقارن مكوّنات الزر باستخدام طريقة IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/equals/#equals_2)(object) | يقارن مكوّنات الزر باستخدام طريقة Equals القياسية للكائن |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/gethashcode/)() | يعيد HashCode لمكوّن الزر |

## ملاحظات

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding button component to PDF: [How to add button component in C#](https://docs.groupdocs.com/display/annotationnet/Add+button+component)

### انظر أيضًا

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [IButtonComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


