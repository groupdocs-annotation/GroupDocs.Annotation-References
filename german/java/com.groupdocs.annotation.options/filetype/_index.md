---
title: "FileType"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Informationen über die Datei, wie Dateityp, Erweiterung usw."
type: docs
weight: 11
url: /de/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

Informationen über die Datei, wie Typ, Erweiterung usw.
## Felder

| Feld | Beschreibung |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | Unbekannt. |
| [DOC](#DOC) | Microsoft Word-Format. |
| [DOCX](#DOCX) | Microsoft Word Open XML-Format. |
| [DOCM](#DOCM) | Microsoft Word 2007-Makrodatei. |
| [DOT](#DOT) | Microsoft Word-Dokumentvorlage. |
| [DOTX](#DOTX) | Microsoft Word-Vorlage. |
| [DOTM](#DOTM) | Microsoft Word Makro-aktivierte Dokumentvorlage. |
| [RTF](#RTF) | Rich-Text-Format-Datei. |
| [ODT](#ODT) | Open-Document-Text. |
| [XLS](#XLS) | Microsoft Excel-Tabellenkalkulationsformat. |
| [XLSX](#XLSX) | Microsoft Excel Open XML-Tabellenkalkulation. |
| [XLSM](#XLSM) | Microsoft Excel-Tabellenkalkulations-Makros-Format |
| [XLSB](#XLSB) | Excel-Binärdateiformat |
| [ODS](#ODS) | OpenDocument-Tabellenkalkulations-Dokumentformat |
| [PPT](#PPT) | Microsoft PowerPoint-Präsentation. |
| [PPTX](#PPTX) | Microsoft PowerPoint Open XML-Präsentation. |
| [PPS](#PPS) | Microsoft PowerPoint-Diashow (Legacy). |
| [PPSX](#PPSX) | Microsoft PowerPoint-Diashow. |
| [ODP](#ODP) | Open-Document-Präsentation. |
| [TIF](#TIF) | Getaggte Bilddatei. |
| [TIFF](#TIFF) | Getaggtes Bilddateiformat |
| [JPEG](#JPEG) | Joint Photographic Experts Group. |
| [JPG](#JPG) | Joint Photographic Experts Group. |
| [PNG](#PNG) | Portable Network Graphic-Datei. |
| [BMP](#BMP) | Bitmap-Bilddatei. |
| [DWG](#DWG) | AutoCAD-Zeichnungsdatenbankdatei. |
| [DXF](#DXF) | Drawing Exchange Format-Datei. |
| [PDF](#PDF) | Adobe Portable Document-Format. |
| [HTM](#HTM) | Hypertext Markup Language-Datei. |
| [HTML](#HTML) | Hypertext Markup Language-Datei. |
| [EML](#EML) | Datei im MIME-Standard. |
| [EMLX](#EMLX) | Dateiformat des Apple Mail.app-Programms. |
| [VSD](#VSD) | Microsoft Visio VSD-Binärformat. |
| [VSDX](#VSDX) | Microsoft Visio 2013 VSDX-Dateiformat. |
| [VSDM](#VSDM) | Microsoft Visio Makroaktivierte Zeichnung. |
| [VSS](#VSS) | Microsoft Visio Stencil-Datei. |
| [VSX](#VSX) | Microsoft Visio Stencil XML-Datei. |
| [VSSX](#VSSX) | Microsoft Visio Stencil-Datei. |
| [VST](#VST) | Microsoft Visio VST-Binärvorlagenformat. |
| [VSTM](#VSTM) | Microsoft Visio Makroaktivierte Zeichenvorlage. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | Gibt FileType basierend auf Dateiname oder Erweiterung zurück. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | Erhalte Aufzählung der unterstützten Dateitypen. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | Dateiformat |
| [getExtension()](#getExtension--) | Dateierweiterung |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | Überprüfung der Dateityp-Äquivalenz. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Operatorüberladung. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Operatorüberladung. |
| [toString()](#toString--) | Gibt eine Zeichenkette zurück, die den Dateityp darstellt. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


Unbekannt.

### DOC {#DOC}
```
public static final FileType DOC
```


Microsoft Word-Format.

### DOCX {#DOCX}
```
public static final FileType DOCX
```


Microsoft Word Open XML-Format.

### DOCM {#DOCM}
```
public static final FileType DOCM
```


Microsoft Word 2007-Makrodatei.

### DOT {#DOT}
```
public static final FileType DOT
```


Microsoft Word-Dokumentvorlage.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Microsoft Word-Vorlage.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Microsoft Word Makro-aktivierte Dokumentvorlage.

### RTF {#RTF}
```
public static final FileType RTF
```


Rich-Text-Format-Datei.

### ODT {#ODT}
```
public static final FileType ODT
```


Open-Document-Text.

### XLS {#XLS}
```
public static final FileType XLS
```


Microsoft Excel-Tabellenkalkulationsformat.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Microsoft Excel Open XML-Tabellenkalkulation.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Microsoft Excel-Tabellenkalkulations-Makros-Format

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Excel-Binärdateiformat

### ODS {#ODS}
```
public static final FileType ODS
```


OpenDocument-Tabellenkalkulations-Dokumentformat

### PPT {#PPT}
```
public static final FileType PPT
```


Microsoft PowerPoint-Präsentation.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Microsoft PowerPoint Open XML-Präsentation.

### PPS {#PPS}
```
public static final FileType PPS
```


Microsoft PowerPoint-Diashow (Legacy).

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Microsoft PowerPoint-Diashow.

### ODP {#ODP}
```
public static final FileType ODP
```


Open-Document-Präsentation.

### TIF {#TIF}
```
public static final FileType TIF
```


Getaggte Bilddatei.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


Getaggtes Bilddateiformat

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


Portable Network Graphic-Datei.

### BMP {#BMP}
```
public static final FileType BMP
```


Bitmap-Bilddatei.

### DWG {#DWG}
```
public static final FileType DWG
```


AutoCAD-Zeichnungsdatenbankdatei.

### DXF {#DXF}
```
public static final FileType DXF
```


Drawing Exchange Format-Datei.

### PDF {#PDF}
```
public static final FileType PDF
```


Adobe Portable Document-Format.

### HTM {#HTM}
```
public static final FileType HTM
```


Hypertext Markup Language-Datei.

### HTML {#HTML}
```
public static final FileType HTML
```


Hypertext Markup Language-Datei.

### EML {#EML}
```
public static final FileType EML
```


Datei im MIME-Standard.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Dateiformat des Apple Mail.app-Programms.

### VSD {#VSD}
```
public static final FileType VSD
```


Microsoft Visio VSD-Binärformat.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Microsoft Visio 2013 VSDX-Dateiformat.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Microsoft Visio Makroaktivierte Zeichnung.

### VSS {#VSS}
```
public static final FileType VSS
```


Microsoft Visio Stencil-Datei.

### VSX {#VSX}
```
public static final FileType VSX
```


Microsoft Visio Stencil XML-Datei.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Microsoft Visio Stencil-Datei.

### VST {#VST}
```
public static final FileType VST
```


Microsoft Visio VST-Binärvorlagenformat.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Microsoft Visio Makroaktivierte Zeichenvorlage.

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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


Gibt FileType basierend auf Dateiname oder Erweiterung zurück.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | Der Dateiname oder die Dateierweiterung. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


Erhalte Aufzählung der unterstützten Dateitypen.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - Aufzählung von FileType.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


Dateiformat

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


Dateierweiterung

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


Überprüfung der Dateityp-Äquivalenz.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | FileType-Objekt. |

**Returns:**
boolean – Wahr, wenn Dateitypen äquivalent sind, sonst falsch.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


Operatorüberladung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Der linke Dateityp. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Der rechte Dateityp. |

**Returns:**
boolean – Wahr, wenn Dateitypen äquivalent sind, sonst falsch.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


Operatorüberladung.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Der linke Dateityp. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Der rechte Dateityp. |

**Returns:**
boolean - Wahr, wenn Dateitypen unterschiedlich sind, sonst falsch.
### toString() {#toString--}
```
public String toString()
```


Gibt eine Zeichenkette zurück, die den Dateityp darstellt.

**Returns:**
java.lang.String - Ein String, der den Dateityp darstellt.
