---
title: "PointAnnotation"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示点注释属性"
type: docs
weight: 18
url: /zh/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

表示点注释属性
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | 初始化 [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getBox()](#getBox--) | 获取或设置注释位置 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 获取或设置注释位置 |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | 使用 IEquatable Equals 方法比较 Point 注释 |
| [equals(Object o)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较 Point 注释 |
| [hashCode()](#hashCode--) | 返回 Point 注释的哈希码 |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


初始化 [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) 类的新实例。

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


获取或设置注释位置

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


获取或设置注释位置

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


使用 IEquatable Equals 方法比较 Point 注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | 用于与当前对象比较的 PointAnnotation 对象 |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


使用标准对象 Equals 方法比较 Point 注释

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


返回 Point 注释的哈希码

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
