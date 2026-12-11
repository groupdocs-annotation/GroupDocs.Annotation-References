---
title: "الفئة Annotator"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الفئة GroupDocs.Annotation.Annotator. الفئة Annotator هي المكوّن المركزي في واجهة برمجة تطبيقات GroupDocs.Annotation المصممة لإدارة وتسهيل عملية التعليق على المستندات عبر صيغ متعددة. توفر واجهة مبسطة لتطبيق أنواع مختلفة من التعليقات، مما يجعلها الأداة الأساسية لدمج وظائف التعليق"
type: docs
weight: 10
url: /ar/net/groupdocs.annotation/annotator/
---
## Annotator class

الفئة 'Annotator' هي المكوّن المركزي لواجهة برمجة تطبيقات GroupDocs.Annotation، صُممت لإدارة وتسهيل عملية توضيح المستندات عبر صيغ مختلفة. توفر واجهة مبسطة لتطبيق أنواع متعددة من التوضيحات، مما يجعلها الأداة الأساسية لدمج وظائف التوضيح.

```csharp
public class Annotator : IDisposable
```

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | تهيئة فئة Annotator التي تقبل تدفق المستند |
| [Annotator](annotator/#constructor_4)(string) | تهيئة فئة Annotator التي تقبل مسار المستند |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | تهيئة فئة Annotator التي تقبل تدفق المستند والإعدادات |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | تهيئة فئة Annotator التي تقبل تدفق المستند والخيارات |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | تهيئة فئة Annotator التي تقبل مسار المستند والإعدادات |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | تهيئة فئة Annotator التي تقبل مسار المستند والخيارات |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | تهيئة فئة Annotator التي تقبل تدفق المستند، والخيارات، والإعدادات |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | تهيئة فئة Annotator التي تقبل مسار المستند، والخيارات، والإعدادات |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | يحتوي على معلومات متنوعة حول المستند الذي تم تحميله |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | عدد الصفحات المعالجة |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | يحدد زاوية دوران المستند |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | يضيف تعليقا إلى المستند |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | يضيف مجموعة من التعليقات التوضيحية إلى مستند. |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | تحرير |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | تصدير التعليقات من ملف XML. |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | يحصل على مجموعات من تعليقات المستند. |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | يحصل على مجموعة من تعليقات المستند حسب نوع التعليق. |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | احصل على التعليقات من الإصدارات. |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | احصل على الإصدارات. |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | استيراد التعليقات من المستند إلى ملف XML. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | يزيل التعليق من المستند. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | يزيل التعليق من قائمة التعليقات حسب المعرف. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | يزيل مجموعة من التعليقات من المستند. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | يزيل مجموعة من التعليقات من المستند باستخدام المعرفات المقدمة للتعليقات. |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات. |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات. |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات. |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات. |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات. |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات. |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | يحدّث تعليق المستند حسب المعرف. |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | يحدّث مجموعة تعليقات المستند عن طريق استبدال القائمة السابقة بأخرى جديدة |

## ملاحظات

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### انظر أيضًا

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


