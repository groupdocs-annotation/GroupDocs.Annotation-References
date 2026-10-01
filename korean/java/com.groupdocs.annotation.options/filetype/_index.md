---
title: "FileType"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "파일 유형, 확장자 등과 같은 파일 정보"
type: docs
weight: 11
url: /ko/java/com.groupdocs.annotation.options/filetype/
---
**Inheritance:**
java.lang.Object, java.lang.Enum

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public enum FileType extends Enum<FileType> implements System.IEquatable<FileType>
```

파일에 대한 정보(예: 유형, 확장자 등).
## 필드

| 필드 | 설명 |
| --- | --- |
| [UNKNOWN](#UNKNOWN) | 알 수 없음. |
| [DOC](#DOC) | Microsoft Word 형식. |
| [DOCX](#DOCX) | Microsoft Word Open XML 형식. |
| [DOCM](#DOCM) | Microsoft Word 2007 매크로 파일. |
| [DOT](#DOT) | Microsoft Word 문서 템플릿. |
| [DOTX](#DOTX) | Microsoft Word 템플릿. |
| [DOTM](#DOTM) | Microsoft Word 매크로 사용 문서 템플릿. |
| [RTF](#RTF) | 리치 텍스트 포맷 파일. |
| [ODT](#ODT) | 오픈 문서 텍스트. |
| [XLS](#XLS) | Microsoft Excel 스프레드시트 형식. |
| [XLSX](#XLSX) | Microsoft Excel Open XML 스프레드시트. |
| [XLSM](#XLSM) | Microsoft Excel 스프레드시트 매크로 형식 |
| [XLSB](#XLSB) | Excel 바이너리 파일 형식 |
| [ODS](#ODS) | OpenDocument 스프레드시트 문서 형식 |
| [PPT](#PPT) | Microsoft PowerPoint 프레젠테이션. |
| [PPTX](#PPTX) | Microsoft PowerPoint Open XML 프레젠테이션. |
| [PPS](#PPS) | Microsoft PowerPoint 슬라이드 쇼 (레거시). |
| [PPSX](#PPSX) | Microsoft PowerPoint 슬라이드 쇼. |
| [ODP](#ODP) | 오픈 문서 프레젠테이션. |
| [TIF](#TIF) | 태그된 이미지 파일. |
| [TIFF](#TIFF) | 태그된 이미지 파일 형식 |
| [JPEG](#JPEG) | Joint Photographic Experts Group. |
| [JPG](#JPG) | Joint Photographic Experts Group. |
| [PNG](#PNG) | 포터블 네트워크 그래픽 파일. |
| [BMP](#BMP) | 비트맵 이미지 파일. |
| [DWG](#DWG) | AutoCAD 도면 데이터베이스 파일. |
| [DXF](#DXF) | 드로잉 교환 포맷 파일. |
| [PDF](#PDF) | Adobe 포터블 문서 형식. |
| [HTM](#HTM) | 하이퍼텍스트 마크업 언어 파일. |
| [HTML](#HTML) | 하이퍼텍스트 마크업 언어 파일. |
| [EML](#EML) | MIME 표준의 파일. |
| [EMLX](#EMLX) | Apple의 Mail.app 프로그램 파일 형식. |
| [VSD](#VSD) | Microsoft Visio VSD 바이너리 형식. |
| [VSDX](#VSDX) | Microsoft Visio 2013 VSDX 파일 형식. |
| [VSDM](#VSDM) | Microsoft Visio 매크로 사용 가능 도면. |
| [VSS](#VSS) | Microsoft Visio 스텐실 파일. |
| [VSX](#VSX) | Microsoft Visio 스텐실 XML 파일. |
| [VSSX](#VSSX) | Microsoft Visio 스텐실 파일. |
| [VST](#VST) | Microsoft Visio VST 바이너리 템플릿 형식. |
| [VSTM](#VSTM) | Microsoft Visio 매크로 사용 가능 도면 템플릿. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [values()](#values--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [fromFileNameOrExtension(String fileNameOrExtension)](#fromFileNameOrExtension-java.lang.String-) | 파일 이름 또는 확장자를 기반으로 FileType을 반환합니다. |
| [getSupportedFileTypes()](#getSupportedFileTypes--) | 지원되는 파일 유형 열거를 가져옵니다. |
| [fromFoundationFileType(int foundationFileType)](#fromFoundationFileType-int-) |  |
| [getFileFormat()](#getFileFormat--) | 파일 형식 |
| [getExtension()](#getExtension--) | 파일 확장자 |
| [typeEquals(FileType other)](#typeEquals-com.groupdocs.annotation.options.FileType-) | 파일 유형 동등성 검사. |
| [opEquality(FileType left, FileType right)](#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | 연산자 오버로드. |
| [opInequality(FileType left, FileType right)](#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-) | 연산자 오버로드. |
| [toString()](#toString--) | 파일 유형을 나타내는 문자열을 반환합니다. |
### UNKNOWN {#UNKNOWN}
```
public static final FileType UNKNOWN
```


알 수 없음.

### DOC {#DOC}
```
public static final FileType DOC
```


Microsoft Word 형식.

### DOCX {#DOCX}
```
public static final FileType DOCX
```


Microsoft Word Open XML 형식.

### DOCM {#DOCM}
```
public static final FileType DOCM
```


Microsoft Word 2007 매크로 파일.

### DOT {#DOT}
```
public static final FileType DOT
```


Microsoft Word 문서 템플릿.

### DOTX {#DOTX}
```
public static final FileType DOTX
```


Microsoft Word 템플릿.

### DOTM {#DOTM}
```
public static final FileType DOTM
```


Microsoft Word 매크로 사용 문서 템플릿.

### RTF {#RTF}
```
public static final FileType RTF
```


리치 텍스트 포맷 파일.

### ODT {#ODT}
```
public static final FileType ODT
```


오픈 문서 텍스트.

### XLS {#XLS}
```
public static final FileType XLS
```


Microsoft Excel 스프레드시트 형식.

### XLSX {#XLSX}
```
public static final FileType XLSX
```


Microsoft Excel Open XML 스프레드시트.

### XLSM {#XLSM}
```
public static final FileType XLSM
```


Microsoft Excel 스프레드시트 매크로 형식

### XLSB {#XLSB}
```
public static final FileType XLSB
```


Excel 바이너리 파일 형식

### ODS {#ODS}
```
public static final FileType ODS
```


OpenDocument 스프레드시트 문서 형식

### PPT {#PPT}
```
public static final FileType PPT
```


Microsoft PowerPoint 프레젠테이션.

### PPTX {#PPTX}
```
public static final FileType PPTX
```


Microsoft PowerPoint Open XML 프레젠테이션.

### PPS {#PPS}
```
public static final FileType PPS
```


Microsoft PowerPoint 슬라이드 쇼 (레거시).

### PPSX {#PPSX}
```
public static final FileType PPSX
```


Microsoft PowerPoint 슬라이드 쇼.

### ODP {#ODP}
```
public static final FileType ODP
```


오픈 문서 프레젠테이션.

### TIF {#TIF}
```
public static final FileType TIF
```


태그된 이미지 파일.

### TIFF {#TIFF}
```
public static final FileType TIFF
```


태그된 이미지 파일 형식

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


포터블 네트워크 그래픽 파일.

### BMP {#BMP}
```
public static final FileType BMP
```


비트맵 이미지 파일.

### DWG {#DWG}
```
public static final FileType DWG
```


AutoCAD 도면 데이터베이스 파일.

### DXF {#DXF}
```
public static final FileType DXF
```


드로잉 교환 포맷 파일.

### PDF {#PDF}
```
public static final FileType PDF
```


Adobe 포터블 문서 형식.

### HTM {#HTM}
```
public static final FileType HTM
```


하이퍼텍스트 마크업 언어 파일.

### HTML {#HTML}
```
public static final FileType HTML
```


하이퍼텍스트 마크업 언어 파일.

### EML {#EML}
```
public static final FileType EML
```


MIME 표준의 파일.

### EMLX {#EMLX}
```
public static final FileType EMLX
```


Apple의 Mail.app 프로그램 파일 형식.

### VSD {#VSD}
```
public static final FileType VSD
```


Microsoft Visio VSD 바이너리 형식.

### VSDX {#VSDX}
```
public static final FileType VSDX
```


Microsoft Visio 2013 VSDX 파일 형식.

### VSDM {#VSDM}
```
public static final FileType VSDM
```


Microsoft Visio 매크로 사용 가능 도면.

### VSS {#VSS}
```
public static final FileType VSS
```


Microsoft Visio 스텐실 파일.

### VSX {#VSX}
```
public static final FileType VSX
```


Microsoft Visio 스텐실 XML 파일.

### VSSX {#VSSX}
```
public static final FileType VSSX
```


Microsoft Visio 스텐실 파일.

### VST {#VST}
```
public static final FileType VST
```


Microsoft Visio VST 바이너리 템플릿 형식.

### VSTM {#VSTM}
```
public static final FileType VSTM
```


Microsoft Visio 매크로 사용 가능 도면 템플릿.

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
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 이름 | java.lang.String |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### fromFileNameOrExtension(String fileNameOrExtension) {#fromFileNameOrExtension-java.lang.String-}
```
public static FileType fromFileNameOrExtension(String fileNameOrExtension)
```


파일 이름 또는 확장자를 기반으로 FileType을 반환합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| fileNameOrExtension | java.lang.String | 파일 이름 또는 파일 확장자. |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype) - The file type.
### getSupportedFileTypes() {#getSupportedFileTypes--}
```
public static List<FileType> getSupportedFileTypes()
```


지원되는 파일 유형 열거를 가져옵니다.

**Returns:**
java.util.List<com.groupdocs.annotation.options.FileType> - FileType 열거.
### fromFoundationFileType(int foundationFileType) {#fromFoundationFileType-int-}
```
public static FileType fromFoundationFileType(int foundationFileType)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| foundationFileType | int |  |

**Returns:**
[FileType](../../com.groupdocs.annotation.options/filetype)
### getFileFormat() {#getFileFormat--}
```
public final String getFileFormat()
```


파일 형식

**Returns:**
java.lang.String -
### getExtension() {#getExtension--}
```
public final String getExtension()
```


파일 확장자

**Returns:**
java.lang.String -
### typeEquals(FileType other) {#typeEquals-com.groupdocs.annotation.options.FileType-}
```
public final boolean typeEquals(FileType other)
```


파일 유형 동등성 검사.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [FileType](../../com.groupdocs.annotation.options/filetype) | FileType 객체. |

**Returns:**
boolean - 파일 유형이 동등하면 true, 그렇지 않으면 false.
### opEquality(FileType left, FileType right) {#opEquality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opEquality(FileType left, FileType right)
```


연산자 오버로드.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | 왼쪽 파일 유형. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | 오른쪽 파일 유형. |

**Returns:**
boolean - 파일 유형이 동등하면 true, 그렇지 않으면 false.
### opInequality(FileType left, FileType right) {#opInequality-com.groupdocs.annotation.options.FileType-com.groupdocs.annotation.options.FileType-}
```
public static boolean opInequality(FileType left, FileType right)
```


연산자 오버로드.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| left | [FileType](../../com.groupdocs.annotation.options/filetype) | 왼쪽 파일 유형. |
| right | [FileType](../../com.groupdocs.annotation.options/filetype) | 오른쪽 파일 유형. |

**Returns:**
boolean - 파일 유형이 다르면 true, 그렇지 않으면 false.
### toString() {#toString--}
```
public String toString()
```


파일 유형을 나타내는 문자열을 반환합니다.

**Returns:**
java.lang.String - 파일 유형을 나타내는 문자열.
