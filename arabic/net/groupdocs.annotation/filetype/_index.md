---
title: "الفئة FileType"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الفئة GroupDocs.Annotation.FileType. معلومات حول الملف مثل نوع الامتداد وغيرها"
type: docs
weight: 130
url: /ar/net/groupdocs.annotation/filetype/
---
## FileType class

معلومات حول الملف، مثل النوع، الامتداد، إلخ.

```csharp
public sealed class FileType : IEquatable<FileType>
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| static [Bmp](../../groupdocs.annotation/filetype/bmp/) { get; } | ملف صورة Bitmap. |
| static [Doc](../../groupdocs.annotation/filetype/doc/) { get; } | تنسيق Microsoft Word. |
| static [Docm](../../groupdocs.annotation/filetype/docm/) { get; } | ملف ماكرو Microsoft Word 2007. |
| static [Docx](../../groupdocs.annotation/filetype/docx/) { get; } | تنسيق Microsoft Word Open XML. |
| static [Dot](../../groupdocs.annotation/filetype/dot/) { get; } | قالب مستند Microsoft Word. |
| static [Dotm](../../groupdocs.annotation/filetype/dotm/) { get; } | قالب مستند Microsoft Word مع تمكين الماكرو. |
| static [Dotx](../../groupdocs.annotation/filetype/dotx/) { get; } | Microsoft Word قالب. |
| static [Dwg](../../groupdocs.annotation/filetype/dwg/) { get; } | AutoCAD ملف قاعدة بيانات الرسم. |
| static [Dxf](../../groupdocs.annotation/filetype/dxf/) { get; } | ملف تنسيق تبادل الرسومات. |
| static [Eml](../../groupdocs.annotation/filetype/eml/) { get; } | ملف في معيار MIME. |
| static [Emlx](../../groupdocs.annotation/filetype/emlx/) { get; } | تنسيق ملف برنامج Mail.app الخاص بـ Apple. |
| static [Htm](../../groupdocs.annotation/filetype/htm/) { get; } | ملف لغة الترميز الفوقية. |
| static [Html](../../groupdocs.annotation/filetype/html/) { get; } | ملف لغة الترميز الفوقية. |
| static [Jpeg](../../groupdocs.annotation/filetype/jpeg/) { get; } | مجموعة الخبراء المشتركة للتصوير الفوتوغرافي. |
| static [Jpg](../../groupdocs.annotation/filetype/jpg/) { get; } | مجموعة الخبراء المشتركة للتصوير الفوتوغرافي. |
| static [Odp](../../groupdocs.annotation/filetype/odp/) { get; } | عرض مستند مفتوح. |
| static [Ods](../../groupdocs.annotation/filetype/ods/) { get; } | تنسيق مستند جدول البيانات OpenDocument |
| static [Odt](../../groupdocs.annotation/filetype/odt/) { get; } | نص مستند مفتوح. |
| static [Pdf](../../groupdocs.annotation/filetype/pdf/) { get; } | تنسيق المستند القابل للنقل Adobe. |
| static [Png](../../groupdocs.annotation/filetype/png/) { get; } | ملف الرسوميات الشبكية القابلة للنقل. |
| static [Pps](../../groupdocs.annotation/filetype/pps/) { get; } | عرض شرائح Microsoft PowerPoint (قديم). |
| static [Ppsx](../../groupdocs.annotation/filetype/ppsx/) { get; } | عرض شرائح Microsoft PowerPoint. |
| static [Ppt](../../groupdocs.annotation/filetype/ppt/) { get; } | عرض تقديمي Microsoft PowerPoint. |
| static [Pptx](../../groupdocs.annotation/filetype/pptx/) { get; } | عرض تقديمي Microsoft PowerPoint Open XML. |
| static [Rtf](../../groupdocs.annotation/filetype/rtf/) { get; } | ملف تنسيق النص الغني. |
| static [Tif](../../groupdocs.annotation/filetype/tif/) { get; } | ملف صورة معلم. |
| static [Tiff](../../groupdocs.annotation/filetype/tiff/) { get; } | تنسيق ملف صورة معلم |
| static [Unknown](../../groupdocs.annotation/filetype/unknown/) { get; } | غير معروف. |
| static [Vsd](../../groupdocs.annotation/filetype/vsd/) { get; } | تنسيق ثنائي Microsoft Visio VSD. |
| static [Vsdm](../../groupdocs.annotation/filetype/vsdm/) { get; } | رسم Microsoft Visio مع تمكين الماكرو. |
| static [Vsdx](../../groupdocs.annotation/filetype/vsdx/) { get; } | تنسيق ملف Microsoft Visio 2013 VSDX. |
| static [Vss](../../groupdocs.annotation/filetype/vss/) { get; } | ملف قالب Microsoft Visio. |
| static [Vssx](../../groupdocs.annotation/filetype/vssx/) { get; } | ملف قالب Microsoft Visio. |
| static [Vst](../../groupdocs.annotation/filetype/vst/) { get; } | تنسيق قالب ثنائي Microsoft Visio VST. |
| static [Vstm](../../groupdocs.annotation/filetype/vstm/) { get; } | قالب رسم تمكين الماكرو لبرنامج Microsoft Visio. |
| static [Vsx](../../groupdocs.annotation/filetype/vsx/) { get; } | ملف XML للستنسل في Microsoft Visio. |
| static [Xls](../../groupdocs.annotation/filetype/xls/) { get; } | تنسيق جدول بيانات Microsoft Excel. |
| static [Xlsb](../../groupdocs.annotation/filetype/xlsb/) { get; } | تنسيق ملف Excel الثنائي |
| static [Xlsm](../../groupdocs.annotation/filetype/xlsm/) { get; } | تنسيق ماكرو جدول بيانات Microsoft Excel |
| static [Xlsx](../../groupdocs.annotation/filetype/xlsx/) { get; } | جدول بيانات Microsoft Excel بصيغة Open XML. |
| [Extension](../../groupdocs.annotation/filetype/extension/) { get; } | امتداد الملف |
| [FileFormat](../../groupdocs.annotation/filetype/fileformat/) { get; } | تنسيق الملف |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [FromFileNameOrExtension](../../groupdocs.annotation/filetype/fromfilenameorextension/)(string) | إرجاع نوع الملف بناءً على اسم الملف أو الامتداد. |
| [Equals](../../groupdocs.annotation/filetype/equals/#equals)(FileType) | التحقق من تكافؤ نوع الملف. |
| override [Equals](../../groupdocs.annotation/filetype/equals/#equals_1)(object) | التحقق من التكافؤ مع الكائن. |
| override [GetHashCode](../../groupdocs.annotation/filetype/gethashcode/)() | الحصول على رمز التجزئة. |
| override [ToString](../../groupdocs.annotation/filetype/tostring/)() | يرجع سلسلة تمثل نوع الملف. |
| static [GetSupportedFileTypes](../../groupdocs.annotation/filetype/getsupportedfiletypes/)() | الحصول على تعداد أنواع الملفات المدعومة. |
| [operator ==](../../groupdocs.annotation/filetype/op_equality/) | تحميل المشغل. |
| [operator !=](../../groupdocs.annotation/filetype/op_inequality/) | تحميل المشغل. |

### انظر أيضًا

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


