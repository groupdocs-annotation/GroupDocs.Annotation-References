---
title: "FileType"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Information om filen såsom filtyp, filändelse etc."
type: docs
weight: 11
url: /sv/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

Information om filen, såsom typ, filändelse osv.
## Fält

| Fält | Beskrivning |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | Okänt. |
| [DOC](#DOC) | Microsoft Word-format. |
| [DOCX](#DOCX) | Microsoft Word Open XML-format. |
| [DOCM](#DOCM) | Microsoft Word 2007-makrofil. |
| [DOT](#DOT) | Microsoft Word-dokumentmall. |
| [DOTX](#DOTX) | Microsoft Word-mall. |
| [DOTM](#DOTM) | Microsoft Word-makroaktiverad dokumentmall. |
| [RTF](#RTF) | Rich Text Format-fil. |
| [ODT](#ODT) | Open Document Text. |
| [XLS](#XLS) | Microsoft Excel-kalkylbladsformat. |
| [XLSX](#XLSX) | Microsoft Excel Open XML-kalkylblad. |
| [XLSM](#XLSM) | Microsoft Excel-kalkylbladsmakronformat |
| [XLSB](#XLSB) | Excel binärfilformat |
| [ODS](#ODS) | OpenDocument Spreadsheet-dokumentformat |
| [PPT](#PPT) | Microsoft PowerPoint-presentation. |
| [PPTX](#PPTX) | Microsoft PowerPoint Open XML-presentation. |
| [PPS](#PPS) | Microsoft PowerPoint-bildspel (Legacy). |
| [PPSX](#PPSX) | Microsoft PowerPoint-bildspel. |
| [ODP](#ODP) | Open Document-presentation. |
| [TIF](#TIF) | Taggad bildfil. |
| [TIFF](#TIFF) | Taggad bildfilformat |
| [JPEG](#JPEG) | Joint Photographic Experts Group. |
| [JPG](#JPG) | Joint Photographic Experts Group. |
| [PNG](#PNG) | Portable Network Graphic-fil. |
| [BMP](#BMP) | Bitmap-bildfil. |
| [DWG](#DWG) | AutoCAD-ritningsdatabasfil. |
| [DXF](#DXF) | Drawing Exchange Format-fil. |
| [PDF](#PDF) | Adobe Portable Document-format. |
| [HTM](#HTM) | Hypertext Markup Language-fil. |
| [HTML](#HTML) | Hypertext Markup Language-fil. |
| [EML](#EML) | Fil i MIME-standarden. |
| [EMLX](#EMLX) | Apples Mail.app-programfilformat. |
| [VSD](#VSD) | Microsoft Visio VSD-binärformat. |
| [VSDX](#VSDX) | Microsoft Visio 2013 VSDX-filformat. |
| [VSDM](#VSDM) | Microsoft Visio makroaktiverad ritning. |
| [VSS](#VSS) | Microsoft Visio Stencil-fil. |
| [VSX](#VSX) | Microsoft Visio Stencil XML-fil. |
| [VSSX](#VSSX) | Microsoft Visio Stencil-fil. |
| [VST](#VST) | Microsoft Visio VST-binärt mallformat. |
| [VSTM](#VSTM) | Microsoft Visio makroaktiverad ritningsmall. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | Returnera FileType baserat på filnamn eller filändelse. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | Hämta uppräkning av stödda filtyper. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | Filformat |
| [getExtension()](#getExtension--) | Filändelse |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | Kontroll av filtypsekvivalens. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Operatoröverladdning. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Operatoröverladdning. |
| [toString()](#toString--) | Returnerar en sträng som representerar filtypen. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


Okänt.

### DOC {#DOC}
```
public static final FileType DOC
```


Microsoft Word-format.

### DOCX {#DOCX}
```
public static final FileType DOCX
```


Microsoft Word Open XML-format.

### DOCM {#DOCM}
```
public static final FileType DOCM
```


Microsoft Word 2007-makrofil.

### DOT {#DOT}
```
public static final FileType DOT
```


Microsoft Word-dokumentmall.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Microsoft Word-mall.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Microsoft Word-makroaktiverad dokumentmall.

### RTF {#RTF}
```
public static final FileType RTF
```


Rich Text Format-fil.

### ODT {#ODT}
```
public static final FileType ODT
```


Open Document Text.

### XLS {#XLS}
```
public static final FileType XLS
```


Microsoft Excel-kalkylbladsformat.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Microsoft Excel Open XML-kalkylblad.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Microsoft Excel-kalkylbladsmakronformat

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Excel binärfilformat

### ODS {#ODS}
```
public static final FileType ODS
```


OpenDocument Spreadsheet-dokumentformat

### PPT {#PPT}
```
public static final FileType PPT
```


Microsoft PowerPoint-presentation.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Microsoft PowerPoint Open XML-presentation.

### PPS {#PPS}
```
public static final FileType PPS
```


Microsoft PowerPoint-bildspel (Legacy).

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Microsoft PowerPoint-bildspel.

### ODP {#ODP}
```
public static final FileType ODP
```


Open Document-presentation.

### TIF {#TIF}
```
public static final FileType TIF
```


Taggad bildfil.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


Taggad bildfilformat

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


Portable Network Graphic-fil.

### BMP {#BMP}
```
public static final FileType BMP
```


Bitmap-bildfil.

### DWG {#DWG}
```
public static final FileType DWG
```


AutoCAD-ritningsdatabasfil.

### DXF {#DXF}
```
public static final FileType DXF
```


Drawing Exchange Format-fil.

### PDF {#PDF}
```
public static final FileType PDF
```


Adobe Portable Document-format.

### HTM {#HTM}
```
public static final FileType HTM
```


Hypertext Markup Language-fil.

### HTML {#HTML}
```
public static final FileType HTML
```


Hypertext Markup Language-fil.

### EML {#EML}
```
public static final FileType EML
```


Fil i MIME-standarden.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Apples Mail.app-programfilformat.

### VSD {#VSD}
```
public static final FileType VSD
```


Microsoft Visio VSD-binärformat.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Microsoft Visio 2013 VSDX-filformat.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Microsoft Visio makroaktiverad ritning.

### VSS {#VSS}
```
public static final FileType VSS
```


Microsoft Visio Stencil-fil.

### VSX {#VSX}
```
public static final FileType VSX
```


Microsoft Visio Stencil XML-fil.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Microsoft Visio Stencil-fil.

### VST {#VST}
```
public static final FileType VST
```


Microsoft Visio VST-binärt mallformat.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Microsoft Visio makroaktiverad ritningsmall.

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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


Returnera FileType baserat på filnamn eller filändelse.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | Filnamnet eller filändelsen. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


Hämta uppräkning av stödda filtyper.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - Uppräkning av FileType.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


Filformat

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


Filändelse

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


Kontroll av filtypsekvivalens.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | FileType-objekt. |

**Returns:**
boolean - Sant om filtyper är ekvivalenta, falskt annars.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


Operatoröverladdning.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Den vänstra filtypen. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Den högra filtypen. |

**Returns:**
boolean - Sant om filtyper är ekvivalenta, falskt annars.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


Operatoröverladdning.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Den vänstra filtypen. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Den högra filtypen. |

**Returns:**
boolean - Sant om filtyperna är olika, falskt annars.
### toString() {#toString--}
```
public String toString()
```


Returnerar en sträng som representerar filtypen.

**Returns:**
java.lang.String - En sträng som representerar filtypen.
