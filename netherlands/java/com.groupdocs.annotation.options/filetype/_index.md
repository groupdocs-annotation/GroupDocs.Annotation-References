---
title: "FileType"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Informatie over het bestand, zoals type‑extensie enz."
type: docs
weight: 11
url: /nl/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

Informatie over het bestand, zoals type, extensie, enz.
## Velden

| Veld | Beschrijving |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | Onbekend. |
| [DOC](#DOC) | Microsoft Word‑formaat. |
| [DOCX](#DOCX) | Microsoft Word Open XML‑formaat. |
| [DOCM](#DOCM) | Microsoft Word 2007‑macro‑bestand. |
| [DOT](#DOT) | Microsoft Word Document-sjabloon. |
| [DOTX](#DOTX) | Microsoft Word-sjabloon. |
| [DOTM](#DOTM) | Microsoft Word macro-ingeschakeld document-sjabloon. |
| [RTF](#RTF) | Rich Text Format-bestand. |
| [ODT](#ODT) | Open Document-tekst. |
| [XLS](#XLS) | Microsoft Excel-werkbladformaat. |
| [XLSX](#XLSX) | Microsoft Excel Open XML-werkblad. |
| [XLSM](#XLSM) | Microsoft Excel-werkbladmacroformaat |
| [XLSB](#XLSB) | Excel-binair bestandformaat |
| [ODS](#ODS) | OpenDocument-werkbladdocumentformaat |
| [PPT](#PPT) | Microsoft PowerPoint-presentatie. |
| [PPTX](#PPTX) | Microsoft PowerPoint Open XML-presentatie. |
| [PPS](#PPS) | Microsoft PowerPoint-diavoorstelling (Legacy). |
| [PPSX](#PPSX) | Microsoft PowerPoint-diavoorstelling. |
| [ODP](#ODP) | Open Document-presentatie. |
| [TIF](#TIF) | Tagged Image-bestand. |
| [TIFF](#TIFF) | Tagged Image-bestandsformaat |
| [JPEG](#JPEG) | Joint Photographic Experts Group. |
| [JPG](#JPG) | Joint Photographic Experts Group. |
| [PNG](#PNG) | Portable Network Graphic-bestand. |
| [BMP](#BMP) | Bitmap-afbeeldingsbestand. |
| [DWG](#DWG) | AutoCAD-tekeningsdatabestand. |
| [DXF](#DXF) | Drawing Exchange Format-bestand. |
| [PDF](#PDF) | Adobe Portable Document-formaat. |
| [HTM](#HTM) | Hypertext Markup Language-bestand. |
| [HTML](#HTML) | Hypertext Markup Language-bestand. |
| [EML](#EML) | Bestand in de MIME-standaard. |
| [EMLX](#EMLX) | Bestandsformaat van het Apple Mail.app-programma. |
| [VSD](#VSD) | Microsoft Visio VSD binaire formaat. |
| [VSDX](#VSDX) | Microsoft Visio 2013 VSDX-bestandsformaat. |
| [VSDM](#VSDM) | Microsoft Visio macro-ingeschakelde tekening. |
| [VSS](#VSS) | Microsoft Visio stencilbestand. |
| [VSX](#VSX) | Microsoft Visio stencil XML-bestand. |
| [VSSX](#VSSX) | Microsoft Visio stencilbestand. |
| [VST](#VST) | Microsoft Visio VST binaire sjabloonformaat. |
| [VSTM](#VSTM) | Microsoft Visio macro-ingeschakelde tekening-sjabloon. |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | Retourneer FileType op basis van bestandsnaam of extensie. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | Haal ondersteunde bestandssoorten enumeratie op. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | Bestandsformaat |
| [getExtension()](#getExtension--) | Bestandsextensie |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | Controle op bestandssoort-equivalentie. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Operatoroverbelasting. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Operatoroverbelasting. |
| [toString()](#toString--) | Retourneert een string die het bestandstype weergeeft. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


Onbekend.

### DOC {#DOC}
```
public static final FileType DOC
```


Microsoft Word‑formaat.

### DOCX {#DOCX}
```
public static final FileType DOCX
```


Microsoft Word Open XML‑formaat.

### DOCM {#DOCM}
```
public static final FileType DOCM
```


Microsoft Word 2007‑macro‑bestand.

### DOT {#DOT}
```
public static final FileType DOT
```


Microsoft Word Document-sjabloon.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Microsoft Word-sjabloon.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Microsoft Word macro-ingeschakeld document-sjabloon.

### RTF {#RTF}
```
public static final FileType RTF
```


Rich Text Format-bestand.

### ODT {#ODT}
```
public static final FileType ODT
```


Open Document-tekst.

### XLS {#XLS}
```
public static final FileType XLS
```


Microsoft Excel-werkbladformaat.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Microsoft Excel Open XML-werkblad.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Microsoft Excel-werkbladmacroformaat

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Excel-binair bestandformaat

### ODS {#ODS}
```
public static final FileType ODS
```


OpenDocument-werkbladdocumentformaat

### PPT {#PPT}
```
public static final FileType PPT
```


Microsoft PowerPoint-presentatie.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Microsoft PowerPoint Open XML-presentatie.

### PPS {#PPS}
```
public static final FileType PPS
```


Microsoft PowerPoint-diavoorstelling (Legacy).

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Microsoft PowerPoint-diavoorstelling.

### ODP {#ODP}
```
public static final FileType ODP
```


Open Document-presentatie.

### TIF {#TIF}
```
public static final FileType TIF
```


Tagged Image-bestand.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


Tagged Image-bestandsformaat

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


Portable Network Graphic-bestand.

### BMP {#BMP}
```
public static final FileType BMP
```


Bitmap-afbeeldingsbestand.

### DWG {#DWG}
```
public static final FileType DWG
```


AutoCAD-tekeningsdatabestand.

### DXF {#DXF}
```
public static final FileType DXF
```


Drawing Exchange Format-bestand.

### PDF {#PDF}
```
public static final FileType PDF
```


Adobe Portable Document-formaat.

### HTM {#HTM}
```
public static final FileType HTM
```


Hypertext Markup Language-bestand.

### HTML {#HTML}
```
public static final FileType HTML
```


Hypertext Markup Language-bestand.

### EML {#EML}
```
public static final FileType EML
```


Bestand in de MIME-standaard.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Bestandsformaat van het Apple Mail.app-programma.

### VSD {#VSD}
```
public static final FileType VSD
```


Microsoft Visio VSD binaire formaat.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Microsoft Visio 2013 VSDX-bestandsformaat.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Microsoft Visio macro-ingeschakelde tekening.

### VSS {#VSS}
```
public static final FileType VSS
```


Microsoft Visio stencilbestand.

### VSX {#VSX}
```
public static final FileType VSX
```


Microsoft Visio stencil XML-bestand.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Microsoft Visio stencilbestand.

### VST {#VST}
```
public static final FileType VST
```


Microsoft Visio VST binaire sjabloonformaat.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Microsoft Visio macro-ingeschakelde tekening-sjabloon.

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
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


Retourneer FileType op basis van bestandsnaam of extensie.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | De bestandsnaam of bestandsextensie. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


Haal ondersteunde bestandssoorten enumeratie op.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - Enumeratie van FileType.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


Bestandsformaat

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


Bestandsextensie

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


Controle op bestandssoort-equivalentie.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | FileType-object. |

**Returns:**
boolean - True als bestandssoorten equivalent zijn, false anders.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


Operatoroverbelasting.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Het linkse bestandstype. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Het rechtse bestandstype. |

**Returns:**
boolean - True als bestandssoorten equivalent zijn, false anders.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


Operatoroverbelasting.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Het linkse bestandstype. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Het rechtse bestandstype. |

**Returns:**
boolean - Waar als bestandstypen verschillend zijn, onwaar anders.
### toString() {#toString--}
```
public String toString()
```


Retourneert een string die het bestandstype weergeeft.

**Returns:**
java.lang.String - Een string die het bestandstype vertegenwoordigt.
