---
title: "CheckBoxComponent"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "체크박스 속성을 나타냅니다"
type: docs
weight: 11
url: /ko/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.ICheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent)
```
public class CheckBoxComponent extends AnnotationBase implements ICheckBoxComponent
```

체크박스 속성을 나타냅니다

--------------------

 **Learn more** 

 *  
 *  
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [CheckBoxComponent()](#CheckBoxComponent--) | 새 인스턴스를 초기화합니다 [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getChecked()](#getChecked--) | 구성 요소의 선택 상태를 가져오거나 설정합니다 |
| [setChecked(boolean value)](#setChecked-boolean-) | 구성 요소의 선택 상태를 가져오거나 설정합니다 |
| [getBox()](#getBox--) | 구성 요소 위치를 가져오거나 설정합니다 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 구성 요소 위치를 가져오거나 설정합니다 |
| [getPenColor()](#getPenColor--) | 구성 요소 색상을 가져오거나 설정합니다 |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | 구성 요소 색상을 가져오거나 설정합니다 |
| [getStyle()](#getStyle--) | 스타일 상자를 가져오거나 설정합니다 |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | 스타일 상자를 가져오거나 설정합니다 |
| [equals(CheckBoxComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-) | IEquatable Equals 메서드를 사용하여 CheckBox 구성 요소를 비교합니다 |
| [equals(Object obj)](#equals-java.lang.Object-) | 표준 객체 Equals 메서드를 사용하여 CheckBox 구성 요소를 비교합니다 |
| [hashCode()](#hashCode--) | CheckBox 구성 요소의 HashCode를 반환합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### CheckBoxComponent() {#CheckBoxComponent--}
```
public CheckBoxComponent()
```


새 인스턴스를 초기화합니다 [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) 클래스.

### getChecked() {#getChecked--}
```
public final boolean getChecked()
```


구성 요소의 선택 상태를 가져오거나 설정합니다

**Returns:**
boolean -
### setChecked(boolean value) {#setChecked-boolean-}
```
public final void setChecked(boolean value)
```


구성 요소의 선택 상태를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | boolean |  |

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


구성 요소 위치를 가져오거나 설정합니다

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


구성 요소 위치를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


구성 요소 색상을 가져오거나 설정합니다

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


구성 요소 색상을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


스타일 상자를 가져오거나 설정합니다

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


스타일 상자를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Byte |  |

### equals(CheckBoxComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-}
```
public final boolean equals(CheckBoxComponent other)
```


IEquatable Equals 메서드를 사용하여 CheckBox 구성 요소를 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) | 현재 객체와 비교하기 위한 CheckBoxComponent 객체 |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


표준 객체 Equals 메서드를 사용하여 CheckBox 구성 요소를 비교합니다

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


CheckBox 구성 요소의 HashCode를 반환합니다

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
