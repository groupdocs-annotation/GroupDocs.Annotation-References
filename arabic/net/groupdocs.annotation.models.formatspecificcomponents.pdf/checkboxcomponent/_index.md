---
title: "الفئة CheckBoxComponent"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الفئة GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.CheckBoxComponent. تمثّل خصائص مربع الاختيار"
type: docs
weight: 810
url: /ar/net/groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
## CheckBoxComponent class

يمثل خصائص **CheckBox**

```csharp
public class CheckBoxComponent : AnnotationBase, ICheckBoxComponent, IEquatable<CheckBoxComponent>
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [CheckBoxComponent](checkboxcomponent/)() | يُهيئ مثيلًا جديدًا من الفئة `CheckBoxComponent`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/box/) { get; set; } | يحصل أو يعيّن موضع المكوّن |
| [Checked](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/checked/) { get; set; } | يحصل أو يضبط حالة التحديد للمكوّن |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | الحصول أو تعيين تاريخ إنشاء التعليق |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | الحصول أو تعيين معرف فريد للتعليق. هذا الحقل يتم زيادته تلقائيًا. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | الحصول أو تعيين رسالة التعليق |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | رقم الصفحة التي يجب أن يقع فيها التعليق |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/pencolor/) { get; set; } | يحصل أو يضبط لون المكوّن |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | قائمة الردود (التعليقات) المرفقة بالتعليق |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | يخزن الحالة السابقة للنص. الحالة التي كانت قبل التعليق |
| [Style](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/style/) { get; set; } | يحصل أو يضبط صندوق النمط |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | الحصول أو تعيين نوع التعليق |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | الحصول أو تعيين مؤلف التعليق |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/clone/)() | يعيد نسخة جديدة بنفس القيم |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/equals/#equals_1)(CheckBoxComponent) | يقارن مكوّنات مربع الاختيار باستخدام طريقة IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/equals/#equals_2)(object) | يقارن مكوّنات مربع الاختيار باستخدام طريقة Equals القياسية للكائن |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/gethashcode/)() | يعيد HashCode لمكوّن مربع الاختيار |

## ملاحظات

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding checkBox component to PDF: [How to add checkBox component in C#](https://docs.groupdocs.com/display/annotationnet/Add+dropdown+component)

### انظر أيضًا

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [ICheckBoxComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


