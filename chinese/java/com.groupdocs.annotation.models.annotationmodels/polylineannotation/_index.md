---
title: "PolylineAnnotation"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示折线注释属性"
type: docs
weight: 19
url: /zh/java/com.groupdocs.annotation.models.annotationmodels/polylineannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase), com.groupdocs.annotation.models.annotationmodels.AnnotationBasePropsV3

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPolylineAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipolylineannotation)
```
public class PolylineAnnotation extends AnnotationBasePropsV3 implements IPolylineAnnotation
```

表示折线注释属性
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [PolylineAnnotation()](#PolylineAnnotation--) | 初始化 [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getSvgPath()](#getSvgPath--) | 获取或设置注释的 SVG 路径 |
| [setSvgPath(String value)](#setSvgPath-java.lang.String-) | 获取或设置注释的 SVG 路径 |
| [equals(PolylineAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PolylineAnnotation-) | 使用 IEquatable Equals 方法比较 Polyline 注释 |
| [equals(Object o)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较 Polyline 注释 |
| [hashCode()](#hashCode--) | 返回 Polyline 注释的哈希码 |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PolylineAnnotation() {#PolylineAnnotation--}
```
public PolylineAnnotation()
```


初始化 [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) 类的新实例。

### getSvgPath() {#getSvgPath--}
```
public final String getSvgPath()
```


获取或设置注释的 SVG 路径

**Returns:**
java.lang.String -
### setSvgPath(String value) {#setSvgPath-java.lang.String-}
```
public final void setSvgPath(String value)
```


获取或设置注释的 SVG 路径

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### equals(PolylineAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PolylineAnnotation-}
```
public final boolean equals(PolylineAnnotation other)
```


使用 IEquatable Equals 方法比较 Polyline 注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [PolylineAnnotation](../../com.groupdocs.annotation.models.annotationmodels/polylineannotation) | 用于与当前对象比较的 PolylineAnnotation 对象 |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


使用标准对象 Equals 方法比较 Polyline 注释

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


返回 Polyline 注释的哈希码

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
