---
title: "DropdownComponent"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示下拉组件属性"
type: docs
weight: 12
url: /zh/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

表示下拉组件属性

--------------------

 **Learn more** 

 *  
 *  
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | 初始化 [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getOptions()](#getOptions--) | 组件被点击时显示的选项列表（下拉项） |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | 组件被点击时显示的选项列表（下拉项） |
| [getSelectedOption()](#getSelectedOption--) | 默认选中的选项数量 |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | 默认选中的选项数量 |
| [getPlaceholder()](#getPlaceholder--) | 当尚未选择任何选项时显示的文本 |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | 当尚未选择任何选项时显示的文本 |
| [getBox()](#getBox--) | 获取或设置组件位置 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 获取或设置组件位置 |
| [getPenColor()](#getPenColor--) | 获取或设置组件的笔颜色 |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | 获取或设置组件的笔颜色 |
| [getPenStyle()](#getPenStyle--) | 获取或设置组件的笔样式 |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | 获取或设置组件的笔样式 |
| [getPenWidth()](#getPenWidth--) | 获取或设置组件的笔宽度 |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | 获取或设置组件的笔宽度 |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | 使用 IEquatable Equals 方法比较下拉组件 |
| [equals(Object obj)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较下拉组件 |
| [hashCode()](#hashCode--) | 返回下拉组件的哈希码 |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


初始化 [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) 类的新实例。

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


组件被点击时显示的选项列表（下拉项）

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


组件被点击时显示的选项列表（下拉项）

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


默认选中的选项数量

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


默认选中的选项数量

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


当尚未选择任何选项时显示的文本

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


当尚未选择任何选项时显示的文本

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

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


获取或设置组件的笔颜色

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


获取或设置组件的笔颜色

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


获取或设置组件的笔样式

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


获取或设置组件的笔样式

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


获取或设置组件的笔宽度

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


获取或设置组件的笔宽度

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


使用 IEquatable Equals 方法比较下拉组件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | 要与当前对象比较的 DropdownComponent 对象 |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


使用标准对象 Equals 方法比较下拉组件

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


返回下拉组件的哈希码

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
