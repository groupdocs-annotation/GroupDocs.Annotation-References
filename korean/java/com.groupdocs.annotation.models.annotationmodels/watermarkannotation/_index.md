---
title: "WatermarkAnnotation"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "워터마크 주석 속성을 나타냅니다"
type: docs
weight: 28
url: /ko/java/com.groupdocs.annotation.models.annotationmodels/watermarkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IWatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iwatermarkannotation)
```
public class WatermarkAnnotation extends AnnotationBase implements IWatermarkAnnotation
```

워터마크 주석 속성을 나타냅니다
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [WatermarkAnnotation()](#WatermarkAnnotation--) | 새 인스턴스를 초기화합니다 [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getBox()](#getBox--) | 주석 위치를 가져오거나 설정합니다 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 주석 위치를 가져오거나 설정합니다 |
| [getAutoScale()](#getAutoScale--) | watermar에 대한 자동 스케일을 가져오거나 설정합니다 |
| [setAutoScale(Boolean value)](#setAutoScale-java.lang.Boolean-) | watermar에 대한 자동 스케일을 가져오거나 설정합니다 |
| [getText()](#getText--) | 워터마크 텍스트를 가져오거나 설정합니다 |
| [setText(String value)](#setText-java.lang.String-) | 워터마크 텍스트를 가져오거나 설정합니다 |
| [getFontColor()](#getFontColor--) | 워터마크 텍스트 폰트 색상을 가져오거나 설정합니다 |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | 워터마크 텍스트 폰트 색상을 가져오거나 설정합니다 |
| [getFontFamily()](#getFontFamily--) | 워터마크 텍스트 폰트 패밀리를 가져오거나 설정합니다 |
| [setFontFamily(String value)](#setFontFamily-java.lang.String-) | 워터마크 텍스트 폰트 패밀리를 가져오거나 설정합니다 |
| [getFontSize()](#getFontSize--) | 워터마크 텍스트 폰트 크기를 가져오거나 설정합니다 |
| [setFontSize(Double value)](#setFontSize-java.lang.Double-) | 워터마크 텍스트 폰트 크기를 가져오거나 설정합니다 |
| [getOpacity()](#getOpacity--) | 주석 불투명도를 가져오거나 설정합니다 |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | 주석 불투명도를 가져오거나 설정합니다 |
| [getAngle()](#getAngle--) | 워터마크 회전 각도를 가져오거나 설정합니다 |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | 워터마크 회전 각도를 가져오거나 설정합니다 |
| [equals(WatermarkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.WatermarkAnnotation-) | IEquatable Equals 메서드를 사용하여 워터마크 주석을 비교합니다 |
| [equals(Object o)](#equals-java.lang.Object-) | 표준 객체 Equals 메서드를 사용하여 워터마크 주석을 비교합니다 |
| [hashCode()](#hashCode--) | 워터마크 주석의 HashCode를 반환합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [getHorizontalAlignment()](#getHorizontalAlignment--) | 문서에서 워터마크 수평 정렬을 가져오거나 설정합니다 |
| [setHorizontalAlignment(Integer value)](#setHorizontalAlignment-java.lang.Integer-) | 문서에서 워터마크 수평 정렬을 가져오거나 설정합니다 |
| [getVerticalAlignment()](#getVerticalAlignment--) | 문서에서 워터마크 수직 정렬을 가져오거나 설정합니다 |
| [setVerticalAlignment(Integer value)](#setVerticalAlignment-java.lang.Integer-) | 문서에서 워터마크 수직 정렬을 가져오거나 설정합니다 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### WatermarkAnnotation() {#WatermarkAnnotation--}
```
public WatermarkAnnotation()
```


새 인스턴스를 초기화합니다 [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation) 클래스.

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

### getAutoScale() {#getAutoScale--}
```
public final Boolean getAutoScale()
```


watermar에 대한 자동 스케일을 가져오거나 설정합니다

**Returns:**
java.lang.Boolean -
### setAutoScale(Boolean value) {#setAutoScale-java.lang.Boolean-}
```
public final void setAutoScale(Boolean value)
```


watermar에 대한 자동 스케일을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Boolean |  |

### getText() {#getText--}
```
public final String getText()
```


워터마크 텍스트를 가져오거나 설정합니다

**Returns:**
java.lang.String -
### setText(String value) {#setText-java.lang.String-}
```
public final void setText(String value)
```


워터마크 텍스트를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


워터마크 텍스트 폰트 색상을 가져오거나 설정합니다

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


워터마크 텍스트 폰트 색상을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getFontFamily() {#getFontFamily--}
```
public final String getFontFamily()
```


워터마크 텍스트 폰트 패밀리를 가져오거나 설정합니다

**Returns:**
java.lang.String -
### setFontFamily(String value) {#setFontFamily-java.lang.String-}
```
public final void setFontFamily(String value)
```


워터마크 텍스트 폰트 패밀리를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getFontSize() {#getFontSize--}
```
public final Double getFontSize()
```


워터마크 텍스트 폰트 크기를 가져오거나 설정합니다

**Returns:**
java.lang.Double -
### setFontSize(Double value) {#setFontSize-java.lang.Double-}
```
public final void setFontSize(Double value)
```


워터마크 텍스트 폰트 크기를 가져오거나 설정합니다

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

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


워터마크 회전 각도를 가져오거나 설정합니다

**Returns:**
java.lang.Double -
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


워터마크 회전 각도를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Double |  |

### equals(WatermarkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.WatermarkAnnotation-}
```
public final boolean equals(WatermarkAnnotation other)
```


IEquatable Equals 메서드를 사용하여 워터마크 주석을 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation) | 현재 객체와 비교할 WatermarkAnnotation 객체 |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


표준 객체 Equals 메서드를 사용하여 워터마크 주석을 비교합니다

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


워터마크 주석의 HashCode를 반환합니다

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


동일한 값을 가진 새 인스턴스를 반환합니다

**Returns:**
java.lang.Object -
### getHorizontalAlignment() {#getHorizontalAlignment--}
```
public final Integer getHorizontalAlignment()
```


문서에서 워터마크 수평 정렬을 가져오거나 설정합니다

**Returns:**
java.lang.Integer -
### setHorizontalAlignment(Integer value) {#setHorizontalAlignment-java.lang.Integer-}
```
public final void setHorizontalAlignment(Integer value)
```


문서에서 워터마크 수평 정렬을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getVerticalAlignment() {#getVerticalAlignment--}
```
public final Integer getVerticalAlignment()
```


문서에서 워터마크 수직 정렬을 가져오거나 설정합니다

**Returns:**
java.lang.Integer -
### setVerticalAlignment(Integer value) {#setVerticalAlignment-java.lang.Integer-}
```
public final void setVerticalAlignment(Integer value)
```


문서에서 워터마크 수직 정렬을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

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
