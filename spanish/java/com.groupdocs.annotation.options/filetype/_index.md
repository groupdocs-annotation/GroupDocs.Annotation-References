---
title: "FileType"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Información sobre el archivo, como la extensión del tipo, etc."
type: docs
weight: 11
url: /es/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

Información sobre el archivo, como tipo, extensión, etc.
## Campos

| Campo | Descripción |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | Desconocido. |
| [DOC](#DOC) | Formato Microsoft Word. |
| [DOCX](#DOCX) | Formato Microsoft Word Open XML. |
| [DOCM](#DOCM) | Archivo macro Microsoft Word 2007. |
| [DOT](#DOT) | Plantilla de documento de Microsoft Word. |
| [DOTX](#DOTX) | Plantilla de Microsoft Word. |
| [DOTM](#DOTM) | Plantilla de documento con macros de Microsoft Word. |
| [RTF](#RTF) | Archivo Rich Text Format. |
| [ODT](#ODT) | Open Document Text. |
| [XLS](#XLS) | Formato de hoja de cálculo de Microsoft Excel. |
| [XLSX](#XLSX) | Hoja de cálculo Open XML de Microsoft Excel. |
| [XLSM](#XLSM) | Formato de macros de hoja de cálculo de Microsoft Excel |
| [XLSB](#XLSB) | Formato de archivo binario de Excel |
| [ODS](#ODS) | Formato de documento de hoja de cálculo OpenDocument |
| [PPT](#PPT) | Presentación de Microsoft PowerPoint. |
| [PPTX](#PPTX) | Presentación Open XML de Microsoft PowerPoint. |
| [PPS](#PPS) | Presentación de diapositivas (heredada) de Microsoft PowerPoint. |
| [PPSX](#PPSX) | Presentación de diapositivas de Microsoft PowerPoint. |
| [ODP](#ODP) | Open Document Presentation. |
| [TIF](#TIF) | Archivo de imagen etiquetada. |
| [TIFF](#TIFF) | Formato de archivo de imagen etiquetada |
| [JPEG](#JPEG) | Joint Photographic Experts Group. |
| [JPG](#JPG) | Joint Photographic Experts Group. |
| [PNG](#PNG) | Archivo Portable Network Graphic. |
| [BMP](#BMP) | Archivo de imagen bitmap. |
| [DWG](#DWG) | Archivo de base de datos de dibujo AutoCAD. |
| [DXF](#DXF) | Archivo Drawing Exchange Format. |
| [PDF](#PDF) | Formato Adobe Portable Document. |
| [HTM](#HTM) | Archivo Hypertext Markup Language. |
| [HTML](#HTML) | Archivo Hypertext Markup Language. |
| [EML](#EML) | Archivo en el estándar MIME. |
| [EMLX](#EMLX) | Formato de archivo del programa Mail.app de Apple. |
| [VSD](#VSD) | Formato binario VSD de Microsoft Visio. |
| [VSDX](#VSDX) | Formato de archivo VSDX de Microsoft Visio 2013. |
| [VSDM](#VSDM) | Dibujo con macros habilitadas de Microsoft Visio. |
| [VSS](#VSS) | Archivo de plantilla (stencil) de Microsoft Visio. |
| [VSX](#VSX) | Archivo XML de plantilla (stencil) de Microsoft Visio. |
| [VSSX](#VSSX) | Archivo de plantilla (stencil) de Microsoft Visio. |
| [VST](#VST) | Formato binario de plantilla VST de Microsoft Visio. |
| [VSTM](#VSTM) | Plantilla de dibujo con macros habilitadas de Microsoft Visio. |
## Métodos

| Método | Descripción |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | Devuelve FileType basado en el nombre de archivo o la extensión. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | Obtén la enumeración de tipos de archivo compatibles. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | Formato de archivo |
| [getExtension()](#getExtension--) | Extensión de archivo |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | Comprobación de equivalencia de tipo de archivo. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Sobrecarga de operador. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Sobrecarga de operador. |
| [toString()](#toString--) | Devuelve una cadena que representa el tipo de archivo. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


Desconocido.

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


Archivo macro Microsoft Word 2007.

### DOT {#DOT}
```
public static final FileType DOT
```


Plantilla de documento de Microsoft Word.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Plantilla de Microsoft Word.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Plantilla de documento con macros de Microsoft Word.

### RTF {#RTF}
```
public static final FileType RTF
```


Archivo Rich Text Format.

### ODT {#ODT}
```
public static final FileType ODT
```


Open Document Text.

### XLS {#XLS}
```
public static final FileType XLS
```


Formato de hoja de cálculo de Microsoft Excel.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Hoja de cálculo Open XML de Microsoft Excel.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Formato de macros de hoja de cálculo de Microsoft Excel

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Formato de archivo binario de Excel

### ODS {#ODS}
```
public static final FileType ODS
```


Formato de documento de hoja de cálculo OpenDocument

### PPT {#PPT}
```
public static final FileType PPT
```


Presentación de Microsoft PowerPoint.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Presentación Open XML de Microsoft PowerPoint.

### PPS {#PPS}
```
public static final FileType PPS
```


Presentación de diapositivas (heredada) de Microsoft PowerPoint.

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Presentación de diapositivas de Microsoft PowerPoint.

### ODP {#ODP}
```
public static final FileType ODP
```


Open Document Presentation.

### TIF {#TIF}
```
public static final FileType TIF
```


Archivo de imagen etiquetada.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


Formato de archivo de imagen etiquetada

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


Archivo Portable Network Graphic.

### BMP {#BMP}
```
public static final FileType BMP
```


Archivo de imagen bitmap.

### DWG {#DWG}
```
public static final FileType DWG
```


Archivo de base de datos de dibujo AutoCAD.

### DXF {#DXF}
```
public static final FileType DXF
```


Archivo Drawing Exchange Format.

### PDF {#PDF}
```
public static final FileType PDF
```


Formato Adobe Portable Document.

### HTM {#HTM}
```
public static final FileType HTM
```


Archivo Hypertext Markup Language.

### HTML {#HTML}
```
public static final FileType HTML
```


Archivo Hypertext Markup Language.

### EML {#EML}
```
public static final FileType EML
```


Archivo en el estándar MIME.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Formato de archivo del programa Mail.app de Apple.

### VSD {#VSD}
```
public static final FileType VSD
```


Formato binario VSD de Microsoft Visio.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Formato de archivo VSDX de Microsoft Visio 2013.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Dibujo con macros habilitadas de Microsoft Visio.

### VSS {#VSS}
```
public static final FileType VSS
```


Archivo de plantilla (stencil) de Microsoft Visio.

### VSX {#VSX}
```
public static final FileType VSX
```


Archivo XML de plantilla (stencil) de Microsoft Visio.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Archivo de plantilla (stencil) de Microsoft Visio.

### VST {#VST}
```
public static final FileType VST
```


Formato binario de plantilla VST de Microsoft Visio.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Plantilla de dibujo con macros habilitadas de Microsoft Visio.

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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


Devuelve FileType basado en el nombre de archivo o la extensión.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | El nombre de archivo o la extensión del archivo. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


Obtén la enumeración de tipos de archivo compatibles.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - Enumeración de FileType.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


Formato de archivo

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


Extensión de archivo

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


Comprobación de equivalencia de tipo de archivo.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | Objeto FileType. |

**Returns:**
boolean - Verdadero si los tipos de archivo son equivalentes, falso en caso contrario.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


Sobrecarga de operador.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | El tipo de archivo izquierdo. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | El tipo de archivo derecho. |

**Returns:**
boolean - Verdadero si los tipos de archivo son equivalentes, falso en caso contrario.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


Sobrecarga de operador.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | El tipo de archivo izquierdo. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | El tipo de archivo derecho. |

**Returns:**
boolean - Verdadero si los tipos de archivo son diferentes, falso si no lo son.
### toString() {#toString--}
```
public String toString()
```


Devuelve una cadena que representa el tipo de archivo.

**Returns:**
java.lang.String - Una cadena que representa el tipo de archivo.
