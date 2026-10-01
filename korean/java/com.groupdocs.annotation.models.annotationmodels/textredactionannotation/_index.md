---
title: "TextRedactionAnnotation"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "텍스트 편집 주석 속성을 나타냅니다"
type: docs
weight: 26
url: /ko/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

텍스트 편집 주석 속성을 나타냅니다
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | 새 인스턴스를 초기화합니다 [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getFontColor()](#getFontColor--) | 주석 텍스트 글꼴 색상을 가져오거나 설정합니다 |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | 주석 텍스트 글꼴 색상을 가져오거나 설정합니다 |
| [getPoints()](#getPoints--) | 텍스트가 있는 사각형을 설명하는 점들의 컬렉션을 가져오거나 설정합니다 |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | 텍스트가 있는 사각형을 설명하는 점들의 컬렉션을 가져오거나 설정합니다 |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | IEquatable Equals 메서드를 사용하여 텍스트 가리기 주석을 비교합니다 |
| [equals(Object o)](#equals-java.lang.Object-) | 표준 객체 Equals 메서드를 사용하여 텍스트 가리기 주석을 비교합니다 |
| [hashCode()](#hashCode--) | 텍스트 가리기 주석의 HashCode를 반환합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


새 인스턴스를 초기화합니다 [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) 클래스.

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

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


IEquatable Equals 메서드를 사용하여 텍스트 가리기 주석을 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | 현재 객체와 비교할 TextRedactionAnnotation 객체 |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


표준 객체 Equals 메서드를 사용하여 텍스트 가리기 주석을 비교합니다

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


텍스트 가리기 주석의 HashCode를 반환합니다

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
