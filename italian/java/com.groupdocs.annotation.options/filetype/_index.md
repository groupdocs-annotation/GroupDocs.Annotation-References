---
title: "FileType"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Informazioni sul file come estensione, tipo, ecc."
type: docs
weight: 11
url: /it/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

Informazioni sul file, come tipo, estensione, ecc.
## Campi

| Campo | Descrizione |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | Sconosciuto. |
| [DOC](#DOC) | Formato Microsoft Word. |
| [DOCX](#DOCX) | Formato Microsoft Word Open XML. |
| [DOCM](#DOCM) | File macro Microsoft Word 2007. |
| [DOT](#DOT) | Modello di documento Microsoft Word. |
| [DOTX](#DOTX) | Modello Microsoft Word. |
| [DOTM](#DOTM) | Modello di documento Microsoft Word con macro. |
| [RTF](#RTF) | File Rich Text Format. |
| [ODT](#ODT) | Testo Open Document. |
| [XLS](#XLS) | Formato foglio di calcolo Microsoft Excel. |
| [XLSX](#XLSX) | Foglio di calcolo Open XML Microsoft Excel. |
| [XLSM](#XLSM) | Formato macro per foglio di calcolo Microsoft Excel |
| [XLSB](#XLSB) | Formato file binario Excel |
| [ODS](#ODS) | Formato documento foglio di calcolo OpenDocument |
| [PPT](#PPT) | Presentazione Microsoft PowerPoint. |
| [PPTX](#PPTX) | Presentazione Open XML Microsoft PowerPoint. |
| [PPS](#PPS) | Presentazione diapositive Microsoft PowerPoint (Legacy). |
| [PPSX](#PPSX) | Presentazione diapositive Microsoft PowerPoint. |
| [ODP](#ODP) | Presentazione Open Document. |
| [TIF](#TIF) | File immagine con tag. |
| [TIFF](#TIFF) | Formato file immagine con tag |
| [JPEG](#JPEG) | Joint Photographic Experts Group. |
| [JPG](#JPG) | Joint Photographic Experts Group. |
| [PNG](#PNG) | File Portable Network Graphic. |
| [BMP](#BMP) | File immagine bitmap. |
| [DWG](#DWG) | File database disegni AutoCAD. |
| [DXF](#DXF) | File formato di scambio disegni. |
| [PDF](#PDF) | Formato documento portatile Adobe. |
| [HTM](#HTM) | File Hypertext Markup Language. |
| [HTML](#HTML) | File Hypertext Markup Language. |
| [EML](#EML) | File nello standard MIME. |
| [EMLX](#EMLX) | Formato file del programma Mail.app di Apple. |
| [VSD](#VSD) | Formato binario VSD di Microsoft Visio. |
| [VSDX](#VSDX) | Formato file VSDX di Microsoft Visio 2013. |
| [VSDM](#VSDM) | Disegno con macro abilitata di Microsoft Visio. |
| [VSS](#VSS) | File stencil di Microsoft Visio. |
| [VSX](#VSX) | File XML stencil di Microsoft Visio. |
| [VSSX](#VSSX) | File stencil di Microsoft Visio. |
| [VST](#VST) | Formato binario del modello VST di Microsoft Visio. |
| [VSTM](#VSTM) | Modello di disegno con macro abilitata di Microsoft Visio. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | Restituisce FileType in base al nome file o all'estensione. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | Ottieni l'enumerazione dei tipi di file supportati. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | Formato file |
| [getExtension()](#getExtension--) | Estensione file |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | Verifica di equivalenza del tipo di file. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Sovraccarico dell'operatore. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Sovraccarico dell'operatore. |
| [toString()](#toString--) | Restituisce una stringa che rappresenta il tipo di file. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


Sconosciuto.

### DOC {#DOC}
```
public static final FileType DOC
```


Formato Microsoft Word.

### DOCX {#DOCX}
```
public static final FileType DOCX
```


Formato Microsoft Word Open XML.

### DOCM {#DOCM}
```
public static final FileType DOCM
```


File macro Microsoft Word 2007.

### DOT {#DOT}
```
public static final FileType DOT
```


Modello di documento Microsoft Word.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Modello Microsoft Word.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Modello di documento Microsoft Word con macro.

### RTF {#RTF}
```
public static final FileType RTF
```


File Rich Text Format.

### ODT {#ODT}
```
public static final FileType ODT
```


Testo Open Document.

### XLS {#XLS}
```
public static final FileType XLS
```


Formato foglio di calcolo Microsoft Excel.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Foglio di calcolo Open XML Microsoft Excel.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Formato macro per foglio di calcolo Microsoft Excel

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Formato file binario Excel

### ODS {#ODS}
```
public static final FileType ODS
```


Formato documento foglio di calcolo OpenDocument

### PPT {#PPT}
```
public static final FileType PPT
```


Presentazione Microsoft PowerPoint.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Presentazione Open XML Microsoft PowerPoint.

### PPS {#PPS}
```
public static final FileType PPS
```


Presentazione diapositive Microsoft PowerPoint (Legacy).

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Presentazione diapositive Microsoft PowerPoint.

### ODP {#ODP}
```
public static final FileType ODP
```


Presentazione Open Document.

### TIF {#TIF}
```
public static final FileType TIF
```


File immagine con tag.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


Formato file immagine con tag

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


File Portable Network Graphic.

### BMP {#BMP}
```
public static final FileType BMP
```


File immagine bitmap.

### DWG {#DWG}
```
public static final FileType DWG
```


File database disegni AutoCAD.

### DXF {#DXF}
```
public static final FileType DXF
```


File formato di scambio disegni.

### PDF {#PDF}
```
public static final FileType PDF
```


Formato documento portatile Adobe.

### HTM {#HTM}
```
public static final FileType HTM
```


File Hypertext Markup Language.

### HTML {#HTML}
```
public static final FileType HTML
```


File Hypertext Markup Language.

### EML {#EML}
```
public static final FileType EML
```


File nello standard MIME.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Formato file del programma Mail.app di Apple.

### VSD {#VSD}
```
public static final FileType VSD
```


Formato binario VSD di Microsoft Visio.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Formato file VSDX di Microsoft Visio 2013.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Disegno con macro abilitata di Microsoft Visio.

### VSS {#VSS}
```
public static final FileType VSS
```


File stencil di Microsoft Visio.

### VSX {#VSX}
```
public static final FileType VSX
```


File XML stencil di Microsoft Visio.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


File stencil di Microsoft Visio.

### VST {#VST}
```
public static final FileType VST
```


Formato binario del modello VST di Microsoft Visio.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Modello di disegno con macro abilitata di Microsoft Visio.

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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


Restituisce FileType in base al nome file o all'estensione.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | Il nome file o l'estensione del file. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


Ottieni l'enumerazione dei tipi di file supportati.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - Enumerazione di FileType.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


Formato file

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


Estensione file

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


Verifica di equivalenza del tipo di file.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | Oggetto FileType. |

**Returns:**
boolean - True se i tipi di file sono equivalenti, false altrimenti.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


Sovraccarico dell'operatore.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Il tipo di file sinistro. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Il tipo di file destro. |

**Returns:**
boolean - True se i tipi di file sono equivalenti, false altrimenti.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


Sovraccarico dell'operatore.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Il tipo di file sinistro. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Il tipo di file destro. |

**Returns:**
boolean - Vero se i tipi di file sono diversi, falso altrimenti.
### toString() {#toString--}
```
public String toString()
```


Restituisce una stringa che rappresenta il tipo di file.

**Returns:**
java.lang.String - Una stringa che rappresenta il tipo di file.
