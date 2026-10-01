---
title: "ReplacementAnnotation"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "교체 주석 속성을 나타냅니다"
type: docs
weight: 20
url: /ko/java/com.groupdocs.annotation.models.annotationmodels/replacementannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IReplacementAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ireplacementannotation)
```
public class ReplacementAnnotation extends AnnotationBase implements IReplacementAnnotation
```

교체 주석 속성을 나타냅니다
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [ReplacementAnnotation()](#ReplacementAnnotation--) | 새 인스턴스를 초기화합니다 [ReplacementAnnotation](../../com.groupdocs.annotation.models.annotationmodels/replacementannotation) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getFontColor()](#getFontColor--) | 주석 텍스트 글꼴 색상을 가져오거나 설정합니다 |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | 주석 텍스트 글꼴 색상을 가져오거나 설정합니다 |
| [getBackgroundColor()](#getBackgroundColor--) | 주석 배경 색상을 가져옵니다 |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | 주석 배경 색을 설정합니다 |
| [getFontSize()](#getFontSize--) | 주석 텍스트 글꼴 크기를 가져오거나 설정합니다 |
| [setFontSize(Double value)](#setFontSize-java.lang.Double-) | 주석 텍스트 글꼴 크기를 가져오거나 설정합니다 |
| [getOpacity()](#getOpacity--) | 주석 불투명도를 가져오거나 설정합니다 |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | 주석 불투명도를 가져오거나 설정합니다 |
| [getPoints()](#getPoints--) | 텍스트가 있는 사각형을 설명하는 점들의 컬렉션을 가져오거나 설정합니다 |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | 텍스트가 있는 사각형을 설명하는 점들의 컬렉션을 가져오거나 설정합니다 |
| [getTextToReplace()](#getTextToReplace--) | 교체될 텍스트를 가져오거나 설정합니다 |
| [setTextToReplace(String value)](#setTextToReplace-java.lang.String-) | 교체될 텍스트를 가져오거나 설정합니다 |
| [equals(ReplacementAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ReplacementAnnotation-) | IEquatable Equals 메서드를 사용하여 교체 주석을 비교합니다 |
| [equals(Object o)](#equals-java.lang.Object-) | 표준 객체 Equals 메서드를 사용하여 교체 주석을 비교합니다 |
| [hashCode()](#hashCode--) | 교체 주석의 HashCode를 반환합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ReplacementAnnotation() {#ReplacementAnnotation--}
```
public ReplacementAnnotation()
```


새 인스턴스를 초기화합니다 [ReplacementAnnotation](../../com.groupdocs.annotation.models.annotationmodels/replacementannotation) 클래스.

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


주석 텍스트 글꼴 색상을 가져오거나 설정합니다

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


주석 텍스트 글꼴 색상을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


주석 배경 색상을 가져옵니다

**Returns:**
java.lang.Integer -
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
```


주석 배경 색을 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getFontSize() {#getFontSize--}
```
public final Double getFontSize()
```


주석 텍스트 글꼴 크기를 가져오거나 설정합니다

**Returns:**
java.lang.Double -
### setFontSize(Double value) {#setFontSize-java.lang.Double-}
```
public final void setFontSize(Double value)
```


주석 텍스트 글꼴 크기를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Double |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


주석 불투명도를 가져오거나 설정합니다

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


주석 불투명도를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Double |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


텍스트가 있는 사각형을 설명하는 점들의 컬렉션을 가져오거나 설정합니다

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


텍스트가 있는 사각형을 설명하는 점들의 컬렉션을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.util.List<com.groupdocs.annotation.models.Point> |  |

### getTextToReplace() {#getTextToReplace--}
```
public final String getTextToReplace()
```


교체될 텍스트를 가져오거나 설정합니다

**Returns:**
java.lang.String -
### setTextToReplace(String value) {#setTextToReplace-java.lang.String-}
```
public final void setTextToReplace(String value)
```


교체될 텍스트를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### equals(ReplacementAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ReplacementAnnotation-}
```
public final boolean equals(ReplacementAnnotation other)
```


IEquatable Equals 메서드를 사용하여 교체 주석을 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [ReplacementAnnotation](../../com.groupdocs.annotation.models.annotationmodels/replacementannotation) | 현재 객체와 비교할 ReplacementAnnotation 객체 |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


표준 객체 Equals 메서드를 사용하여 교체 주석을 비교합니다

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


교체 주석의 HashCode를 반환합니다

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


동일한 값을 가진 새 인스턴스를 반환합니다

**Returns:**
java.lang.Object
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
