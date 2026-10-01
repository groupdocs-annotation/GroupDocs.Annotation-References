---
title: "문서"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "문서 속성을 나타냅니다"
type: docs
weight: 12
url: /ko/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

문서 속성을 나타냅니다
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | [Document](../../com.groupdocs.annotation/document) 클래스의 새 인스턴스를 초기화합니다. |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | [Document](../../com.groupdocs.annotation/document) 클래스의 새 인스턴스를 초기화합니다. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | 문서 이름 |
| [setName(String value)](#setName-java.lang.String-) | 문서 이름 |
| [getStreamSize()](#getStreamSize--) | 문서 크기 |
| [createStream()](#createStream--) | 문서 입력 스트림을 생성합니다 |
| [getPassword()](#getPassword--) | 문서 비밀번호 |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | 문서 회전 |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | 문서 회전 |
| [getProcessPages()](#getProcessPages--) | 문서 페이지 |
| [setProcessPages(int value)](#setProcessPages-int-) | 문서 페이지 |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | 문서 페이지 미리보기를 생성합니다. |
| [getDocumentInfo()](#getDocumentInfo--) | 문서에 대한 정보를 가져옵니다 - 문서 유형 및 크기, 페이지 수 등. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | 이미지 품질을 변경하고 이미지를 문서에 추가합니다 |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


[Document](../../com.groupdocs.annotation/document) 클래스의 새 인스턴스를 초기화합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 스트림 | java.io.InputStream | 문서 스트림입니다. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


[Document](../../com.groupdocs.annotation/document) 클래스의 새 인스턴스를 초기화합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 스트림 | java.io.InputStream | 문서 스트림입니다. |
| 비밀번호 | java.lang.String | 문서 비밀번호입니다. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


문서 이름

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


문서 이름

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


문서 크기

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


문서 입력 스트림을 생성합니다

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


문서 비밀번호

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


문서 회전

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


문서 회전

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


문서 페이지

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


문서 페이지

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


문서 페이지 미리보기를 생성합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | 문서 미리보기 옵션 |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


문서에 대한 정보를 가져옵니다 - 문서 유형 및 크기, 페이지 수 등.

**Returns:**
[IDocumentInfo](../../com.groupdocs.annotation/idocumentinfo) - 
### close() {#close--}
```
public void close()
```




### addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality) {#addImageToDocument-java.lang.String-java.lang.String-int-int-}
```
public void addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)
```


이미지 품질을 변경하고 이미지를 문서에 추가합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| dataDir | java.lang.String | 입력 PDF 파일의 경로를 지정합니다 |
| jpgFileName | java.lang.String | JPG 파일의 경로 |
| pageNumber | int | 이미지가 삽입될 페이지 |
| imageQuality | int | 이미지 품질을 1에서 100까지 설정합니다. "1"은 가장 낮은 해상도이며 "100"은 가장 높은 해상도입니다. |

