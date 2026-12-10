---
title: "FileType"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "关于文件的信息，例如类型扩展等。"
type: docs
weight: 11
url: /zh/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

有关文件的信息，例如类型、扩展名等。
## 字段

| 字段 | 描述 |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | 未知。 |
| [DOC](#DOC) | Microsoft Word 格式。 |
| [DOCX](#DOCX) | Microsoft Word Open XML 格式。 |
| [DOCM](#DOCM) | Microsoft Word 2007 宏文件。 |
| [DOT](#DOT) | Microsoft Word 文档模板。 |
| [DOTX](#DOTX) | Microsoft Word 模板。 |
| [DOTM](#DOTM) | Microsoft Word 启用宏的文档模板。 |
| [RTF](#RTF) | 富文本格式文件。 |
| [ODT](#ODT) | Open Document 文本。 |
| [XLS](#XLS) | Microsoft Excel 电子表格格式。 |
| [XLSX](#XLSX) | Microsoft Excel Open XML 电子表格。 |
| [XLSM](#XLSM) | Microsoft Excel 电子表格宏格式 |
| [XLSB](#XLSB) | Excel 二进制文件格式 |
| [ODS](#ODS) | OpenDocument 电子表格文档格式 |
| [PPT](#PPT) | Microsoft PowerPoint 演示文稿。 |
| [PPTX](#PPTX) | Microsoft PowerPoint Open XML 演示文稿。 |
| [PPS](#PPS) | Microsoft PowerPoint 幻灯片放映（旧版）。 |
| [PPSX](#PPSX) | Microsoft PowerPoint 幻灯片放映。 |
| [ODP](#ODP) | Open Document 演示文稿。 |
| [TIF](#TIF) | 标记图像文件。 |
| [TIFF](#TIFF) | 标记图像文件格式 |
| [JPEG](#JPEG) | 联合图像专家组。 |
| [JPG](#JPG) | 联合图像专家组。 |
| [PNG](#PNG) | 可移植网络图形文件。 |
| [BMP](#BMP) | 位图图像文件。 |
| [DWG](#DWG) | AutoCAD 绘图数据库文件。 |
| [DXF](#DXF) | 绘图交换格式文件。 |
| [PDF](#PDF) | Adobe 可移植文档格式。 |
| [HTM](#HTM) | 超文本标记语言文件。 |
| [HTML](#HTML) | 超文本标记语言文件。 |
| [EML](#EML) | MIME 标准中的文件。 |
| [EMLX](#EMLX) | Apple 的 Mail.app 程序文件格式。 |
| [VSD](#VSD) | Microsoft Visio VSD 二进制格式。 |
| [VSDX](#VSDX) | Microsoft Visio 2013 VSDX 文件格式。 |
| [VSDM](#VSDM) | Microsoft Visio 启用宏的绘图。 |
| [VSS](#VSS) | Microsoft Visio 模板文件。 |
| [VSX](#VSX) | Microsoft Visio 模板 XML 文件。 |
| [VSSX](#VSSX) | Microsoft Visio 模板文件。 |
| [VST](#VST) | Microsoft Visio VST 二进制模板格式。 |
| [VSTM](#VSTM) | Microsoft Visio 启用宏的绘图模板。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | 根据文件名或扩展名返回 FileType。 |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | 获取受支持的文件类型枚举。 |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | 文件格式 |
| [getExtension()](#getExtension--) | 文件扩展名 |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | 文件类型等价性检查。 |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | 运算符重载。 |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | 运算符重载。 |
| [toString()](#toString--) | 返回表示文件类型的字符串。 |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


未知。

### DOC {#DOC}
```
public static final FileType DOC
```


Microsoft Word 格式。

### DOCX {#DOCX}
```
public static final FileType DOCX
```


Microsoft Word Open XML 格式。

### DOCM {#DOCM}
```
public static final FileType DOCM
```


Microsoft Word 2007 宏文件。

### DOT {#DOT}
```
public static final FileType DOT
```


Microsoft Word 文档模板。

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Microsoft Word 模板。

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Microsoft Word 启用宏的文档模板。

### RTF {#RTF}
```
public static final FileType RTF
```


富文本格式文件。

### ODT {#ODT}
```
public static final FileType ODT
```


Open Document 文本。

### XLS {#XLS}
```
public static final FileType XLS
```


Microsoft Excel 电子表格格式。

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Microsoft Excel Open XML 电子表格。

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Microsoft Excel 电子表格宏格式

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Excel 二进制文件格式

### ODS {#ODS}
```
public static final FileType ODS
```


OpenDocument 电子表格文档格式

### PPT {#PPT}
```
public static final FileType PPT
```


Microsoft PowerPoint 演示文稿。

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Microsoft PowerPoint Open XML 演示文稿。

### PPS {#PPS}
```
public static final FileType PPS
```


Microsoft PowerPoint 幻灯片放映（旧版）。

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Microsoft PowerPoint 幻灯片放映。

### ODP {#ODP}
```
public static final FileType ODP
```


Open Document 演示文稿。

### TIF {#TIF}
```
public static final FileType TIF
```


标记图像文件。

### TIFF {#TIFF}
```
public static final FileType TIFF
```


标记图像文件格式

### JPEG {#JPEG}
```
public static final FileType JPEG
```


联合图像专家组。

### JPG {#JPG}
```
public static final FileType JPG
```


联合图像专家组。

### PNG {#PNG}
```
public static final FileType PNG
```


可移植网络图形文件。

### BMP {#BMP}
```
public static final FileType BMP
```


位图图像文件。

### DWG {#DWG}
```
public static final FileType DWG
```


AutoCAD 绘图数据库文件。

### DXF {#DXF}
```
public static final FileType DXF
```


绘图交换格式文件。

### PDF {#PDF}
```
public static final FileType PDF
```


Adobe 可移植文档格式。

### HTM {#HTM}
```
public static final FileType HTM
```


超文本标记语言文件。

### HTML {#HTML}
```
public static final FileType HTML
```


超文本标记语言文件。

### EML {#EML}
```
public static final FileType EML
```


MIME 标准中的文件。

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Apple 的 Mail.app 程序文件格式。

### VSD {#VSD}
```
public static final FileType VSD
```


Microsoft Visio VSD 二进制格式。

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Microsoft Visio 2013 VSDX 文件格式。

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Microsoft Visio 启用宏的绘图。

### VSS {#VSS}
```
public static final FileType VSS
```


Microsoft Visio 模板文件。

### VSX {#VSX}
```
public static final FileType VSX
```


Microsoft Visio 模板 XML 文件。

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Microsoft Visio 模板文件。

### VST {#VST}
```
public static final FileType VST
```


Microsoft Visio VST 二进制模板格式。

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Microsoft Visio 启用宏的绘图模板。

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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 名称 | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


根据文件名或扩展名返回 FileType。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | 文件名或文件扩展名。 |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


获取受支持的文件类型枚举。

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - FileType 的枚举。
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


文件格式

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


文件扩展名

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


文件类型等价性检查。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | FileType 对象。 |

**Returns:**
boolean - 如果文件类型等价则为 True，否则为 false。
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


运算符重载。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | 左侧文件类型。 |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | 右侧文件类型。 |

**Returns:**
boolean - 如果文件类型等价则为 True，否则为 false。
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


运算符重载。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | 左侧文件类型。 |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | 右侧文件类型。 |

**Returns:**
boolean - 如果文件类型不同则为 True，否则为 false。
### toString() {#toString--}
```
public String toString()
```


返回表示文件类型的字符串。

**Returns:**
java.lang.String - 表示文件类型的字符串。
