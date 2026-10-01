---
title: "주석자"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "문서 주석 처리 프로세스를 제어하는 주요 클래스를 나타냅니다."
type: docs
weight: 10
url: /ko/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

문서 주석 처리 프로세스를 제어하는 주요 클래스를 나타냅니다.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | 문서 경로를 받아들이는 주석자 클래스를 초기화합니다 |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | 문서 경로를 받아들이는 주석자 클래스를 초기화합니다 |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | 문서 경로를 받아들이는 주석자 클래스를 초기화합니다 |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | 문서 경로를 받아들이는 주석자 클래스를 초기화합니다 |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | 문서 스트림을 받아들이는 주석자 클래스를 초기화합니다 |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | 문서 스트림을 받아들이는 주석자 클래스를 초기화합니다 |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | 문서 스트림을 받아들이는 주석자 클래스를 초기화합니다 |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | inputStream 스트림을 받아들이는 주석자 클래스를 초기화합니다 |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getDocument()](#getDocument--) | 문서 |
| [getRotation()](#getRotation--) | 문서 회전 |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | 문서 회전 |
| [getProcessPages()](#getProcessPages--) | 문서 페이지 |
| [setProcessPages(int value)](#setProcessPages-int-) | 문서 페이지 |
| [save()](#save--) | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [save(String filePath)](#save-java.lang.String-) | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | 주석을 추가, 업데이트 또는 제거한 후 outputStream을 저장합니다. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [dispose()](#dispose--) | 해제 |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | 문서에 주석을 추가합니다 |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | 문서에 주석 컬렉션을 추가합니다. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | 문서 주석을 업데이트합니다. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | 문서 주석 컬렉션을 업데이트합니다. |
| [remove(int annotationId)](#remove-int-) | ID로 문서에서 주석을 제거합니다. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | 문서에서 주석을 제거합니다. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | 제공된 주석 ID로 문서에서 주석 컬렉션을 제거합니다. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | 제공된 주석 ID로 문서에서 주석 컬렉션을 제거합니다. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | 문서에서 주석 컬렉션을 제거합니다. |
| [get()](#get--) | 문서 주석 컬렉션을 가져옵니다. |
| [getVersionsList()](#getVersionsList--) | 버전을 가져옵니다. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | 버전에서 주석을 가져옵니다. |
| [get(int type)](#get-int-) | 주석 유형별로 문서 주석 컬렉션을 가져옵니다. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | 문서에서 XML 파일로 주석을 가져옵니다. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | XML 문서에서 주석을 내보냅니다. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


문서 경로를 받아들이는 주석자 클래스를 초기화합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | filePath | java.lang.String | 파일 경로 |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


문서 경로를 받아들이는 주석자 클래스를 초기화합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| filePath | java.lang.String | 파일 경로 |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | 로드 옵션 |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(String filePath, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, AnnotatorSettings settings)
```


문서 경로를 받아들이는 주석자 클래스를 초기화합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| filePath | java.lang.String | 파일 경로 |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | 주석자 설정 |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


문서 경로를 받아들이는 주석자 클래스를 초기화합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| filePath | java.lang.String | 파일 경로 |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | 로드 옵션 |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | 주석자 설정 |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(InputStream inputStream) {#Annotator-java.io.InputStream-}
```
public Annotator(InputStream inputStream)
```


문서 스트림을 받아들이는 주석자 클래스를 초기화합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | 문서 스트림 |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


문서 스트림을 받아들이는 주석자 클래스를 초기화합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| inputStream | java.io.InputStream | 문서 스트림 |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | 로드 옵션 |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(InputStream inputStream, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, AnnotatorSettings settings)
```


문서 스트림을 받아들이는 주석자 클래스를 초기화합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| inputStream | java.io.InputStream | 문서 스트림 |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | 주석자 설정 |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


inputStream 스트림을 받아들이는 주석자 클래스를 초기화합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| inputStream | java.io.InputStream | 문서 스트림 |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | 로드 옵션 |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | 주석자 설정 |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### getDocument() {#getDocument--}
```
public final Document getDocument()
```


문서

**Returns:**
[Document](../../com.groupdocs.annotation/document) - 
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

### save() {#save--}
```
public final void save()
```


주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | 저장 옵션입니다. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | 문서 | java.io.OutputStream | 출력 스트림입니다. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | filePath | java.lang.String | 출력 파일 경로입니다. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


주석을 추가, 업데이트 또는 제거한 후 outputStream을 저장합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| outputStream | java.io.OutputStream | 출력 스트림입니다. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | 저장 옵션입니다. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| filePath | java.lang.String | 출력 파일 경로입니다. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | 저장 옵션입니다. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


해제

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


문서에 주석을 추가합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | 추가할 주석입니다. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


문서에 주석 컬렉션을 추가합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | 주석 | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | 추가할 주석 목록입니다. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


문서 주석을 업데이트합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | 업데이트할 주석입니다 (ID를 제공해야 합니다). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


문서 주석 컬렉션을 업데이트합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | 주석 | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | 설정될 주석 목록입니다. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


ID로 문서에서 주석을 제거합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | annotationId | int | 제거해야 할 주석의 ID입니다. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


문서에서 주석을 제거합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | 제거해야 할 주석입니다. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


제공된 주석 ID로 문서에서 주석 컬렉션을 제거합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | 제거해야 할 주석의 ID입니다. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


제공된 주석 ID로 문서에서 주석 컬렉션을 제거합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | 제거해야 할 주석의 ID입니다. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


문서에서 주석 컬렉션을 제거합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | 제거해야 할 주석들입니다. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


문서 주석 컬렉션을 가져옵니다.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - 주석 목록입니다.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


버전을 가져옵니다.

**Returns:**
java.util.List<java.lang.Object> - 버전 목록입니다.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


버전에서 주석을 가져옵니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 버전 | java.lang.Object | 반환하려는 버전들의 키입니다. |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - 특정 버전의 주석 목록입니다. null인 경우 마지막을 반환합니다.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


주석 유형별로 문서 주석 컬렉션을 가져옵니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | 유형 | int | 반환되어야 하는 주석 유형입니다. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - 유형별 주석 목록입니다.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


문서에서 XML 파일로 주석을 가져옵니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | outputPath | java.lang.String | 출력 파일 경로입니다. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


XML 문서에서 주석을 내보냅니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
|  | filePath | java.lang.String | 입력 파일 경로입니다. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




