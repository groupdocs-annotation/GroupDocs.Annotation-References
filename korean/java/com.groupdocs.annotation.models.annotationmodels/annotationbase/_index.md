---
title: "AnnotationBase"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "모든 주석 유형에 대한 기본 클래스"
type: docs
weight: 10
url: /ko/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

모든 주석 유형에 대한 기본 클래스
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | 주석 고유 식별자를 가져오거나 설정합니다 |
| [setId(int value)](#setId-int-) | 주석 고유 식별자를 가져오거나 설정합니다 |
| [getCreatedOn()](#getCreatedOn--) | 주석 생성 날짜를 가져오거나 설정합니다 |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | 주석 생성 날짜를 가져오거나 설정합니다 |
| [getMessage()](#getMessage--) | 주석 메시지를 가져오거나 설정합니다 |
| [setMessage(String value)](#setMessage-java.lang.String-) | 주석 메시지를 가져오거나 설정합니다 |
| [getPageNumber()](#getPageNumber--) | 주석이 달릴 페이지 번호를 가져오거나 설정합니다 |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | 주석이 달릴 페이지 번호를 가져오거나 설정합니다 |
| [getReplies()](#getReplies--) | 주석 답글 컬렉션을 나타냅니다 |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | 주석 답글 컬렉션을 나타냅니다 |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | 주석 전 텍스트 상태 |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | 주석 전 텍스트 상태 |
| [getType()](#getType--) | 주석 유형을 가져오거나 설정합니다 |
| [setType(int value)](#setType-int-) | 주석 유형을 가져오거나 설정합니다 |
| [getUser()](#getUser--) | 주석 작성자를 가져오거나 설정합니다 |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | 주석 작성자를 가져오거나 설정합니다 |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | IEquatable Equals 메서드를 사용하여 기본 주석을 비교합니다 |
| [equals(Object obj)](#equals-java.lang.Object-) | 표준 object Equals 메서드를 사용하여 Base Annotations를 비교합니다 |
| [hashCode()](#hashCode--) | AnnotationBase의 Message, PageNumber 및 Type 속성의 HashCode를 반환합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AnnotationBase() {#AnnotationBase--}
```
public AnnotationBase()
```


### getCounter() {#getCounter--}
```
public static int getCounter()
```




**Returns:**
int
### setCounter(int counter) {#setCounter-int-}
```
public static void setCounter(int counter)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 카운터 | int |  |

### getId() {#getId--}
```
public final int getId()
```


주석 고유 식별자를 가져오거나 설정합니다

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


주석 고유 식별자를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


주석 생성 날짜를 가져오거나 설정합니다

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


주석 생성 날짜를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


주석 메시지를 가져오거나 설정합니다

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


주석 메시지를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


주석이 달릴 페이지 번호를 가져오거나 설정합니다

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


주석이 달릴 페이지 번호를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


주석 답글 컬렉션을 나타냅니다

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


주석 답글 컬렉션을 나타냅니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


주석 전 텍스트 상태

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


주석 전 텍스트 상태

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


주석 유형을 가져오거나 설정합니다

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


주석 유형을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


주석 작성자를 가져오거나 설정합니다

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


주석 작성자를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


IEquatable Equals 메서드를 사용하여 기본 주석을 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | 현재 객체와 비교할 AnnotationBase 객체 |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


표준 object Equals 메서드를 사용하여 Base Annotations를 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| obj | java.lang.Object | 현재 객체와 비교할 객체 |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


AnnotationBase의 Message, PageNumber 및 Type 속성의 HashCode를 반환합니다

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


동일한 값을 가진 새 인스턴스를 반환합니다

**Returns:**
java.lang.Object -
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(ToStringStyle toStringStyle) {#toString-org.apache.commons.lang3.builder.ToStringStyle-}
```
public String toString(ToStringStyle toStringStyle)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
