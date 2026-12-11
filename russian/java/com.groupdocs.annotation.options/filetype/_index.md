---
title: "FileType"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Информация о файле, такая как расширение типа и т.д."
type: docs
weight: 11
url: /ru/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

Информация о файле, например тип, расширение и т.д.
## Поля

| Поле | Описание |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | Неизвестно. |
| [DOC](#DOC) | Формат Microsoft Word. |
| [DOCX](#DOCX) | Формат Microsoft Word Open XML. |
| [DOCM](#DOCM) | Файл макросов Microsoft Word 2007. |
| [DOT](#DOT) | Шаблон документа Microsoft Word. |
| [DOTX](#DOTX) | Шаблон Microsoft Word. |
| [DOTM](#DOTM) | Шаблон документа Microsoft Word с поддержкой макросов. |
| [RTF](#RTF) | Файл в формате Rich Text Format. |
| [ODT](#ODT) | Текстовый документ Open Document. |
| [XLS](#XLS) | Формат электронной таблицы Microsoft Excel. |
| [XLSX](#XLSX) | Электронная таблица Microsoft Excel Open XML. |
| [XLSM](#XLSM) | Формат макросов электронной таблицы Microsoft Excel |
| [XLSB](#XLSB) | Бинарный формат файла Excel |
| [ODS](#ODS) | Формат документа электронной таблицы OpenDocument |
| [PPT](#PPT) | Презентация Microsoft PowerPoint. |
| [PPTX](#PPTX) | Презентация Microsoft PowerPoint Open XML. |
| [PPS](#PPS) | Слайд-шоу Microsoft PowerPoint (устаревшее). |
| [PPSX](#PPSX) | Слайд-шоу Microsoft PowerPoint. |
| [ODP](#ODP) | Презентация Open Document. |
| [TIF](#TIF) | Файл Tagged Image. |
| [TIFF](#TIFF) | Формат файла Tagged Image |
| [JPEG](#JPEG) | Joint Photographic Experts Group. |
| [JPG](#JPG) | Joint Photographic Experts Group. |
| [PNG](#PNG) | Файл Portable Network Graphic. |
| [BMP](#BMP) | Файл Bitmap Image. |
| [DWG](#DWG) | Файл базы данных чертежей AutoCAD. |
| [DXF](#DXF) | Файл формата обмена чертежами. |
| [PDF](#PDF) | Формат Adobe Portable Document. |
| [HTM](#HTM) | Файл Hypertext Markup Language. |
| [HTML](#HTML) | Файл Hypertext Markup Language. |
| [EML](#EML) | Файл в стандарте MIME. |
| [EMLX](#EMLX) | Формат файла программы Apple Mail.app. |
| [VSD](#VSD) | Бинарный формат VSD Microsoft Visio. |
| [VSDX](#VSDX) | Формат файла VSDX Microsoft Visio 2013. |
| [VSDM](#VSDM) | Рисунок с поддержкой макросов Microsoft Visio. |
| [VSS](#VSS) | Файл шаблона Microsoft Visio. |
| [VSX](#VSX) | XML‑файл шаблона Microsoft Visio. |
| [VSSX](#VSSX) | Файл шаблона Microsoft Visio. |
| [VST](#VST) | Бинарный формат шаблона VST Microsoft Visio. |
| [VSTM](#VSTM) | Шаблон рисунка с поддержкой макросов Microsoft Visio. |
## Методы

| Метод | Описание |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | Возвращает FileType на основе имени файла или расширения. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | Получить перечисление поддерживаемых типов файлов. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | Формат файла |
| [getExtension()](#getExtension--) | Расширение файла |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | Проверка эквивалентности типа файла. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Перегрузка оператора. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Перегрузка оператора. |
| [toString()](#toString--) | Возвращает строку, представляющую тип файла. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


Неизвестно.

### DOC {#DOC}
```
public static final FileType DOC
```


Формат Microsoft Word.

### DOCX {#DOCX}
```
public static final FileType DOCX
```


Формат Microsoft Word Open XML.

### DOCM {#DOCM}
```
public static final FileType DOCM
```


Файл макросов Microsoft Word 2007.

### DOT {#DOT}
```
public static final FileType DOT
```


Шаблон документа Microsoft Word.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Шаблон Microsoft Word.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Шаблон документа Microsoft Word с поддержкой макросов.

### RTF {#RTF}
```
public static final FileType RTF
```


Файл в формате Rich Text Format.

### ODT {#ODT}
```
public static final FileType ODT
```


Текстовый документ Open Document.

### XLS {#XLS}
```
public static final FileType XLS
```


Формат электронной таблицы Microsoft Excel.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Электронная таблица Microsoft Excel Open XML.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Формат макросов электронной таблицы Microsoft Excel

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Бинарный формат файла Excel

### ODS {#ODS}
```
public static final FileType ODS
```


Формат документа электронной таблицы OpenDocument

### PPT {#PPT}
```
public static final FileType PPT
```


Презентация Microsoft PowerPoint.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Презентация Microsoft PowerPoint Open XML.

### PPS {#PPS}
```
public static final FileType PPS
```


Слайд-шоу Microsoft PowerPoint (устаревшее).

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Слайд-шоу Microsoft PowerPoint.

### ODP {#ODP}
```
public static final FileType ODP
```


Презентация Open Document.

### TIF {#TIF}
```
public static final FileType TIF
```


Файл Tagged Image.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


Формат файла Tagged Image

### JPEG {#JPEG}
```
public static final FileType JPEG
```


Joint Photographic Experts Group.

### JPG {#JPG}
```
public static final FileType JPG
```


Joint Photographic Experts Group.

### PNG {#PNG}
```
public static final FileType PNG
```


Файл Portable Network Graphic.

### BMP {#BMP}
```
public static final FileType BMP
```


Файл Bitmap Image.

### DWG {#DWG}
```
public static final FileType DWG
```


Файл базы данных чертежей AutoCAD.

### DXF {#DXF}
```
public static final FileType DXF
```


Файл формата обмена чертежами.

### PDF {#PDF}
```
public static final FileType PDF
```


Формат Adobe Portable Document.

### HTM {#HTM}
```
public static final FileType HTM
```


Файл Hypertext Markup Language.

### HTML {#HTML}
```
public static final FileType HTML
```


Файл Hypertext Markup Language.

### EML {#EML}
```
public static final FileType EML
```


Файл в стандарте MIME.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Формат файла программы Apple Mail.app.

### VSD {#VSD}
```
public static final FileType VSD
```


Бинарный формат VSD Microsoft Visio.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Формат файла VSDX Microsoft Visio 2013.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Рисунок с поддержкой макросов Microsoft Visio.

### VSS {#VSS}
```
public static final FileType VSS
```


Файл шаблона Microsoft Visio.

### VSX {#VSX}
```
public static final FileType VSX
```


XML‑файл шаблона Microsoft Visio.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Файл шаблона Microsoft Visio.

### VST {#VST}
```
public static final FileType VST
```


Бинарный формат шаблона VST Microsoft Visio.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Шаблон рисунка с поддержкой макросов Microsoft Visio.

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
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


Возвращает FileType на основе имени файла или расширения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | Имя файла или расширение файла. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


Получить перечисление поддерживаемых типов файлов.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> — перечисление FileType.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


Формат файла

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


Расширение файла

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


Проверка эквивалентности типа файла.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | Объект FileType. |

**Returns:**
boolean — true, если типы файлов эквивалентны, false — иначе.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


Перегрузка оператора.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Левый тип файла. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Правый тип файла. |

**Returns:**
boolean — true, если типы файлов эквивалентны, false — иначе.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


Перегрузка оператора.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Левый тип файла. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Правый тип файла. |

**Returns:**
boolean - Истина, если типы файлов различаются, иначе ложь.
### toString() {#toString--}
```
public String toString()
```


Возвращает строку, представляющую тип файла.

**Returns:**
java.lang.String - Строка, представляющая тип файла.
