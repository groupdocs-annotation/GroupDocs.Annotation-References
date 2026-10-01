---
title: "FileType"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "معلومات حول الملف مثل امتداد النوع إلخ."
type: docs
weight: 11
url: /ar/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

معلومات حول الملف، مثل النوع، الامتداد، إلخ.
## الحقول

| حقل | الوصف |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | غير معروف. |
| [DOC](#DOC) | تنسيق Microsoft Word. |
| [DOCX](#DOCX) | تنسيق Microsoft Word Open XML. |
| [DOCM](#DOCM) | ملف ماكرو Microsoft Word 2007. |
| [DOT](#DOT) | Microsoft Word قالب المستند. |
| [DOTX](#DOTX) | Microsoft Word قالب. |
| [DOTM](#DOTM) | Microsoft Word قالب المستند المدعوم بالماكرو. |
| [RTF](#RTF) | ملف تنسيق النص الغني. |
| [ODT](#ODT) | نص المستند المفتوح. |
| [XLS](#XLS) | Microsoft Excel تنسيق جدول البيانات. |
| [XLSX](#XLSX) | Microsoft Excel جدول بيانات Open XML. |
| [XLSM](#XLSM) | Microsoft Excel تنسيق ماكرو جدول البيانات |
| [XLSB](#XLSB) | تنسيق ملف Excel الثنائي |
| [ODS](#ODS) | تنسيق مستند جدول بيانات OpenDocument |
| [PPT](#PPT) | Microsoft PowerPoint عرض تقديمي. |
| [PPTX](#PPTX) | Microsoft PowerPoint عرض Open XML. |
| [PPS](#PPS) | Microsoft PowerPoint عرض شرائح (قديم). |
| [PPSX](#PPSX) | Microsoft PowerPoint عرض شرائح. |
| [ODP](#ODP) | عرض المستند المفتوح. |
| [TIF](#TIF) | ملف صورة موسوم. |
| [TIFF](#TIFF) | تنسيق ملف صورة موسوم |
| [JPEG](#JPEG) | مجموعة الخبراء المشتركة للتصوير الفوتوغرافي. |
| [JPG](#JPG) | مجموعة الخبراء المشتركة للتصوير الفوتوغرافي. |
| [PNG](#PNG) | ملف رسومي شبكة محمول. |
| [BMP](#BMP) | ملف صورة نقطية. |
| [DWG](#DWG) | ملف قاعدة بيانات رسومات AutoCAD. |
| [DXF](#DXF) | ملف تنسيق تبادل الرسومات. |
| [PDF](#PDF) | تنسيق المستند المحمول من Adobe. |
| [HTM](#HTM) | ملف لغة الترميز الفائق. |
| [HTML](#HTML) | ملف لغة الترميز الفائق. |
| [EML](#EML) | ملف في معيار MIME. |
| [EMLX](#EMLX) | تنسيق ملف برنامج Mail.app الخاص بـ Apple. |
| [VSD](#VSD) | تنسيق ثنائي VSD لبرنامج Microsoft Visio. |
| [VSDX](#VSDX) | تنسيق ملف VSDX لبرنامج Microsoft Visio 2013. |
| [VSDM](#VSDM) | رسم مدعوم بالماكرو لبرنامج Microsoft Visio. |
| [VSS](#VSS) | ملف قالب (Stencil) لبرنامج Microsoft Visio. |
| [VSX](#VSX) | ملف XML لقالب (Stencil) لبرنامج Microsoft Visio. |
| [VSSX](#VSSX) | ملف قالب (Stencil) لبرنامج Microsoft Visio. |
| [VST](#VST) | تنسيق قالب ثنائي VST لبرنامج Microsoft Visio. |
| [VSTM](#VSTM) | قالب رسم مدعوم بالماكرو لبرنامج Microsoft Visio. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | إرجاع FileType بناءً على اسم الملف أو الامتداد. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | الحصول على تعداد أنواع الملفات المدعومة. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | تنسيق الملف |
| [getExtension()](#getExtension--) | امتداد الملف |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | التحقق من تكافؤ نوع الملف. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | إعادة تعريف المشغل. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | إعادة تعريف المشغل. |
| [toString()](#toString--) | يرجع سلسلة تمثل نوع الملف. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


غير معروف.

### DOC {#DOC}
```
public static final FileType DOC
```


تنسيق Microsoft Word.

### DOCX {#DOCX}
```
public static final FileType DOCX
```


تنسيق Microsoft Word Open XML.

### DOCM {#DOCM}
```
public static final FileType DOCM
```


ملف ماكرو Microsoft Word 2007.

### DOT {#DOT}
```
public static final FileType DOT
```


Microsoft Word قالب المستند.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Microsoft Word قالب.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Microsoft Word قالب المستند المدعوم بالماكرو.

### RTF {#RTF}
```
public static final FileType RTF
```


ملف تنسيق النص الغني.

### ODT {#ODT}
```
public static final FileType ODT
```


نص المستند المفتوح.

### XLS {#XLS}
```
public static final FileType XLS
```


Microsoft Excel تنسيق جدول البيانات.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Microsoft Excel جدول بيانات Open XML.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Microsoft Excel تنسيق ماكرو جدول البيانات

### XLSB {#XLSB}
```
public static final FileType XLSB
```


تنسيق ملف Excel الثنائي

### ODS {#ODS}
```
public static final FileType ODS
```


تنسيق مستند جدول بيانات OpenDocument

### PPT {#PPT}
```
public static final FileType PPT
```


Microsoft PowerPoint عرض تقديمي.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Microsoft PowerPoint عرض Open XML.

### PPS {#PPS}
```
public static final FileType PPS
```


Microsoft PowerPoint عرض شرائح (قديم).

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Microsoft PowerPoint عرض شرائح.

### ODP {#ODP}
```
public static final FileType ODP
```


عرض المستند المفتوح.

### TIF {#TIF}
```
public static final FileType TIF
```


ملف صورة موسوم.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


تنسيق ملف صورة موسوم

### JPEG {#JPEG}
```
public static final FileType JPEG
```


مجموعة الخبراء المشتركة للتصوير الفوتوغرافي.

### JPG {#JPG}
```
public static final FileType JPG
```


مجموعة الخبراء المشتركة للتصوير الفوتوغرافي.

### PNG {#PNG}
```
public static final FileType PNG
```


ملف رسومي شبكة محمول.

### BMP {#BMP}
```
public static final FileType BMP
```


ملف صورة نقطية.

### DWG {#DWG}
```
public static final FileType DWG
```


ملف قاعدة بيانات رسومات AutoCAD.

### DXF {#DXF}
```
public static final FileType DXF
```


ملف تنسيق تبادل الرسومات.

### PDF {#PDF}
```
public static final FileType PDF
```


تنسيق المستند المحمول من Adobe.

### HTM {#HTM}
```
public static final FileType HTM
```


ملف لغة الترميز الفائق.

### HTML {#HTML}
```
public static final FileType HTML
```


ملف لغة الترميز الفائق.

### EML {#EML}
```
public static final FileType EML
```


ملف في معيار MIME.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


تنسيق ملف برنامج Mail.app الخاص بـ Apple.

### VSD {#VSD}
```
public static final FileType VSD
```


تنسيق ثنائي VSD لبرنامج Microsoft Visio.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


تنسيق ملف VSDX لبرنامج Microsoft Visio 2013.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


رسم مدعوم بالماكرو لبرنامج Microsoft Visio.

### VSS {#VSS}
```
public static final FileType VSS
```


ملف قالب (Stencil) لبرنامج Microsoft Visio.

### VSX {#VSX}
```
public static final FileType VSX
```


ملف XML لقالب (Stencil) لبرنامج Microsoft Visio.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


ملف قالب (Stencil) لبرنامج Microsoft Visio.

### VST {#VST}
```
public static final FileType VST
```


تنسيق قالب ثنائي VST لبرنامج Microsoft Visio.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


قالب رسم مدعوم بالماكرو لبرنامج Microsoft Visio.

### values() {#values--}
```
public static FileType[] values()
```




**Returns:**
com.groupdocs.annotation.options.FileType[]
### valueOf(String name) {#valueOf-java.lang.String-}
```
public static FileType valueOf(String name)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| الاسم | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


إرجاع FileType بناءً على اسم الملف أو الامتداد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | اسم الملف أو امتداد الملف. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


الحصول على تعداد أنواع الملفات المدعومة.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - تعداد FileType.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


تنسيق الملف

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


امتداد الملف

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


التحقق من تكافؤ نوع الملف.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | كائن FileType. |

**Returns:**
boolean - صحيح إذا كانت أنواع الملفات متكافئة، خطأ إذا لم تكن كذلك.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


إعادة تعريف المشغل.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | نوع الملف الأيسر. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | نوع الملف الأيمن. |

**Returns:**
boolean - صحيح إذا كانت أنواع الملفات متكافئة، خطأ إذا لم تكن كذلك.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


إعادة تعريف المشغل.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | نوع الملف الأيسر. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | نوع الملف الأيمن. |

**Returns:**
boolean - صحيح إذا كانت أنواع الملفات مختلفة، خطأ إذا لم تكن كذلك.
### toString() {#toString--}
```
public String toString()
```


يرجع سلسلة تمثل نوع الملف.

**Returns:**
java.lang.String - سلسلة تمثل نوع الملف.
