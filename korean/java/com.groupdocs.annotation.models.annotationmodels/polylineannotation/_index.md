---
title: "PolylineAnnotation"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "폴리라인 주석 속성을 나타냅니다"
type: docs
weight: 19
url: /ko/java/com.groupdocs.annotation.models.annotationmodels/polylineannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase), com.groupdocs.annotation.models.annotationmodels.AnnotationBasePropsV3

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPolylineAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipolylineannotation)
```
public class PolylineAnnotation extends AnnotationBasePropsV3 implements IPolylineAnnotation
```

폴리라인 주석 속성을 나타냅니다
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [PolylineAnnotation()](#PolylineAnnotation--) | 새 인스턴스를 초기화합니다 [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getSvgPath()](#getSvgPath--) | 주석 SVG 경로를 가져오거나 설정합니다 |
| [setSvgPath(String value)](#setSvgPath-java.lang.String-) | 주석 SVG 경로를 가져오거나 설정합니다 |
| [equals(PolylineAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PolylineAnnotation-) | IEquatable Equals 메서드를 사용하여 Polyline 주석을 비교합니다 |
| [equals(Object o)](#equals-java.lang.Object-) | 표준 객체 Equals 메서드를 사용하여 Polyline 주석을 비교합니다 |
| [hashCode()](#hashCode--) | Polyline 주석의 HashCode를 반환합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PolylineAnnotation() {#PolylineAnnotation--}
```
public PolylineAnnotation()
```


새 인스턴스를 초기화합니다 [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) 클래스.

### getSvgPath() {#getSvgPath--}
```
public final String getSvgPath()
```


주석 SVG 경로를 가져오거나 설정합니다

**Returns:**
java.lang.String -
### setSvgPath(String value) {#setSvgPath-java.lang.String-}
```
public final void setSvgPath(String value)
```


주석 SVG 경로를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### equals(PolylineAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PolylineAnnotation-}
```
public final boolean equals(PolylineAnnotation other)
```


IEquatable Equals 메서드를 사용하여 Polyline 주석을 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [PolylineAnnotation](../../com.groupdocs.annotation.models.annotationmodels/polylineannotation) | 현재 객체와 비교할 PolylineAnnotation 객체 |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


표준 객체 Equals 메서드를 사용하여 Polyline 주석을 비교합니다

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


Polyline 주석의 HashCode를 반환합니다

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
