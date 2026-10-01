---
title: "FileType"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Informations sur le fichier telles que l'extension de type, etc."
type: docs
weight: 11
url: /fr/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

Informations sur le fichier, telles que le type, l'extension, etc.
## Champs

| Champ | Description |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | Inconnu. |
| [DOC](#DOC) | Format Microsoft Word. |
| [DOCX](#DOCX) | Format Microsoft Word Open XML. |
| [DOCM](#DOCM) | Fichier macro Microsoft Word 2007. |
| [DOT](#DOT) | Modèle de document Microsoft Word. |
| [DOTX](#DOTX) | Modèle Microsoft Word. |
| [DOTM](#DOTM) | Modèle de document Microsoft Word avec macros activées. |
| [RTF](#RTF) | Fichier Rich Text Format. |
| [ODT](#ODT) | Texte Open Document. |
| [XLS](#XLS) | Format de feuille de calcul Microsoft Excel. |
| [XLSX](#XLSX) | Feuille de calcul Microsoft Excel Open XML. |
| [XLSM](#XLSM) | Format de macros de feuille de calcul Microsoft Excel |
| [XLSB](#XLSB) | Format de fichier binaire Excel |
| [ODS](#ODS) | Format de document feuille de calcul OpenDocument |
| [PPT](#PPT) | Présentation Microsoft PowerPoint. |
| [PPTX](#PPTX) | Présentation Microsoft PowerPoint Open XML. |
| [PPS](#PPS) | Diaporama Microsoft PowerPoint (héritage). |
| [PPSX](#PPSX) | Diaporama Microsoft PowerPoint. |
| [ODP](#ODP) | Présentation Open Document. |
| [TIF](#TIF) | Fichier d'image balisé. |
| [TIFF](#TIFF) | Format de fichier d'image balisé |
| [JPEG](#JPEG) | Joint Photographic Experts Group. |
| [JPG](#JPG) | Joint Photographic Experts Group. |
| [PNG](#PNG) | Fichier Portable Network Graphic. |
| [BMP](#BMP) | Fichier d'image bitmap. |
| [DWG](#DWG) | Fichier de base de données de dessin AutoCAD. |
| [DXF](#DXF) | Fichier Drawing Exchange Format. |
| [PDF](#PDF) | Format Adobe Portable Document. |
| [HTM](#HTM) | Fichier Hypertext Markup Language. |
| [HTML](#HTML) | Fichier Hypertext Markup Language. |
| [EML](#EML) | Fichier dans la norme MIME. |
| [EMLX](#EMLX) | Format de fichier du programme Mail.app d'Apple. |
| [VSD](#VSD) | Format binaire VSD de Microsoft Visio. |
| [VSDX](#VSDX) | Format de fichier VSDX 2013 de Microsoft Visio. |
| [VSDM](#VSDM) | Dessin activé par macro de Microsoft Visio. |
| [VSS](#VSS) | Fichier de gabarit Microsoft Visio. |
| [VSX](#VSX) | Fichier XML de gabarit Microsoft Visio. |
| [VSSX](#VSSX) | Fichier de gabarit Microsoft Visio. |
| [VST](#VST) | Format de modèle binaire VST de Microsoft Visio. |
| [VSTM](#VSTM) | Modèle de dessin activé par macro de Microsoft Visio. |
## Méthodes

| Méthode | Description |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | Renvoie le FileType basé sur le nom de fichier ou l'extension. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | Obtenir l'énumération des types de fichiers pris en charge. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | Format de fichier |
| [getExtension()](#getExtension--) | Extension de fichier |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | Vérification d'équivalence du type de fichier. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Surcharge d'opérateur. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Surcharge d'opérateur. |
| [toString()](#toString--) | Renvoie une chaîne qui représente le type de fichier. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


Inconnu.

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


Fichier macro Microsoft Word 2007.

### DOT {#DOT}
```
public static final FileType DOT
```


Modèle de document Microsoft Word.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Modèle Microsoft Word.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Modèle de document Microsoft Word avec macros activées.

### RTF {#RTF}
```
public static final FileType RTF
```


Fichier Rich Text Format.

### ODT {#ODT}
```
public static final FileType ODT
```


Texte Open Document.

### XLS {#XLS}
```
public static final FileType XLS
```


Format de feuille de calcul Microsoft Excel.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Feuille de calcul Microsoft Excel Open XML.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Format de macros de feuille de calcul Microsoft Excel

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Format de fichier binaire Excel

### ODS {#ODS}
```
public static final FileType ODS
```


Format de document feuille de calcul OpenDocument

### PPT {#PPT}
```
public static final FileType PPT
```


Présentation Microsoft PowerPoint.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Présentation Microsoft PowerPoint Open XML.

### PPS {#PPS}
```
public static final FileType PPS
```


Diaporama Microsoft PowerPoint (héritage).

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Diaporama Microsoft PowerPoint.

### ODP {#ODP}
```
public static final FileType ODP
```


Présentation Open Document.

### TIF {#TIF}
```
public static final FileType TIF
```


Fichier d'image balisé.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


Format de fichier d'image balisé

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


Fichier Portable Network Graphic.

### BMP {#BMP}
```
public static final FileType BMP
```


Fichier d'image bitmap.

### DWG {#DWG}
```
public static final FileType DWG
```


Fichier de base de données de dessin AutoCAD.

### DXF {#DXF}
```
public static final FileType DXF
```


Fichier Drawing Exchange Format.

### PDF {#PDF}
```
public static final FileType PDF
```


Format Adobe Portable Document.

### HTM {#HTM}
```
public static final FileType HTM
```


Fichier Hypertext Markup Language.

### HTML {#HTML}
```
public static final FileType HTML
```


Fichier Hypertext Markup Language.

### EML {#EML}
```
public static final FileType EML
```


Fichier dans la norme MIME.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Format de fichier du programme Mail.app d'Apple.

### VSD {#VSD}
```
public static final FileType VSD
```


Format binaire VSD de Microsoft Visio.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Format de fichier VSDX 2013 de Microsoft Visio.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Dessin activé par macro de Microsoft Visio.

### VSS {#VSS}
```
public static final FileType VSS
```


Fichier de gabarit Microsoft Visio.

### VSX {#VSX}
```
public static final FileType VSX
```


Fichier XML de gabarit Microsoft Visio.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Fichier de gabarit Microsoft Visio.

### VST {#VST}
```
public static final FileType VST
```


Format de modèle binaire VST de Microsoft Visio.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Modèle de dessin activé par macro de Microsoft Visio.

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
| Paramètre | Type | Description |
| --- | --- | --- |
| nom | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


Renvoie le FileType basé sur le nom de fichier ou l'extension.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | Le nom de fichier ou l'extension du fichier. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


Obtenir l'énumération des types de fichiers pris en charge.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - Énumération du FileType.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


Format de fichier

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


Extension de fichier

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


Vérification d'équivalence du type de fichier.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | Objet FileType. |

**Returns:**
boolean - Vrai si les types de fichiers sont équivalents, faux sinon.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


Surcharge d'opérateur.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Le type de fichier gauche. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Le type de fichier droit. |

**Returns:**
boolean - Vrai si les types de fichiers sont équivalents, faux sinon.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


Surcharge d'opérateur.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Le type de fichier gauche. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Le type de fichier droit. |

**Returns:**
boolean - Vrai si les types de fichiers sont différents, faux sinon.
### toString() {#toString--}
```
public String toString()
```


Renvoie une chaîne qui représente le type de fichier.

**Returns:**
java.lang.String - Une chaîne qui représente le type de fichier.
