---
title: "AreaAnnotation"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示区域注释属性"
type: docs
weight: 11
url: /zh/java/com.groupdocs.annotation.models.annotationmodels/areaannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase), com.groupdocs.annotation.models.annotationmodels.AnnotationBaseProps

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IAreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iareaannotation)
```
public class AreaAnnotation extends AnnotationBaseProps implements IAreaAnnotation
```

表示区域注释属性
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [AreaAnnotation()](#AreaAnnotation--) | 初始化 [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getPenStyle()](#getPenStyle--) | 获取或设置注释笔样式 |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | 获取或设置注释笔样式 |
| [equals(AreaAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.AreaAnnotation-) | 使用 IEquatable Equals 方法比较 Area 注释 |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [equals(Object o)](#equals-java.lang.Object-) |  |
| [hashCode()](#hashCode--) |  |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AreaAnnotation() {#AreaAnnotation--}
```
public AreaAnnotation()
```


初始化 [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) 类的新实例。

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

### equals(AreaAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.AreaAnnotation-}
```
public final boolean equals(AreaAnnotation other)
```


使用 IEquatable Equals 方法比较 Area 注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) | 用于与当前对象比较的 AreaAnnotation 对象 |

**Returns:**
boolean -
### deepClone() {#deepClone--}
```
public Object deepClone()
```


返回具有相同值的新实例

**Returns:**
java.lang.Object -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


使用标准对象 Equals 方法比较基础注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


返回 AnnotationBase 的 Message、PageNumber 和 Type 属性的哈希码

**Returns:**
int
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
