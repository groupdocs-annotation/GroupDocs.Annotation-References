---
title: "ButtonComponent"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示按钮属性"
type: docs
weight: 10
url: /zh/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent)
```
public class ButtonComponent extends AnnotationBase implements IButtonComponent
```

表示按钮属性

--------------------

 **Learn more** 

 *  
 *  
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ButtonComponent()](#ButtonComponent--) | 初始化 [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getBox()](#getBox--) | 获取或设置组件位置 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 获取或设置组件位置 |
| [getStyle()](#getStyle--) | 获取或设置注释边框 |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | 获取或设置注释边框 |
| [getBorderWidth()](#getBorderWidth--) | 获取或设置注释边框宽度 |
| [setBorderWidth(Integer value)](#setBorderWidth-java.lang.Integer-) | 获取或设置注释边框宽度 |
| [getBorderColor()](#getBorderColor--) | 获取或设置注释边框颜色 |
| [setBorderColor(Integer value)](#setBorderColor-java.lang.Integer-) | 获取或设置注释边框颜色 |
| [getAlternateName()](#getAlternateName--) | 获取或设置组件的备用名称，备用名称在 Adobe Acrobat 中用作字段工具提示。 |
| [setAlternateName(String value)](#setAlternateName-java.lang.String-) | 获取或设置组件的备用名称，备用名称在 Adobe Acrobat 中用作字段工具提示。 |
| [getPartialName()](#getPartialName--) | 获取或设置组件的部分名称 |
| [setPartialName(String value)](#setPartialName-java.lang.String-) | 获取或设置组件的部分名称 |
| [getNormalCaption()](#getNormalCaption--) | 获取或设置组件的普通标题 |
| [setNormalCaption(String value)](#setNormalCaption-java.lang.String-) | 获取或设置组件的普通标题 |
| [getRolloverCaption()](#getRolloverCaption--) | 获取或设置按钮的悬停标题，当用户将光标移动到其活动区域而未按下鼠标按钮时显示。 |
| [setRolloverCaption(String value)](#setRolloverCaption-java.lang.String-) | 获取或设置按钮的悬停标题，当用户将光标移动到其活动区域而未按下鼠标按钮时显示。 |
| [getPenColor()](#getPenColor--) | 获取或设置组件的笔颜色 |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | 获取或设置组件的笔颜色 |
| [getButtonColor()](#getButtonColor--) | 获取或设置组件颜色 |
| [setButtonColor(Integer value)](#setButtonColor-java.lang.Integer-) | 获取或设置组件颜色 |
| [equals(ButtonComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-) | 使用 IEquatable Equals 方法比较按钮组件 |
| [equals(Object obj)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较按钮组件 |
| [hashCode()](#hashCode--) | 返回按钮组件的哈希码 |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ButtonComponent() {#ButtonComponent--}
```
public ButtonComponent()
```


初始化 [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) 类的新实例。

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

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


获取或设置注释边框

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


获取或设置注释边框

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Byte |  |

### getBorderWidth() {#getBorderWidth--}
```
public final Integer getBorderWidth()
```


获取或设置注释边框宽度

**Returns:**
java.lang.Integer -
### setBorderWidth(Integer value) {#setBorderWidth-java.lang.Integer-}
```
public final void setBorderWidth(Integer value)
```


获取或设置注释边框宽度

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### getBorderColor() {#getBorderColor--}
```
public final Integer getBorderColor()
```


获取或设置注释边框颜色

**Returns:**
java.lang.Integer -
### setBorderColor(Integer value) {#setBorderColor-java.lang.Integer-}
```
public final void setBorderColor(Integer value)
```


获取或设置注释边框颜色

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### getAlternateName() {#getAlternateName--}
```
public final String getAlternateName()
```


获取或设置组件的备用名称，备用名称在 Adobe Acrobat 中用作字段工具提示。

**Returns:**
java.lang.String -
### setAlternateName(String value) {#setAlternateName-java.lang.String-}
```
public final void setAlternateName(String value)
```


获取或设置组件的备用名称，备用名称在 Adobe Acrobat 中用作字段工具提示。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getPartialName() {#getPartialName--}
```
public final String getPartialName()
```


获取或设置组件的部分名称

**Returns:**
java.lang.String -
### setPartialName(String value) {#setPartialName-java.lang.String-}
```
public final void setPartialName(String value)
```


获取或设置组件的部分名称

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getNormalCaption() {#getNormalCaption--}
```
public final String getNormalCaption()
```


获取或设置组件的普通标题

**Returns:**
java.lang.String -
### setNormalCaption(String value) {#setNormalCaption-java.lang.String-}
```
public final void setNormalCaption(String value)
```


获取或设置组件的普通标题

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getRolloverCaption() {#getRolloverCaption--}
```
public final String getRolloverCaption()
```


获取或设置按钮的悬停标题，当用户将光标移动到其活动区域而未按下鼠标按钮时显示。

**Returns:**
java.lang.String -
### setRolloverCaption(String value) {#setRolloverCaption-java.lang.String-}
```
public final void setRolloverCaption(String value)
```


获取或设置按钮的悬停标题，当用户将光标移动到其活动区域而未按下鼠标按钮时显示。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


获取或设置组件的笔颜色

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


获取或设置组件的笔颜色

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### getButtonColor() {#getButtonColor--}
```
public final Integer getButtonColor()
```


获取或设置组件颜色

**Returns:**
java.lang.Integer -
### setButtonColor(Integer value) {#setButtonColor-java.lang.Integer-}
```
public final void setButtonColor(Integer value)
```


获取或设置组件颜色

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### equals(ButtonComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-}
```
public final boolean equals(ButtonComponent other)
```


使用 IEquatable Equals 方法比较按钮组件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) | 用于与当前对象比较的 ButtonComponent 对象 |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


使用标准对象 Equals 方法比较按钮组件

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


返回按钮组件的哈希码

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
