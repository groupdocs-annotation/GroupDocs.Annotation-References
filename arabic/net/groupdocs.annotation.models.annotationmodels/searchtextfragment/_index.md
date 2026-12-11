---
title: "الفئة SearchTextFragment"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "GroupDocs.Annotation.Models.AnnotationModels.SearchTextFragment فئة. يمثل خصائص التعليق التوضيحي searchText"
type: docs
weight: 700
url: /ar/net/groupdocs.annotation.models.annotationmodels/searchtextfragment/
---
## SearchTextFragment class

يمثل خصائص التعليق التوضيحي لنص البحث

```csharp
public class SearchTextFragment : AnnotationBase, IEquatable<SearchTextFragment>, 
    ISerachTextFragment
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [SearchTextFragment](searchtextfragment/)() | يُنشئ مثيلًا جديدًا من الفئة `SearchTextFragment`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/backgroundcolor/) { get; set; } | الحصول أو تعيين لون خلفية النص |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | الحصول أو تعيين تاريخ إنشاء التعليق |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/fontcolor/) { get; set; } | الحصول أو تعيين لون النص |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/fontfamily/) { get; set; } | الحصول أو تعيين عائلة خط النص |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/fontsize/) { get; set; } | الحصول أو تعيين حجم النص |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | الحصول أو تعيين معرف فريد للتعليق. هذا الحقل يتم زيادته تلقائيًا. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | الحصول أو تعيين رسالة التعليق |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | رقم الصفحة التي يجب أن يقع فيها التعليق |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | قائمة الردود (التعليقات) المرفقة بالتعليق |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | يخزن الحالة السابقة للنص. الحالة التي كانت قبل التعليق |
| [Text](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/text/) { get; set; } | الحصول أو تعيين ما يجب العثور عليه |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | الحصول أو تعيين نوع التعليق |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | الحصول أو تعيين مؤلف التعليق |

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/clone/)() | يرجع كائنًا جديدًا بنفس القيم |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/equals/#equals_2)(object) | يقارن تعليقات نص البحث باستخدام طريقة Equals القياسية للكائن |
| [Equals](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/equals/#equals_1)(SearchTextFragment) | يقارن تعليقات نص البحث باستخدام طريقة IEquatable Equals |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/gethashcode/)() | يرجع قيمة HashCode لتعليق SearchText |

## ملاحظات

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding searchText annotations to documents of various types: [How to add searchText annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+searchText+annotation)

### انظر أيضًا

* class [AnnotationBase](../annotationbase/)
* interface [ISerachTextFragment](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iserachtextfragment/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


