---
title: "FileType"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "फ़ाइल के बारे में जानकारी जैसे प्रकार, एक्सटेंशन आदि।"
type: docs
weight: 11
url: /hi/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

फ़ाइल के बारे में जानकारी, जैसे प्रकार, एक्सटेंशन, आदि।
## फ़ील्ड्स

| फ़ील्ड | विवरण |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | अज्ञात। |
| [DOC](#DOC) | Microsoft Word फ़ॉर्मेट। |
| [DOCX](#DOCX) | Microsoft Word Open XML फ़ॉर्मेट। |
| [DOCM](#DOCM) | Microsoft Word 2007 मैक्रो फ़ाइल। |
| [DOT](#DOT) | Microsoft Word दस्तावेज़ टेम्पलेट। |
| [DOTX](#DOTX) | Microsoft Word टेम्पलेट। |
| [DOTM](#DOTM) | Microsoft Word मैक्रो-सक्षम दस्तावेज़ टेम्पलेट। |
| [RTF](#RTF) | रिच टेक्स्ट फॉर्मेट फ़ाइल। |
| [ODT](#ODT) | ओपन डॉक्यूमेंट टेक्स्ट। |
| [XLS](#XLS) | Microsoft Excel स्प्रेडशीट फ़ॉर्मेट। |
| [XLSX](#XLSX) | Microsoft Excel ओपन XML स्प्रेडशीट। |
| [XLSM](#XLSM) | Microsoft Excel स्प्रेडशीट मैक्रो फ़ॉर्मेट |
| [XLSB](#XLSB) | Excel बाइनरी फ़ाइल फ़ॉर्मेट |
| [ODS](#ODS) | ओपनडॉक्यूमेंट स्प्रेडशीट दस्तावेज़ फ़ॉर्मेट |
| [PPT](#PPT) | Microsoft PowerPoint प्रस्तुति। |
| [PPTX](#PPTX) | Microsoft PowerPoint ओपन XML प्रस्तुति। |
| [PPS](#PPS) | Microsoft PowerPoint स्लाइड शो (लेगेसी)। |
| [PPSX](#PPSX) | Microsoft PowerPoint स्लाइड शो। |
| [ODP](#ODP) | ओपन डॉक्यूमेंट प्रस्तुति। |
| [TIF](#TIF) | टैग्ड इमेज फ़ाइल। |
| [TIFF](#TIFF) | टैग्ड इमेज फ़ाइल फ़ॉर्मेट |
| [JPEG](#JPEG) | जॉइंट फ़ोटोग्राफ़िक एक्सपर्ट्स ग्रुप। |
| [JPG](#JPG) | जॉइंट फ़ोटोग्राफ़िक एक्सपर्ट्स ग्रुप। |
| [PNG](#PNG) | पोर्टेबल नेटवर्क ग्राफ़िक फ़ाइल। |
| [BMP](#BMP) | बिटमैप इमेज फ़ाइल। |
| [DWG](#DWG) | AutoCAD ड्राइंग डेटाबेस फ़ाइल। |
| [DXF](#DXF) | ड्राइंग एक्सचेंज फ़ॉर्मेट फ़ाइल। |
| [PDF](#PDF) | Adobe पोर्टेबल डॉक्यूमेंट फ़ॉर्मेट। |
| [HTM](#HTM) | हाइपरटेक्स्ट मार्कअप लैंग्वेज फ़ाइल। |
| [HTML](#HTML) | हाइपरटेक्स्ट मार्कअप लैंग्वेज फ़ाइल। |
| [EML](#EML) | MIME मानक में फ़ाइल। |
| [EMLX](#EMLX) | Apple के Mail.app प्रोग्राम फ़ाइल प्रारूप। |
| [VSD](#VSD) | Microsoft Visio VSD बाइनरी फ़ॉर्मेट। |
| [VSDX](#VSDX) | Microsoft Visio 2013 VSDX फ़ाइल फ़ॉर्मेट। |
| [VSDM](#VSDM) | Microsoft Visio मैक्रो-सक्षम ड्राइंग। |
| [VSS](#VSS) | Microsoft Visio स्टेंसिल फ़ाइल। |
| [VSX](#VSX) | Microsoft Visio स्टेंसिल XML फ़ाइल। |
| [VSSX](#VSSX) | Microsoft Visio स्टेंसिल फ़ाइल। |
| [VST](#VST) | Microsoft Visio VST बाइनरी टेम्प्लेट फ़ॉर्मेट। |
| [VSTM](#VSTM) | Microsoft Visio मैक्रो-सक्षम ड्राइंग टेम्प्लेट। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | फ़ाइल नाम या एक्सटेंशन के आधार पर FileType लौटाता है। |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | समर्थित फ़ाइल प्रकारों की एन्‍युमरेशन प्राप्त करें। |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | फ़ाइल प्रारूप |
| [getExtension()](#getExtension--) | फ़ाइल एक्सटेंशन |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | फ़ाइल प्रकार समानता जाँच। |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | ऑपरेटर ओवरलोड। |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | ऑपरेटर ओवरलोड। |
| [toString()](#toString--) | फ़ाइल प्रकार का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


अज्ञात।

### DOC {#DOC}
```
public static final FileType DOC
```


Microsoft Word फ़ॉर्मेट।

### DOCX {#DOCX}
```
public static final FileType DOCX
```


Microsoft Word Open XML फ़ॉर्मेट।

### DOCM {#DOCM}
```
public static final FileType DOCM
```


Microsoft Word 2007 मैक्रो फ़ाइल।

### DOT {#DOT}
```
public static final FileType DOT
```


Microsoft Word दस्तावेज़ टेम्पलेट।

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Microsoft Word टेम्पलेट।

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Microsoft Word मैक्रो-सक्षम दस्तावेज़ टेम्पलेट।

### RTF {#RTF}
```
public static final FileType RTF
```


रिच टेक्स्ट फॉर्मेट फ़ाइल।

### ODT {#ODT}
```
public static final FileType ODT
```


ओपन डॉक्यूमेंट टेक्स्ट।

### XLS {#XLS}
```
public static final FileType XLS
```


Microsoft Excel स्प्रेडशीट फ़ॉर्मेट।

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Microsoft Excel ओपन XML स्प्रेडशीट।

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Microsoft Excel स्प्रेडशीट मैक्रो फ़ॉर्मेट

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Excel बाइनरी फ़ाइल फ़ॉर्मेट

### ODS {#ODS}
```
public static final FileType ODS
```


ओपनडॉक्यूमेंट स्प्रेडशीट दस्तावेज़ फ़ॉर्मेट

### PPT {#PPT}
```
public static final FileType PPT
```


Microsoft PowerPoint प्रस्तुति।

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Microsoft PowerPoint ओपन XML प्रस्तुति।

### PPS {#PPS}
```
public static final FileType PPS
```


Microsoft PowerPoint स्लाइड शो (लेगेसी)।

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Microsoft PowerPoint स्लाइड शो।

### ODP {#ODP}
```
public static final FileType ODP
```


ओपन डॉक्यूमेंट प्रस्तुति।

### TIF {#TIF}
```
public static final FileType TIF
```


टैग्ड इमेज फ़ाइल।

### TIFF {#TIFF}
```
public static final FileType TIFF
```


टैग्ड इमेज फ़ाइल फ़ॉर्मेट

### JPEG {#JPEG}
```
public static final FileType JPEG
```


जॉइंट फ़ोटोग्राफ़िक एक्सपर्ट्स ग्रुप।

### JPG {#JPG}
```
public static final FileType JPG
```


जॉइंट फ़ोटोग्राफ़िक एक्सपर्ट्स ग्रुप।

### PNG {#PNG}
```
public static final FileType PNG
```


पोर्टेबल नेटवर्क ग्राफ़िक फ़ाइल।

### BMP {#BMP}
```
public static final FileType BMP
```


बिटमैप इमेज फ़ाइल।

### DWG {#DWG}
```
public static final FileType DWG
```


AutoCAD ड्राइंग डेटाबेस फ़ाइल।

### DXF {#DXF}
```
public static final FileType DXF
```


ड्राइंग एक्सचेंज फ़ॉर्मेट फ़ाइल।

### PDF {#PDF}
```
public static final FileType PDF
```


Adobe पोर्टेबल डॉक्यूमेंट फ़ॉर्मेट।

### HTM {#HTM}
```
public static final FileType HTM
```


हाइपरटेक्स्ट मार्कअप लैंग्वेज फ़ाइल।

### HTML {#HTML}
```
public static final FileType HTML
```


हाइपरटेक्स्ट मार्कअप लैंग्वेज फ़ाइल।

### EML {#EML}
```
public static final FileType EML
```


MIME मानक में फ़ाइल।

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Apple के Mail.app प्रोग्राम फ़ाइल प्रारूप।

### VSD {#VSD}
```
public static final FileType VSD
```


Microsoft Visio VSD बाइनरी फ़ॉर्मेट।

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Microsoft Visio 2013 VSDX फ़ाइल फ़ॉर्मेट।

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Microsoft Visio मैक्रो-सक्षम ड्राइंग।

### VSS {#VSS}
```
public static final FileType VSS
```


Microsoft Visio स्टेंसिल फ़ाइल।

### VSX {#VSX}
```
public static final FileType VSX
```


Microsoft Visio स्टेंसिल XML फ़ाइल।

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Microsoft Visio स्टेंसिल फ़ाइल।

### VST {#VST}
```
public static final FileType VST
```


Microsoft Visio VST बाइनरी टेम्प्लेट फ़ॉर्मेट।

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Microsoft Visio मैक्रो-सक्षम ड्राइंग टेम्प्लेट।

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
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| name | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


फ़ाइल नाम या एक्सटेंशन के आधार पर FileType लौटाता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | फ़ाइल नाम या फ़ाइल एक्सटेंशन। |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


समर्थित फ़ाइल प्रकारों की एन्‍युमरेशन प्राप्त करें।

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - FileType की एन्‍युमरेशन।
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


फ़ाइल प्रारूप

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


फ़ाइल एक्सटेंशन

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


फ़ाइल प्रकार समानता जाँच।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | FileType ऑब्जेक्ट। |

**Returns:**
boolean - यदि फ़ाइल प्रकार समान हैं तो True, अन्यथा False।
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


ऑपरेटर ओवरलोड।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | बाएँ फ़ाइल प्रकार। |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | दाएँ फ़ाइल प्रकार। |

**Returns:**
boolean - यदि फ़ाइल प्रकार समान हैं तो True, अन्यथा False।
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


ऑपरेटर ओवरलोड।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | बाएँ फ़ाइल प्रकार। |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | दाएँ फ़ाइल प्रकार। |

**Returns:**
boolean - यदि फ़ाइल प्रकार अलग हैं तो True, नहीं तो false।
### toString() {#toString--}
```
public String toString()
```


फ़ाइल प्रकार का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है।

**Returns:**
java.lang.String - फ़ाइल प्रकार को दर्शाने वाली स्ट्रिंग।
