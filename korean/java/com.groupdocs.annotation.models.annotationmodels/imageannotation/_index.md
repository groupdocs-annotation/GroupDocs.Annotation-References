---
title: "ImageAnnotation"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "이미지 주석 속성을 나타냅니다"
type: docs
weight: 16
url: /ko/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

이미지 주석 속성을 나타냅니다

--------------------

 **Learn more** 

 *  
 *  
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | 새 인스턴스를 초기화합니다 [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getBox()](#getBox--) | 주석 위치를 가져오거나 설정합니다 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 주석 위치를 가져오거나 설정합니다 |
| [getImagePath()](#getImagePath--) | 이미지 경로를 가져오거나 설정합니다 |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | 이미지 경로를 가져오거나 설정합니다 |
| [getImageData()](#getImageData--) | 이미지 데이터를 가져오거나 설정합니다 |
| [setImageData(String value)](#setImageData-java.lang.String-) | 이미지 데이터를 가져오거나 설정합니다 |
| [getImageExtension()](#getImageExtension--) | 이미지 데이터를 가져오거나 설정합니다 |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | 주석 불투명도를 가져오거나 설정합니다 |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | 주석 불투명도를 가져오거나 설정합니다 |
| [getAngle()](#getAngle--) | 주석 회전 각도를 가져오거나 설정합니다 |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | 주석 회전 각도를 가져오거나 설정합니다 |
| [getZIndex()](#getZIndex--) | z-index를 가져오거나 설정합니다. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | 주석 펜 색상을 가져오거나 설정합니다 |
| [getImage()](#getImage--) | 이미지 객체를 가져옵니다 |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | IEquatable Equals 메서드를 사용하여 Image Annotations를 비교합니다 |
| [equals(Object o)](#equals-java.lang.Object-) | 표준 객체 Equals 메서드를 사용하여 Image Annotations를 비교합니다 |
| [hashCode()](#hashCode--) | Image Annotation의 HashCode를 반환합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


새 인스턴스를 초기화합니다 [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) 클래스.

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

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


이미지 경로를 가져오거나 설정합니다

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


이미지 경로를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


이미지 데이터를 가져오거나 설정합니다

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


이미지 데이터를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


이미지 데이터를 가져오거나 설정합니다

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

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


주석 회전 각도를 가져오거나 설정합니다

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


주석 회전 각도를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


z-index를 가져오거나 설정합니다. 기본값은 0입니다

이 **z-index** 속성은 요소의 스택 순서를 지정합니다.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


주석 펜 색상을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


이미지 객체를 가져옵니다

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


IEquatable Equals 메서드를 사용하여 Image Annotations를 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | 현재 객체와 비교할 ImageAnnotation 객체 |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


표준 객체 Equals 메서드를 사용하여 Image Annotations를 비교합니다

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


Image Annotation의 HashCode를 반환합니다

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
