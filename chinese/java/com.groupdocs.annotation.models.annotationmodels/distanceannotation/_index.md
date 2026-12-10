---
title: "DistanceAnnotation"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示距离注释属性"
type: docs
weight: 13
url: /zh/java/com.groupdocs.annotation.models.annotationmodels/distanceannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IDistanceAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/idistanceannotation)
```
public class DistanceAnnotation extends AnnotationBase implements IDistanceAnnotation
```

表示距离注释属性
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [DistanceAnnotation()](#DistanceAnnotation--) | 初始化 [DistanceAnnotation](../../com.groupdocs.annotation.models.annotationmodels/distanceannotation) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getBox()](#getBox--) | 获取或设置注释位置 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 获取或设置注释位置 |
| [getOpacity()](#getOpacity--) | 获取或设置注释不透明度 |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | 获取或设置注释不透明度 |
| [getPenColor()](#getPenColor--) | 获取或设置注释笔颜色 |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | 获取或设置注释笔颜色 |
| [getPenStyle()](#getPenStyle--) | 获取或设置注释笔样式 |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | 获取或设置注释笔样式 |
| [getPenWidth()](#getPenWidth--) | 获取或设置注释笔宽度 |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | 获取或设置注释笔宽度 |
| [equals(DistanceAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.DistanceAnnotation-) | 使用 IEquatable Equals 方法比较 Distance 注释 |
| [equals(Object o)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较 Distance 注释 |
| [hashCode()](#hashCode--) | 返回 Distance 注释的 HashCode |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DistanceAnnotation() {#DistanceAnnotation--}
```
public DistanceAnnotation()
```


初始化 [DistanceAnnotation](../../com.groupdocs.annotation.models.annotationmodels/distanceannotation) 类的新实例。

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


获取或设置注释位置

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle) - 
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


获取或设置注释位置

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


获取或设置注释不透明度

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


获取或设置注释不透明度

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Double |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


获取或设置注释笔颜色

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


获取或设置注释笔颜色

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


获取或设置注释笔样式

**Returns:**
java.lang.Byte -
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


获取或设置注释笔样式

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


获取或设置注释笔宽度

**Returns:**
java.lang.Byte -
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


获取或设置注释笔宽度

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Byte |  |

### equals(DistanceAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.DistanceAnnotation-}
```
public final boolean equals(DistanceAnnotation other)
```


使用 IEquatable Equals 方法比较 Distance 注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [DistanceAnnotation](../../com.groupdocs.annotation.models.annotationmodels/distanceannotation) | 用于与当前对象比较的 DistanceAnnotation 对象 |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


使用标准对象 Equals 方法比较 Distance 注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| o | java.lang.Object | 用于与当前对象比较的对象 |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


返回 Distance 注释的 HashCode

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


返回具有相同值的新实例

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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
