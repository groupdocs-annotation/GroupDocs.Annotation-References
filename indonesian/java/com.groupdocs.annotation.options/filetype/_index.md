---
title: "FileType"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Informasi tentang file seperti ekstensi tipe, dll."
type: docs
weight: 11
url: /id/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

Informasi tentang file, seperti tipe, ekstensi, dll.
## Bidang

| Bidang | Deskripsi |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | Tidak diketahui. |
| [DOC](#DOC) | Format Microsoft Word. |
| [DOCX](#DOCX) | Format Microsoft Word Open XML. |
| [DOCM](#DOCM) | File Makro Microsoft Word 2007. |
| [DOT](#DOT) | Template Dokumen Microsoft Word. |
| [DOTX](#DOTX) | Template Microsoft Word. |
| [DOTM](#DOTM) | Template Dokumen Macro-Enabled Microsoft Word. |
| [RTF](#RTF) | File Rich Text Format. |
| [ODT](#ODT) | Open Document Text. |
| [XLS](#XLS) | Format Spreadsheet Microsoft Excel. |
| [XLSX](#XLSX) | Microsoft Excel Open XML Spreadsheet. |
| [XLSM](#XLSM) | Microsoft Excel Spreadsheet Macros format |
| [XLSB](#XLSB) | Excel Binary File Format |
| [ODS](#ODS) | OpenDocument Spreadsheet Document format |
| [PPT](#PPT) | Presentasi Microsoft PowerPoint. |
| [PPTX](#PPTX) | Microsoft PowerPoint Open XML Presentation. |
| [PPS](#PPS) | Microsoft PowerPoint Slide Show (Legacy). |
| [PPSX](#PPSX) | Microsoft PowerPoint Slide Show. |
| [ODP](#ODP) | Open Document Presentation. |
| [TIF](#TIF) | Tagged Image File. |
| [TIFF](#TIFF) | Tagged Image File Format |
| [JPEG](#JPEG) | Joint Photographic Experts Group. |
| [JPG](#JPG) | Joint Photographic Experts Group. |
| [PNG](#PNG) | Portable Network Graphic File. |
| [BMP](#BMP) | Bitmap Image File. |
| [DWG](#DWG) | AutoCAD Drawing Database File. |
| [DXF](#DXF) | Drawing Exchange Format File. |
| [PDF](#PDF) | Adobe Portable Document format. |
| [HTM](#HTM) | Hypertext Markup Language File. |
| [HTML](#HTML) | Hypertext Markup Language File. |
| [EML](#EML) | File dalam standar MIME. |
| [EMLX](#EMLX) | Format berkas program Mail.app milik Apple. |
| [VSD](#VSD) | Format biner VSD Microsoft Visio. |
| [VSDX](#VSDX) | Format berkas VSDX Microsoft Visio 2013. |
| [VSDM](#VSDM) | Gambar dengan Makro yang Diaktifkan Microsoft Visio. |
| [VSS](#VSS) | Berkas Stencil Microsoft Visio. |
| [VSX](#VSX) | Berkas XML Stencil Microsoft Visio. |
| [VSSX](#VSSX) | Berkas Stencil Microsoft Visio. |
| [VST](#VST) | Format templat biner VST Microsoft Visio. |
| [VSTM](#VSTM) | Templat Gambar dengan Makro yang Diaktifkan Microsoft Visio. |
## Methods

| Method | Deskripsi |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | Kembalikan FileType berdasarkan nama berkas atau ekstensi. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | Dapatkan enumerasi tipe berkas yang didukung. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | Format berkas |
| [getExtension()](#getExtension--) | Ekstensi berkas |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | Pemeriksaan kesetaraan tipe berkas. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Overload operator. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Overload operator. |
| [toString()](#toString--) | Mengembalikan string yang mewakili tipe berkas. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


Tidak diketahui.

### DOC {#DOC}
```
public static final FileType DOC
```


Format Microsoft Word.

### DOCX {#DOCX}
```
public static final FileType DOCX
```


Format Microsoft Word Open XML.

### DOCM {#DOCM}
```
public static final FileType DOCM
```


File Makro Microsoft Word 2007.

### DOT {#DOT}
```
public static final FileType DOT
```


Template Dokumen Microsoft Word.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Template Microsoft Word.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Template Dokumen Macro-Enabled Microsoft Word.

### RTF {#RTF}
```
public static final FileType RTF
```


File Rich Text Format.

### ODT {#ODT}
```
public static final FileType ODT
```


Open Document Text.

### XLS {#XLS}
```
public static final FileType XLS
```


Format Spreadsheet Microsoft Excel.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Microsoft Excel Open XML Spreadsheet.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Microsoft Excel Spreadsheet Macros format

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Excel Binary File Format

### ODS {#ODS}
```
public static final FileType ODS
```


OpenDocument Spreadsheet Document format

### PPT {#PPT}
```
public static final FileType PPT
```


Presentasi Microsoft PowerPoint.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Microsoft PowerPoint Open XML Presentation.

### PPS {#PPS}
```
public static final FileType PPS
```


Microsoft PowerPoint Slide Show (Legacy).

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Microsoft PowerPoint Slide Show.

### ODP {#ODP}
```
public static final FileType ODP
```


Open Document Presentation.

### TIF {#TIF}
```
public static final FileType TIF
```


Tagged Image File.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


Tagged Image File Format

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


Portable Network Graphic File.

### BMP {#BMP}
```
public static final FileType BMP
```


Bitmap Image File.

### DWG {#DWG}
```
public static final FileType DWG
```


AutoCAD Drawing Database File.

### DXF {#DXF}
```
public static final FileType DXF
```


Drawing Exchange Format File.

### PDF {#PDF}
```
public static final FileType PDF
```


Adobe Portable Document format.

### HTM {#HTM}
```
public static final FileType HTM
```


Hypertext Markup Language File.

### HTML {#HTML}
```
public static final FileType HTML
```


Hypertext Markup Language File.

### EML {#EML}
```
public static final FileType EML
```


File dalam standar MIME.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Format berkas program Mail.app milik Apple.

### VSD {#VSD}
```
public static final FileType VSD
```


Format biner VSD Microsoft Visio.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Format berkas VSDX Microsoft Visio 2013.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Gambar dengan Makro yang Diaktifkan Microsoft Visio.

### VSS {#VSS}
```
public static final FileType VSS
```


Berkas Stencil Microsoft Visio.

### VSX {#VSX}
```
public static final FileType VSX
```


Berkas XML Stencil Microsoft Visio.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Berkas Stencil Microsoft Visio.

### VST {#VST}
```
public static final FileType VST
```


Format templat biner VST Microsoft Visio.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Templat Gambar dengan Makro yang Diaktifkan Microsoft Visio.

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
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| nama | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


Kembalikan FileType berdasarkan nama berkas atau ekstensi.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | Nama berkas atau ekstensi berkas. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


Dapatkan enumerasi tipe berkas yang didukung.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - Enumerasi FileType.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


Format berkas

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


Ekstensi berkas

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


Pemeriksaan kesetaraan tipe berkas.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | Objek FileType. |

**Returns:**
boolean - True jika tipe berkas setara, false jika tidak.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


Overload operator.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Tipe berkas kiri. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Tipe berkas kanan. |

**Returns:**
boolean - True jika tipe berkas setara, false jika tidak.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


Overload operator.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Tipe berkas kiri. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Tipe berkas kanan. |

**Returns:**
boolean - Benar jika tipe file berbeda, salah jika tidak.
### toString() {#toString--}
```
public String toString()
```


Mengembalikan string yang mewakili tipe berkas.

**Returns:**
java.lang.String - Sebuah string yang mewakili tipe file.
