---
title: "AreaAnnotation"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "영역 주석 속성을 나타냅니다"
type: docs
weight: 11
url: /ko/java/com.groupdocs.annotation.models.annotationmodels/areaannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase), com.groupdocs.annotation.models.annotationmodels.AnnotationBaseProps

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IAreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iareaannotation)
```
public class AreaAnnotation extends AnnotationBaseProps implements IAreaAnnotation
```

영역 주석 속성을 나타냅니다
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [AreaAnnotation()](#AreaAnnotation--) | 새 인스턴스를 초기화합니다 [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getPenStyle()](#getPenStyle--) | 주석 펜 스타일을 가져오거나 설정합니다 |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | 주석 펜 스타일을 가져오거나 설정합니다 |
| [equals(AreaAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.AreaAnnotation-) | IEquatable Equals 메서드를 사용하여 영역 주석을 비교합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [equals(Object o)](#equals-java.lang.Object-) |  |
| [hashCode()](#hashCode--) |  |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AreaAnnotation() {#AreaAnnotation--}
```
public AreaAnnotation()
```


새 인스턴스를 초기화합니다 [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) 클래스.

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


주석 펜 스타일을 가져오거나 설정합니다

**Returns:**
java.lang.Byte -
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


주석 펜 스타일을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Byte |  |

### equals(AreaAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.AreaAnnotation-}
```
public final boolean equals(AreaAnnotation other)
```


IEquatable Equals 메서드를 사용하여 영역 주석을 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) | 현재 객체와 비교할 AreaAnnotation 객체 |

**Returns:**
boolean -
### deepClone() {#deepClone--}
```
public Object deepClone()
```


동일한 값을 가진 새 인스턴스를 반환합니다

**Returns:**
java.lang.Object -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


표준 object Equals 메서드를 사용하여 Base Annotations를 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


AnnotationBase의 Message, PageNumber 및 Type 속성의 HashCode를 반환합니다

**Returns:**
int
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
