---
title: "Point"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示点。"
type: docs
weight: 12
url: /zh/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

表示点。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | 初始化一个新的 [Point](../../com.groupdocs.annotation.models/point) 结构体实例。 |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | 初始化一个新的 [Point](../../com.groupdocs.annotation.models/point) 类实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | 比较两个 Point 对象。 |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | 比较两个 Point 对象。 |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | 获取或设置 x。 |
| [setX(float value)](#setX-float-) | 获取或设置 x。 |
| [getY()](#getY--) | 获取或设置 y。 |
| [setY(float value)](#setY-float-) | 获取或设置 y。 |
| [equals(Object obj)](#equals-java.lang.Object-) | 确定指定的点是否等于当前点。 |
| [hashCode()](#hashCode--) | 充当默认哈希函数。 |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


初始化一个新的 [Point](../../com.groupdocs.annotation.models/point) 结构体实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | float | 该 x。 |
| y | float | 该 y。 |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


初始化一个新的 [Point](../../com.groupdocs.annotation.models/point) 类实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | 点源。 |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


比较两个 Point 对象。结果指定两个 Point 对象的 Point.X 和 Point.Y 属性值是否相等。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | 要比较的 Point。 |
| right | [Point](../../com.groupdocs.annotation.models/point) | 要比较的 Point。 |

**Returns:**
布尔值 - 如果左侧和右侧的 Point.X 和 Point.Y 值相等则为 true；否则为 false。
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


比较两个 Point 对象。结果指定两个 Point 对象的 Point.X 和 Point.Y 属性值是否不相等。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | 要比较的 Point。 |
| right | [Point](../../com.groupdocs.annotation.models/point) | 要比较的 Point。 |

**Returns:**
布尔值 - 如果左侧和右侧的 Point.X 和 Point.Y 值不相等则为 true；否则为 false。
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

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

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


确定指定的点是否等于当前点。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object | 要与当前点比较的点。 |

**Returns:**
boolean -   如果指定的点等于当前点；否则，  。
### hashCode() {#hashCode--}
```
public int hashCode()
```


充当默认哈希函数。

**Returns:**
int - 当前点的哈希码。
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
