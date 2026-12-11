---
title: "DropdownComponent"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "드롭다운 구성 요소 속성을 나타냅니다"
type: docs
weight: 12
url: /ko/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

드롭다운 구성 요소 속성을 나타냅니다

--------------------

 **Learn more** 

 *  
 *  
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | 새 인스턴스를 초기화합니다 [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getOptions()](#getOptions--) | 구성 요소를 클릭했을 때 표시되는 옵션(드롭다운 항목) 목록 |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | 구성 요소를 클릭했을 때 표시되는 옵션(드롭다운 항목) 목록 |
| [getSelectedOption()](#getSelectedOption--) | 기본적으로 선택될 옵션 번호 |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | 기본적으로 선택될 옵션 번호 |
| [getPlaceholder()](#getPlaceholder--) | 아직 옵션이 선택되지 않았을 때 표시되는 텍스트 |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | 아직 옵션이 선택되지 않았을 때 표시되는 텍스트 |
| [getBox()](#getBox--) | 구성 요소 위치를 가져오거나 설정합니다 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 구성 요소 위치를 가져오거나 설정합니다 |
| [getPenColor()](#getPenColor--) | 구성 요소 펜 색상을 가져오거나 설정합니다 |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | 구성 요소 펜 색상을 가져오거나 설정합니다 |
| [getPenStyle()](#getPenStyle--) | 구성 요소 펜 스타일을 가져오거나 설정합니다 |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | 구성 요소 펜 스타일을 가져오거나 설정합니다 |
| [getPenWidth()](#getPenWidth--) | 구성 요소 펜 너비를 가져오거나 설정합니다 |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | 구성 요소 펜 너비를 가져오거나 설정합니다 |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | IEquatable Equals 메서드를 사용하여 Dropdown 구성 요소를 비교합니다 |
| [equals(Object obj)](#equals-java.lang.Object-) | 표준 객체 Equals 메서드를 사용하여 Dropdown 구성 요소를 비교합니다 |
| [hashCode()](#hashCode--) | Dropdown 구성 요소의 HashCode를 반환합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


새 인스턴스를 초기화합니다 [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) 클래스.

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


구성 요소를 클릭했을 때 표시되는 옵션(드롭다운 항목) 목록

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


구성 요소를 클릭했을 때 표시되는 옵션(드롭다운 항목) 목록

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


기본적으로 선택될 옵션 번호

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


기본적으로 선택될 옵션 번호

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


아직 옵션이 선택되지 않았을 때 표시되는 텍스트

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


아직 옵션이 선택되지 않았을 때 표시되는 텍스트

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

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


구성 요소 펜 색상을 가져오거나 설정합니다

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


구성 요소 펜 색상을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


구성 요소 펜 스타일을 가져오거나 설정합니다

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


구성 요소 펜 스타일을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


구성 요소 펜 너비를 가져오거나 설정합니다

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


구성 요소 펜 너비를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


IEquatable Equals 메서드를 사용하여 Dropdown 구성 요소를 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | 현재 객체와 비교하기 위한 DropdownComponent 객체 |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


표준 객체 Equals 메서드를 사용하여 Dropdown 구성 요소를 비교합니다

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


Dropdown 구성 요소의 HashCode를 반환합니다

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
