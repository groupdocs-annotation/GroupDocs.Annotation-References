---
title: "PointAnnotation"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "점 주석 속성을 나타냅니다"
type: docs
weight: 18
url: /ko/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

점 주석 속성을 나타냅니다
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) 클래스의 새 인스턴스를 초기화합니다. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getBox()](#getBox--) | 주석 위치를 가져오거나 설정합니다 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 주석 위치를 가져오거나 설정합니다 |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | IEquatable Equals 메서드를 사용하여 Point 주석을 비교합니다 |
| [equals(Object o)](#equals-java.lang.Object-) | 표준 객체 Equals 메서드를 사용하여 Point 주석을 비교합니다 |
| [hashCode()](#hashCode--) | Point 주석의 HashCode를 반환합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


[PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) 클래스의 새 인스턴스를 초기화합니다.

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


주석 위치를 가져오거나 설정합니다

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


주석 위치를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


IEquatable Equals 메서드를 사용하여 Point 주석을 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | 현재 객체와 비교할 PointAnnotation 객체 |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


표준 객체 Equals 메서드를 사용하여 Point 주석을 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| o | java.lang.Object | 현재 객체와 비교할 객체 |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Point 주석의 HashCode를 반환합니다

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
