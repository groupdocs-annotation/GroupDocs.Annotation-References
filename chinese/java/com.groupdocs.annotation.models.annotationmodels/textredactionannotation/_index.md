---
title: "TextRedactionAnnotation"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示文本遮蔽注释属性"
type: docs
weight: 26
url: /zh/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

表示文本遮蔽注释属性
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | 初始化 [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getFontColor()](#getFontColor--) | 获取或设置注释文本字体颜色 |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | 获取或设置注释文本字体颜色 |
| [getPoints()](#getPoints--) | 获取或设置描述带文本矩形的点集合 |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | 获取或设置描述带文本矩形的点集合 |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | 使用 IEquatable Equals 方法比较 Text Redaction 注释 |
| [equals(Object o)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较 Text Redaction 注释 |
| [hashCode()](#hashCode--) | 返回 Text Redaction 注释的 HashCode |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


初始化 [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) 类的新实例。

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

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


使用 IEquatable Equals 方法比较 Text Redaction 注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | 用于与当前对象比较的 TextRedactionAnnotation 对象 |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


使用标准对象 Equals 方法比较 Text Redaction 注释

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


返回 Text Redaction 注释的 HashCode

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
