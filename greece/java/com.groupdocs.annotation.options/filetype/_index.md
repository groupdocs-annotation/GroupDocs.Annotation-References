---
title: "FileType"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Πληροφορίες για το αρχείο όπως η επέκταση τύπου κ.λπ."
type: docs
weight: 11
url: /el/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

Πληροφορίες για το αρχείο, όπως τύπος, επέκταση κ.λπ.
## Πεδία

| Πεδίο | Περιγραφή |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | Άγνωστο. |
| [DOC](#DOC) | Μορφή Microsoft Word. |
| [DOCX](#DOCX) | Μορφή Microsoft Word Open XML. |
| [DOCM](#DOCM) | Αρχείο Microsoft Word 2007 Macro. |
| [DOT](#DOT) | Πρότυπο εγγράφου Microsoft Word. |
| [DOTX](#DOTX) | Πρότυπο Microsoft Word. |
| [DOTM](#DOTM) | Πρότυπο εγγράφου Microsoft Word με ενεργοποιημένα μακροεντολές. |
| [RTF](#RTF) | Αρχείο Rich Text Format. |
| [ODT](#ODT) | Κείμενο Open Document. |
| [XLS](#XLS) | Μορφή λογιστικού φύλλου Microsoft Excel. |
| [XLSX](#XLSX) | Λογιστικό φύλλο Microsoft Excel Open XML. |
| [XLSM](#XLSM) | Μορφή μακροεντολών λογιστικού φύλλου Microsoft Excel |
| [XLSB](#XLSB) | Μορφή δυαδικού αρχείου Excel |
| [ODS](#ODS) | Μορφή εγγράφου λογιστικού φύλλου OpenDocument |
| [PPT](#PPT) | Παρουσίαση Microsoft PowerPoint. |
| [PPTX](#PPTX) | Παρουσίαση Microsoft PowerPoint Open XML. |
| [PPS](#PPS) | Παρουσίαση διαφανειών Microsoft PowerPoint (παραδοσιακή). |
| [PPSX](#PPSX) | Παρουσίαση διαφανειών Microsoft PowerPoint. |
| [ODP](#ODP) | Παρουσίαση Open Document. |
| [TIF](#TIF) | Αρχείο Tagged Image. |
| [TIFF](#TIFF) | Μορφή αρχείου Tagged Image. |
| [JPEG](#JPEG) | Joint Photographic Experts Group. |
| [JPG](#JPG) | Joint Photographic Experts Group. |
| [PNG](#PNG) | Αρχείο Portable Network Graphic. |
| [BMP](#BMP) | Αρχείο Bitmap Image. |
| [DWG](#DWG) | Αρχείο βάσης δεδομένων σχεδίου AutoCAD. |
| [DXF](#DXF) | Αρχείο Drawing Exchange Format. |
| [PDF](#PDF) | Μορφή Adobe Portable Document. |
| [HTM](#HTM) | Αρχείο Hypertext Markup Language. |
| [HTML](#HTML) | Αρχείο Hypertext Markup Language. |
| [EML](#EML) | Αρχείο στο πρότυπο MIME. |
| [EMLX](#EMLX) | Μορφή αρχείου προγράμματος Mail.app της Apple. |
| [VSD](#VSD) | Δυαδική μορφή VSD του Microsoft Visio. |
| [VSDX](#VSDX) | Μορφή αρχείου VSDX του Microsoft Visio 2013. |
| [VSDM](#VSDM) | Σχέδιο με δυνατότητα μακροεντολών του Microsoft Visio. |
| [VSS](#VSS) | Αρχείο προτύπου (Stencil) του Microsoft Visio. |
| [VSX](#VSX) | Αρχείο XML προτύπου (Stencil) του Microsoft Visio. |
| [VSSX](#VSSX) | Αρχείο προτύπου (Stencil) του Microsoft Visio. |
| [VST](#VST) | Δυαδική μορφή προτύπου VST του Microsoft Visio. |
| [VSTM](#VSTM) | Πρότυπο σχεδίου με δυνατότητα μακροεντολών του Microsoft Visio. |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | Επιστρέφει το FileType βάσει του ονόματος αρχείου ή της επέκτασης. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | Λαμβάνει την απαρίθμηση των υποστηριζόμενων τύπων αρχείων. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | Μορφή αρχείου |
| [getExtension()](#getExtension--) | Επέκταση αρχείου |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | Έλεγχος ισοδυναμίας τύπου αρχείου. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Υπερφόρτωση τελεστή. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | Υπερφόρτωση τελεστή. |
| [toString()](#toString--) | Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει τον τύπο αρχείου. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


Άγνωστο.

### DOC {#DOC}
```
public static final FileType DOC
```


Μορφή Microsoft Word.

### DOCX {#DOCX}
```
public static final FileType DOCX
```


Μορφή Microsoft Word Open XML.

### DOCM {#DOCM}
```
public static final FileType DOCM
```


Αρχείο Microsoft Word 2007 Macro.

### DOT {#DOT}
```
public static final FileType DOT
```


Πρότυπο εγγράφου Microsoft Word.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Πρότυπο Microsoft Word.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Πρότυπο εγγράφου Microsoft Word με ενεργοποιημένα μακροεντολές.

### RTF {#RTF}
```
public static final FileType RTF
```


Αρχείο Rich Text Format.

### ODT {#ODT}
```
public static final FileType ODT
```


Κείμενο Open Document.

### XLS {#XLS}
```
public static final FileType XLS
```


Μορφή λογιστικού φύλλου Microsoft Excel.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Λογιστικό φύλλο Microsoft Excel Open XML.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Μορφή μακροεντολών λογιστικού φύλλου Microsoft Excel

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Μορφή δυαδικού αρχείου Excel

### ODS {#ODS}
```
public static final FileType ODS
```


Μορφή εγγράφου λογιστικού φύλλου OpenDocument

### PPT {#PPT}
```
public static final FileType PPT
```


Παρουσίαση Microsoft PowerPoint.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Παρουσίαση Microsoft PowerPoint Open XML.

### PPS {#PPS}
```
public static final FileType PPS
```


Παρουσίαση διαφανειών Microsoft PowerPoint (παραδοσιακή).

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Παρουσίαση διαφανειών Microsoft PowerPoint.

### ODP {#ODP}
```
public static final FileType ODP
```


Παρουσίαση Open Document.

### TIF {#TIF}
```
public static final FileType TIF
```


Αρχείο Tagged Image.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


Μορφή αρχείου Tagged Image.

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


Αρχείο Portable Network Graphic.

### BMP {#BMP}
```
public static final FileType BMP
```


Αρχείο Bitmap Image.

### DWG {#DWG}
```
public static final FileType DWG
```


Αρχείο βάσης δεδομένων σχεδίου AutoCAD.

### DXF {#DXF}
```
public static final FileType DXF
```


Αρχείο Drawing Exchange Format.

### PDF {#PDF}
```
public static final FileType PDF
```


Μορφή Adobe Portable Document.

### HTM {#HTM}
```
public static final FileType HTM
```


Αρχείο Hypertext Markup Language.

### HTML {#HTML}
```
public static final FileType HTML
```


Αρχείο Hypertext Markup Language.

### EML {#EML}
```
public static final FileType EML
```


Αρχείο στο πρότυπο MIME.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Μορφή αρχείου προγράμματος Mail.app της Apple.

### VSD {#VSD}
```
public static final FileType VSD
```


Δυαδική μορφή VSD του Microsoft Visio.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Μορφή αρχείου VSDX του Microsoft Visio 2013.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Σχέδιο με δυνατότητα μακροεντολών του Microsoft Visio.

### VSS {#VSS}
```
public static final FileType VSS
```


Αρχείο προτύπου (Stencil) του Microsoft Visio.

### VSX {#VSX}
```
public static final FileType VSX
```


Αρχείο XML προτύπου (Stencil) του Microsoft Visio.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Αρχείο προτύπου (Stencil) του Microsoft Visio.

### VST {#VST}
```
public static final FileType VST
```


Δυαδική μορφή προτύπου VST του Microsoft Visio.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Πρότυπο σχεδίου με δυνατότητα μακροεντολών του Microsoft Visio.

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
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| name | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


Επιστρέφει το FileType βάσει του ονόματος αρχείου ή της επέκτασης.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | Το όνομα αρχείου ή η επέκταση αρχείου. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


Λαμβάνει την απαρίθμηση των υποστηριζόμενων τύπων αρχείων.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - Απαρίθμηση του FileType.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


Μορφή αρχείου

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


Επέκταση αρχείου

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


Έλεγχος ισοδυναμίας τύπου αρχείου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | Αντικείμενο FileType. |

**Returns:**
boolean - True εάν οι τύποι αρχείων είναι ισοδύναμοι, false εάν όχι.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


Υπερφόρτωση τελεστή.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Ο αριστερός τύπος αρχείου. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Ο δεξιός τύπος αρχείου. |

**Returns:**
boolean - True εάν οι τύποι αρχείων είναι ισοδύναμοι, false εάν όχι.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


Υπερφόρτωση τελεστή.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | Ο αριστερός τύπος αρχείου. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | Ο δεξιός τύπος αρχείου. |

**Returns:**
boolean - Αληθές εάν οι τύποι αρχείων είναι διαφορετικοί, ψευδές εάν όχι.
### toString() {#toString--}
```
public String toString()
```


Επιστρέφει μια συμβολοσειρά που αντιπροσωπεύει τον τύπο αρχείου.

**Returns:**
java.lang.String - Μια συμβολοσειρά που αντιπροσωπεύει τον τύπο αρχείου.
