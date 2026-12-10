---
title: "HighlightAnnotation"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示高亮注释属性"
type: docs
weight: 15
url: /zh/java/com.groupdocs.annotation.models.annotationmodels/highlightannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IHighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ihighlightannotation)
```
public class HighlightAnnotation extends AnnotationBase implements IHighlightAnnotation
```

表示高亮注释属性
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [HighlightAnnotation()](#HighlightAnnotation--) | 初始化 [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getBackgroundColor()](#getBackgroundColor--) | 获取或设置注释背景颜色 |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | 获取或设置注释背景颜色 |
| [getFontColor()](#getFontColor--) | 获取或设置注释文本字体颜色 |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | 获取或设置注释文本字体颜色 |
| [getOpacity()](#getOpacity--) | 获取或设置注释不透明度 |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | 获取或设置注释不透明度 |
| [getPoints()](#getPoints--) | 获取或设置描述带文本矩形的点集合 |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | 获取或设置描述带文本矩形的点集合 |
| [equals(HighlightAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.HighlightAnnotation-) | 使用 IEquatable Equals 方法比较 Highlight Annotations |
| [equals(Object obj)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较 Highlight Annotations |
| [hashCode()](#hashCode--) | 返回 Highlight Annotation 的哈希码 |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### HighlightAnnotation() {#HighlightAnnotation--}
```
public HighlightAnnotation()
```


初始化 [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) 类的新实例。

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


获取或设置注释背景颜色

**Returns:**
java.lang.Integer
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
```


获取或设置注释背景颜色

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


获取或设置注释文本字体颜色

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


获取或设置注释文本字体颜色

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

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

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


获取或设置描述带文本矩形的点集合

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


获取或设置描述带文本矩形的点集合

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.List<com.groupdocs.annotation.models.Point> |  |

### equals(HighlightAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.HighlightAnnotation-}
```
public final boolean equals(HighlightAnnotation other)
```


使用 IEquatable Equals 方法比较 Highlight Annotations

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) | 用于与当前对象比较的 HighlightAnnotation 对象 |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


使用标准对象 Equals 方法比较 Highlight Annotations

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object | 用于与当前对象比较的对象 |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


返回 Highlight Annotation 的哈希码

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
