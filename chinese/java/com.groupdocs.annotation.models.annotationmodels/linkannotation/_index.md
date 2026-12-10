---
title: "LinkAnnotation"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示链接注释属性"
type: docs
weight: 17
url: /zh/java/com.groupdocs.annotation.models.annotationmodels/linkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ILinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation)
```
public class LinkAnnotation extends AnnotationBase implements ILinkAnnotation
```

表示链接注释属性
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [LinkAnnotation()](#LinkAnnotation--) | 初始化 [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getFontColor()](#getFontColor--) | 获取或设置注释文本字体颜色 |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | 获取或设置注释文本字体颜色 |
| [getBackgroundColor()](#getBackgroundColor--) | 获取或设置注释文本字体颜色 |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | 获取或设置注释文本字体颜色 |
| [getOpacity()](#getOpacity--) | 获取或设置注释不透明度 |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | 获取或设置注释不透明度 |
| [getPoints()](#getPoints--) | 坐标 |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | 坐标 |
| [getUrl()](#getUrl--) | 获取或设置注释链接 URL |
| [setUrl(String value)](#setUrl-java.lang.String-) | 获取或设置注释链接 URL |
| [equals(LinkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-) | 使用 IEquatable Equals 方法比较 Link 注释 |
| [equals(Object o)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较 Link 注释 |
| [hashCode()](#hashCode--) | 返回 Link 注释的哈希码 |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### LinkAnnotation() {#LinkAnnotation--}
```
public LinkAnnotation()
```


初始化 [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation) 类的新实例。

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

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


获取或设置注释文本字体颜色

**Returns:**
java.lang.Integer -
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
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


坐标

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


坐标

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.List<com.groupdocs.annotation.models.Point> |  |

### getUrl() {#getUrl--}
```
public final String getUrl()
```


获取或设置注释链接 URL

**Returns:**
java.lang.String -
### setUrl(String value) {#setUrl-java.lang.String-}
```
public final void setUrl(String value)
```


获取或设置注释链接 URL

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### equals(LinkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-}
```
public final boolean equals(LinkAnnotation other)
```


使用 IEquatable Equals 方法比较 Link 注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation) | 用于与当前对象比较的 LinkAnnotation 对象 |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


使用标准对象 Equals 方法比较 Link 注释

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


返回 Link 注释的哈希码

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
