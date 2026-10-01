---
title: "التعداد AnnotationType"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "التعداد GroupDocs.Annotation.Options.AnnotationType. تعداد يصف أنواع التعليقات المدعومة من قبل GroupDocs.Annotation لـ .NET"
type: docs
weight: 990
url: /ar/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

تعداد يصف أنواع التعليقات التوضيحية المدعومة من قبل GroupDocs.Annotation لـ .NET

```csharp
[Flags]
public enum AnnotationType
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| None | `0` | القيمة الافتراضية |
| Area | `2` | نوع التعليق المساحي الذي يبرز منطقة مستطيلة داخل صفحة المستند |
| Arrow | `4` | نوع التعليق الذي يرسم سهمًا على صفحة المستند |
| Distance | `8` | نوع التعليق الذي يقيس المسافة بين عناصر صفحة المستند |
| Ellipse | `10` | التعليق الشكل البيضاوي الذي يحدد أجزاء من محتوى المستند |
| Link | `20` | نوع التعليق الذي يمثل ارتباطًا تشعبيًا إلى مورد بعيد |
| Point | `40` | نوع التعليق النقطي الذي يضيف تعليقًا إلى أي مكان داخل صفحة المستند |
| Polyline | `80` | نوع التعليق المتعدد الخطوط الذي يسمح بإضافة أشكال رسم وخطوط حرة إلى صفحة المستند |
| ResourcesRedaction | `100` | نوع التعليق الذي يخفي المحتوى النصي خلف مستطيل أسود |
| TextField | `200` | نوع حقل النص التعليقي يمثل تعليقًا نصيًا داخل إطار ملون |
| TextHighlight | `400` | نوع التعليق الذي يبرز ويعلق على النص المحدد |
| TextRedaction | `800` | نوع التعليق الذي يملأ جزءًا من النص المحدد بمستطيل أسود. |
| TextReplacement | `1000` | نوع التعليق الذي يستبدل النص الأصلي بقطعة نصية أخرى مقدَّمة |
| TextStrikeout | `2000` | نوع التعليق الذي يضع علامة على قطعة النص بأسلوب شطب |
| TextUnderline | `4000` | نوع التعليق الذي يضع علامة على النص بأسلوب تسطير |
| Watermark | `8000` | نوع التعليق الذي يضيف علامة مائية نصية فوق صفحة المستند |
| Image | `10000` | نوع التعليق الذي يضيف تغطية صورة فوق محتوى صفحة المستند |
| Dropdown | `20000` | نوع المكوّن الذي يضيف مكوّن قائمة منسدلة لمستند PDF **only** |
| Checkbox | `21000` | نوع التعليق الذي يضيف مربع اختيار لمستند PDF |
| Button | `22000` | نوع التعليق الذي يضيف زرًا لمستند PDF |
| TextSquiggly | `2500` | نوع التعليق الذي يضيف خطًا متموجًا ويعلق على النص المحدد |
| SearchText | `2700` | نوع التعليق الذي يبحث عن قطعة نص في المستند |
| All | `7FFFFFFF` | الكل |

## ملاحظات

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### انظر أيضًا

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


