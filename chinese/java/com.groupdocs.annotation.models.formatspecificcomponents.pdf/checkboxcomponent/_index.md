---
title: "CheckBoxComponent"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示复选框属性"
type: docs
weight: 11
url: /zh/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.ICheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent)
```
public class CheckBoxComponent extends AnnotationBase implements ICheckBoxComponent
```

表示复选框属性

--------------------

 **Learn more** 

 *  
 *  
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [CheckBoxComponent()](#CheckBoxComponent--) | 初始化 [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getChecked()](#getChecked--) | 获取或设置组件的选中状态 |
| [setChecked(boolean value)](#setChecked-boolean-) | 获取或设置组件的选中状态 |
| [getBox()](#getBox--) | 获取或设置组件位置 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 获取或设置组件位置 |
| [getPenColor()](#getPenColor--) | 获取或设置组件颜色 |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | 获取或设置组件颜色 |
| [getStyle()](#getStyle--) | 获取或设置样式框 |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | 获取或设置样式框 |
| [equals(CheckBoxComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-) | 使用 IEquatable Equals 方法比较 CheckBox 组件 |
| [equals(Object obj)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较 CheckBox 组件 |
| [hashCode()](#hashCode--) | 返回 CheckBox 组件的 HashCode |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### CheckBoxComponent() {#CheckBoxComponent--}
```
public CheckBoxComponent()
```


初始化 [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) 类的新实例。

### getChecked() {#getChecked--}
```
public final boolean getChecked()
```


获取或设置组件的选中状态

**Returns:**
boolean -
### setChecked(boolean value) {#setChecked-boolean-}
```
public final void setChecked(boolean value)
```


获取或设置组件的选中状态

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | boolean |  |

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


获取或设置组件位置

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


获取或设置组件位置

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


获取或设置组件颜色

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


获取或设置组件颜色

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


获取或设置样式框

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


获取或设置样式框

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Byte |  |

### equals(CheckBoxComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-}
```
public final boolean equals(CheckBoxComponent other)
```


使用 IEquatable Equals 方法比较 CheckBox 组件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) | 要与当前对象比较的 CheckBoxComponent 对象 |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


使用标准对象 Equals 方法比较 CheckBox 组件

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


返回 CheckBox 组件的 HashCode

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
