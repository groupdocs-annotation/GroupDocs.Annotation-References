---
title: "ButtonComponent"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "버튼 속성을 나타냅니다"
type: docs
weight: 10
url: /ko/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent)
```
public class ButtonComponent extends AnnotationBase implements IButtonComponent
```

버튼 속성을 나타냅니다

--------------------

 **Learn more** 

 *  
 *  
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [ButtonComponent()](#ButtonComponent--) | 새 인스턴스를 초기화합니다 [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getBox()](#getBox--) | 구성 요소 위치를 가져오거나 설정합니다 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 구성 요소 위치를 가져오거나 설정합니다 |
| [getStyle()](#getStyle--) | 주석 테두리를 가져오거나 설정합니다 |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | 주석 테두리를 가져오거나 설정합니다 |
| [getBorderWidth()](#getBorderWidth--) | 주석 테두리 너비를 가져오거나 설정합니다 |
| [setBorderWidth(Integer value)](#setBorderWidth-java.lang.Integer-) | 주석 테두리 너비를 가져오거나 설정합니다 |
| [getBorderColor()](#getBorderColor--) | 주석 테두리 색상을 가져오거나 설정합니다 |
| [setBorderColor(Integer value)](#setBorderColor-java.lang.Integer-) | 주석 테두리 색상을 가져오거나 설정합니다 |
| [getAlternateName()](#getAlternateName--) | 구성 요소 대체 이름을 가져오거나 설정합니다. 대체 이름은 Adobe Acrobat에서 필드 툴팁으로 사용됩니다. |
| [setAlternateName(String value)](#setAlternateName-java.lang.String-) | 구성 요소 대체 이름을 가져오거나 설정합니다. 대체 이름은 Adobe Acrobat에서 필드 툴팁으로 사용됩니다. |
| [getPartialName()](#getPartialName--) | 구성 요소 부분 이름을 가져오거나 설정합니다 |
| [setPartialName(String value)](#setPartialName-java.lang.String-) | 구성 요소 부분 이름을 가져오거나 설정합니다 |
| [getNormalCaption()](#getNormalCaption--) | 구성 요소 일반 캡션을 가져오거나 설정합니다 |
| [setNormalCaption(String value)](#setNormalCaption-java.lang.String-) | 구성 요소 일반 캡션을 가져오거나 설정합니다 |
| [getRolloverCaption()](#getRolloverCaption--) | 버튼의 롤오버 캡션을 가져오거나 설정합니다. 이 캡션은 사용자가 마우스 버튼을 누르지 않고 커서를 활성 영역으로 이동시킬 때 표시됩니다. |
| [setRolloverCaption(String value)](#setRolloverCaption-java.lang.String-) | 버튼의 롤오버 캡션을 가져오거나 설정합니다. 이 캡션은 사용자가 마우스 버튼을 누르지 않고 커서를 활성 영역으로 이동시킬 때 표시됩니다. |
| [getPenColor()](#getPenColor--) | 구성 요소 펜 색상을 가져오거나 설정합니다 |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | 구성 요소 펜 색상을 가져오거나 설정합니다 |
| [getButtonColor()](#getButtonColor--) | 구성 요소 색상을 가져오거나 설정합니다 |
| [setButtonColor(Integer value)](#setButtonColor-java.lang.Integer-) | 구성 요소 색상을 가져오거나 설정합니다 |
| [equals(ButtonComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-) | IEquatable Equals 메서드를 사용하여 버튼 구성 요소를 비교합니다 |
| [equals(Object obj)](#equals-java.lang.Object-) | 표준 객체 Equals 메서드를 사용하여 버튼 구성 요소를 비교합니다 |
| [hashCode()](#hashCode--) | 버튼 구성 요소의 HashCode를 반환합니다 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ButtonComponent() {#ButtonComponent--}
```
public ButtonComponent()
```


새 인스턴스를 초기화합니다 [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) 클래스.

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

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


주석 테두리를 가져오거나 설정합니다

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


주석 테두리를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Byte |  |

### getBorderWidth() {#getBorderWidth--}
```
public final Integer getBorderWidth()
```


주석 테두리 너비를 가져오거나 설정합니다

**Returns:**
java.lang.Integer -
### setBorderWidth(Integer value) {#setBorderWidth-java.lang.Integer-}
```
public final void setBorderWidth(Integer value)
```


주석 테두리 너비를 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getBorderColor() {#getBorderColor--}
```
public final Integer getBorderColor()
```


주석 테두리 색상을 가져오거나 설정합니다

**Returns:**
java.lang.Integer -
### setBorderColor(Integer value) {#setBorderColor-java.lang.Integer-}
```
public final void setBorderColor(Integer value)
```


주석 테두리 색상을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getAlternateName() {#getAlternateName--}
```
public final String getAlternateName()
```


구성 요소 대체 이름을 가져오거나 설정합니다. 대체 이름은 Adobe Acrobat에서 필드 툴팁으로 사용됩니다.

**Returns:**
java.lang.String -
### setAlternateName(String value) {#setAlternateName-java.lang.String-}
```
public final void setAlternateName(String value)
```


구성 요소 대체 이름을 가져오거나 설정합니다. 대체 이름은 Adobe Acrobat에서 필드 툴팁으로 사용됩니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getPartialName() {#getPartialName--}
```
public final String getPartialName()
```


구성 요소 부분 이름을 가져오거나 설정합니다

**Returns:**
java.lang.String -
### setPartialName(String value) {#setPartialName-java.lang.String-}
```
public final void setPartialName(String value)
```


구성 요소 부분 이름을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getNormalCaption() {#getNormalCaption--}
```
public final String getNormalCaption()
```


구성 요소 일반 캡션을 가져오거나 설정합니다

**Returns:**
java.lang.String -
### setNormalCaption(String value) {#setNormalCaption-java.lang.String-}
```
public final void setNormalCaption(String value)
```


구성 요소 일반 캡션을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getRolloverCaption() {#getRolloverCaption--}
```
public final String getRolloverCaption()
```


버튼의 롤오버 캡션을 가져오거나 설정합니다. 이 캡션은 사용자가 마우스 버튼을 누르지 않고 커서를 활성 영역으로 이동시킬 때 표시됩니다.

**Returns:**
java.lang.String -
### setRolloverCaption(String value) {#setRolloverCaption-java.lang.String-}
```
public final void setRolloverCaption(String value)
```


버튼의 롤오버 캡션을 가져오거나 설정합니다. 이 캡션은 사용자가 마우스 버튼을 누르지 않고 커서를 활성 영역으로 이동시킬 때 표시됩니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


구성 요소 펜 색상을 가져오거나 설정합니다

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


구성 요소 펜 색상을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### getButtonColor() {#getButtonColor--}
```
public final Integer getButtonColor()
```


구성 요소 색상을 가져오거나 설정합니다

**Returns:**
java.lang.Integer -
### setButtonColor(Integer value) {#setButtonColor-java.lang.Integer-}
```
public final void setButtonColor(Integer value)
```


구성 요소 색상을 가져오거나 설정합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.Integer |  |

### equals(ButtonComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-}
```
public final boolean equals(ButtonComponent other)
```


IEquatable Equals 메서드를 사용하여 버튼 구성 요소를 비교합니다

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| other | [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) | 현재 객체와 비교할 ButtonComponent 객체 |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


표준 객체 Equals 메서드를 사용하여 버튼 구성 요소를 비교합니다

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


버튼 구성 요소의 HashCode를 반환합니다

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
