---
title: "Rectangle"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示矩形。"
type: docs
weight: 13
url: /zh/java/com.groupdocs.annotation.models/rectangle/
---
**Inheritance:**
java.lang.Object
```
public class Rectangle
```

表示矩形。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [Rectangle()](#Rectangle--) |  |
| [Rectangle(float x, float y, float width, float height)](#Rectangle-float-float-float-float-) | 初始化 [Rectangle](../../com.groupdocs.annotation.models/rectangle) 类的新实例。 |
| [Rectangle(Rectangle rectangle)](#Rectangle-com.groupdocs.annotation.models.Rectangle-) | 初始化 [Rectangle](../../com.groupdocs.annotation.models/rectangle) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [opEquality(Rectangle left, Rectangle right)](#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | 比较两个 Rectangle 对象。 |
| [opInequality(Rectangle left, Rectangle right)](#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | 比较两个 Rectangle 对象。 |
| [equals(Rectangle obj1, Rectangle obj2)](#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) |  |
| [getX()](#getX--) | 获取或设置 x。 |
| [setX(float value)](#setX-float-) | 获取或设置 x。 |
| [getY()](#getY--) | 获取或设置 y。 |
| [setY(float value)](#setY-float-) | 获取或设置 y。 |
| [getWidth()](#getWidth--) | 获取或设置宽度。 |
| [setWidth(float value)](#setWidth-float-) | 获取或设置宽度。 |
| [getHeight()](#getHeight--) | 获取或设置高度。 |
| [setHeight(float value)](#setHeight-float-) | 获取或设置高度。 |
| [equals(Object obj)](#equals-java.lang.Object-) | 确定指定的矩形是否等于当前矩形。 |
| [hashCode()](#hashCode--) | 充当默认哈希函数。 |
| [toString()](#toString--) |  |
### Rectangle() {#Rectangle--}
```
public Rectangle()
```


### Rectangle(float x, float y, float width, float height) {#Rectangle-float-float-float-float-}
```
public Rectangle(float x, float y, float width, float height)
```


初始化 [Rectangle](../../com.groupdocs.annotation.models/rectangle) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | float | 该 x。 |
| y | float | 该 y。 |
| 宽度 | float | 该宽度。 |
| 高度 | float | 该高度。 |

### Rectangle(Rectangle rectangle) {#Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public Rectangle(Rectangle rectangle)
```


初始化 [Rectangle](../../com.groupdocs.annotation.models/rectangle) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rectangle | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | 该矩形。 |

### opEquality(Rectangle left, Rectangle right) {#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opEquality(Rectangle left, Rectangle right)
```


比较两个 Rectangle 对象。结果指定两个 Rectangle 对象的 Rectangle.X、Rectangle.Y、Rectangle.Width 和 Rectangle.Height 属性的值是否相等。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | 用于比较的 Rectangle。 |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | 用于比较的 Rectangle。 |

**Returns:**
布尔值 - 如果左侧和右侧的 Rectangle.X、Rectangle.Y、Rectangle.Width 和 Rectangle.Height 值相等，则为 true；否则为 false。
### opInequality(Rectangle left, Rectangle right) {#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opInequality(Rectangle left, Rectangle right)
```


比较两个 Rectangle 对象。结果指定两个 Rectangle 对象的 Rectangle.X、Rectangle.Y、Rectangle.Width 和 Rectangle.Height 属性的值是否不相等。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | 用于比较的 Rectangle。 |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | 用于比较的 Rectangle。 |

**Returns:**
布尔值 - 如果左侧和右侧的 Rectangle.X、Rectangle.Y、Rectangle.Width 和 Rectangle.Height 值不相等，则为 true；否则为 false。
### equals(Rectangle obj1, Rectangle obj2) {#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean equals(Rectangle obj1, Rectangle obj2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj1 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |
| obj2 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


获取或设置 x。

值：该 x。

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


获取或设置 x。

值：该 x。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | float |  |

### getY() {#getY--}
```
public final float getY()
```


获取或设置 y。

值：该 y。

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


获取或设置 y。

值：该 y。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | float |  |

### getWidth() {#getWidth--}
```
public final float getWidth()
```


获取或设置宽度。

值：该宽度。

**Returns:**
float -
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


获取或设置宽度。

值：该宽度。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | float |  |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


获取或设置高度。

值：该高度。

**Returns:**
float -
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


获取或设置高度。

值：该高度。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


确定指定的矩形是否等于当前矩形。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object | 用于与当前矩形比较的矩形。 |

**Returns:**
布尔值 - 如果指定的矩形等于当前矩形，则为 true；否则为 false。
### hashCode() {#hashCode--}
```
public int hashCode()
```


充当默认哈希函数。

**Returns:**
int - 当前矩形的哈希码。
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
