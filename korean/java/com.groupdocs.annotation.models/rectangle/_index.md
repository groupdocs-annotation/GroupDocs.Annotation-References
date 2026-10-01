---
title: "Rectangle"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "사각형을 나타냅니다."
type: docs
weight: 13
url: /ko/java/com.groupdocs.annotation.models/rectangle/
---
**Inheritance:**
java.lang.Object
```
public class Rectangle
```

사각형을 나타냅니다.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [Rectangle()](#Rectangle--) |  |
| [Rectangle(float x, float y, float width, float height)](#Rectangle-float-float-float-float-) | 새 인스턴스를 초기화합니다 [Rectangle](../../com.groupdocs.annotation.models/rectangle) 클래스. |
| [Rectangle(Rectangle rectangle)](#Rectangle-com.groupdocs.annotation.models.Rectangle-) | 새 인스턴스를 초기화합니다 [Rectangle](../../com.groupdocs.annotation.models/rectangle) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [opEquality(Rectangle left, Rectangle right)](#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | 두 개의 Rectangle 객체를 비교합니다. |
| [opInequality(Rectangle left, Rectangle right)](#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | 두 개의 Rectangle 객체를 비교합니다. |
| [equals(Rectangle obj1, Rectangle obj2)](#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) |  |
| [getX()](#getX--) | x를 가져오거나 설정합니다. |
| [setX(float value)](#setX-float-) | x를 가져오거나 설정합니다. |
| [getY()](#getY--) | y를 가져오거나 설정합니다. |
| [setY(float value)](#setY-float-) | y를 가져오거나 설정합니다. |
| [getWidth()](#getWidth--) | 너비를 가져오거나 설정합니다. |
| [setWidth(float value)](#setWidth-float-) | 너비를 가져오거나 설정합니다. |
| [getHeight()](#getHeight--) | 높이를 가져오거나 설정합니다. |
| [setHeight(float value)](#setHeight-float-) | 높이를 가져오거나 설정합니다. |
| [equals(Object obj)](#equals-java.lang.Object-) | 지정된 사각형이 현재 사각형과 같은지 여부를 결정합니다. |
| [hashCode()](#hashCode--) | 기본 해시 함수로 사용됩니다. |
| [toString()](#toString--) |  |
### Rectangle() {#Rectangle--}
```
public Rectangle()
```


### Rectangle(float x, float y, float width, float height) {#Rectangle-float-float-float-float-}
```
public Rectangle(float x, float y, float width, float height)
```


새 인스턴스를 초기화합니다 [Rectangle](../../com.groupdocs.annotation.models/rectangle) 클래스.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| x | float | x. |
| y | float | y. |
| width | float | width. |
| height | float | height. |

### Rectangle(Rectangle rectangle) {#Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public Rectangle(Rectangle rectangle)
```


새 인스턴스를 초기화합니다 [Rectangle](../../com.groupdocs.annotation.models/rectangle) 클래스.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| rectangle | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | 사각형. |

### opEquality(Rectangle left, Rectangle right) {#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opEquality(Rectangle left, Rectangle right)
```


두 개의 Rectangle 객체를 비교합니다. 결과는 두 Rectangle 객체의 Rectangle.X, Rectangle.Y, Rectangle.Width 및 Rectangle.Height 속성 값이 같은지 여부를 지정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | 비교할 Rectangle. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | 비교할 Rectangle. |

**Returns:**
boolean - left와 right의 Rectangle.X, Rectangle.Y, Rectangle.Width 및 Rectangle.Height 값이 같으면 true; 그렇지 않으면 false.
### opInequality(Rectangle left, Rectangle right) {#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opInequality(Rectangle left, Rectangle right)
```


두 개의 Rectangle 객체를 비교합니다. 결과는 두 Rectangle 객체의 Rectangle.X, Rectangle.Y, Rectangle.Width 및 Rectangle.Height 속성 값이 같지 않은지 여부를 지정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | 비교할 Rectangle. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | 비교할 Rectangle. |

**Returns:**
boolean - left와 right의 Rectangle.X, Rectangle.Y, Rectangle.Width 및 Rectangle.Height 값이 같지 않으면 true; 그렇지 않으면 false.
### equals(Rectangle obj1, Rectangle obj2) {#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean equals(Rectangle obj1, Rectangle obj2)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| obj1 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |
| obj2 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


x를 가져오거나 설정합니다.

값: x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


x를 가져오거나 설정합니다.

값: x.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | float |  |

### getY() {#getY--}
```
public final float getY()
```


y를 가져오거나 설정합니다.

값: y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


y를 가져오거나 설정합니다.

값: y.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | float |  |

### getWidth() {#getWidth--}
```
public final float getWidth()
```


너비를 가져오거나 설정합니다.

값: width.

**Returns:**
float -
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


너비를 가져오거나 설정합니다.

값: width.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | float |  |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


높이를 가져오거나 설정합니다.

값: height.

**Returns:**
float -
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


높이를 가져오거나 설정합니다.

값: height.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


지정된 사각형이 현재 사각형과 같은지 여부를 결정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| obj | java.lang.Object | 현재 rectangle와 비교할 rectangle. |

**Returns:**
boolean - 지정된 rectangle가 현재 rectangle와 같으면 true; 그렇지 않으면 false.
### hashCode() {#hashCode--}
```
public int hashCode()
```


기본 해시 함수로 사용됩니다.

**Returns:**
int - 현재 rectangle에 대한 해시 코드.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
