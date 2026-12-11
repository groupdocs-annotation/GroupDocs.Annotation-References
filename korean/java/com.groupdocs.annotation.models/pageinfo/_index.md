---
title: "PageInfo"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "문서 페이지 정보를 나타냅니다."
type: docs
weight: 10
url: /ko/java/com.groupdocs.annotation.models/pageinfo/
---
**Inheritance:**
java.lang.Object
```
public class PageInfo
```

문서 페이지 정보를 나타냅니다.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [PageInfo()](#PageInfo--) |  |
| [PageInfo(int width, int height)](#PageInfo-int-int-) | 새 인스턴스인 [PageInfo](../../com.groupdocs.annotation.models/pageinfo) 클래스를 초기화합니다. |
| [PageInfo(PageInfo pageInfo)](#PageInfo-com.groupdocs.annotation.models.PageInfo-) | 새 인스턴스인 [PageInfo](../../com.groupdocs.annotation.models/pageinfo) 클래스를 초기화합니다. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getWidth()](#getWidth--) | 페이지 너비 |
| [setWidth(int value)](#setWidth-int-) | 페이지 너비 |
| [getHeight()](#getHeight--) | 페이지 높이 |
| [setHeight(int value)](#setHeight-int-) | 페이지 높이 |
| [getPageNumber()](#getPageNumber--) | 페이지 번호 |
| [setPageNumber(int value)](#setPageNumber-int-) | 페이지 번호 |
| [getTextLines()](#getTextLines--) | 텍스트 라인 정보 |
| [setTextLines(List<TextLineInfo> value)](#setTextLines-java.util.List-com.groupdocs.annotation.models.TextLineInfo--) | 텍스트 라인 정보 |
| [equals(Object obj)](#equals-java.lang.Object-) |  |
| [equals(PageInfo obj1, PageInfo obj2)](#equals-com.groupdocs.annotation.models.PageInfo-com.groupdocs.annotation.models.PageInfo-) |  |
| [hashCode()](#hashCode--) |  |
### PageInfo() {#PageInfo--}
```
public PageInfo()
```


### PageInfo(int width, int height) {#PageInfo-int-int-}
```
public PageInfo(int width, int height)
```


새 인스턴스인 [PageInfo](../../com.groupdocs.annotation.models/pageinfo) 클래스를 초기화합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| width | int | 페이지 너비. |
| height | int | 페이지 높이. |

### PageInfo(PageInfo pageInfo) {#PageInfo-com.groupdocs.annotation.models.PageInfo-}
```
public PageInfo(PageInfo pageInfo)
```


새 인스턴스인 [PageInfo](../../com.groupdocs.annotation.models/pageinfo) 클래스를 초기화합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| pageInfo | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) | 페이지 정보 소스. |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


페이지 너비

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


페이지 너비

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


페이지 높이

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


페이지 높이

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### getPageNumber() {#getPageNumber--}
```
public final int getPageNumber()
```


페이지 번호

**Returns:**
int -
### setPageNumber(int value) {#setPageNumber-int-}
```
public final void setPageNumber(int value)
```


페이지 번호

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### getTextLines() {#getTextLines--}
```
public final List<TextLineInfo> getTextLines()
```


텍스트 라인 정보

**Returns:**
java.util.List<com.groupdocs.annotation.models.TextLineInfo> -
### setTextLines(List<TextLineInfo> value) {#setTextLines-java.util.List-com.groupdocs.annotation.models.TextLineInfo--}
```
public final void setTextLines(List<TextLineInfo> value)
```


텍스트 라인 정보

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.util.List<com.groupdocs.annotation.models.TextLineInfo> |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| obj | java.lang.Object |  |

**Returns:**
boolean
### equals(PageInfo obj1, PageInfo obj2) {#equals-com.groupdocs.annotation.models.PageInfo-com.groupdocs.annotation.models.PageInfo-}
```
public static boolean equals(PageInfo obj1, PageInfo obj2)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| obj1 | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) |  |
| obj2 | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) |  |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```




**Returns:**
int
