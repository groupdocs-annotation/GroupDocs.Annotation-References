---
title: "CheckBoxComponent"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل خصائص خانة الاختيار"
type: docs
weight: 11
url: /ar/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.ICheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent)
```
public class CheckBoxComponent extends AnnotationBase implements ICheckBoxComponent
```

يمثل خصائص خانة الاختيار

--------------------

 **Learn more** 

 *  
 *  
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [CheckBoxComponent()](#CheckBoxComponent--) | يُنشئ مثلاً جديدًا من الفئة [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getChecked()](#getChecked--) | يحصل أو يضبط تحديد المكوّن |
| [setChecked(boolean value)](#setChecked-boolean-) | يحصل أو يضبط تحديد المكوّن |
| [getBox()](#getBox--) | يحصل أو يضبط موضع المكوّن |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | يحصل أو يضبط موضع المكوّن |
| [getPenColor()](#getPenColor--) | يحصل أو يضبط لون المكوّن |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | يحصل أو يضبط لون المكوّن |
| [getStyle()](#getStyle--) | يحصل أو يضبط صندوق النمط |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | يحصل أو يضبط صندوق النمط |
| [equals(CheckBoxComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-) | يقارن مكوّنات CheckBox باستخدام طريقة IEquatable Equals |
| [equals(Object obj)](#equals-java.lang.Object-) | يقارن مكوّنات CheckBox باستخدام طريقة Equals القياسية للكائن |
| [hashCode()](#hashCode--) | يعيد HashCode لمكوّن CheckBox |
| [deepClone()](#deepClone--) | يرجع كائنًا جديدًا بنفس القيم |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### CheckBoxComponent() {#CheckBoxComponent--}
```
public CheckBoxComponent()
```


يُنشئ مثلاً جديدًا من الفئة [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getChecked() {#getChecked--}
```
public final boolean getChecked()
```


يحصل أو يضبط تحديد المكوّن

**Returns:**
boolean -
### setChecked(boolean value) {#setChecked-boolean-}
```
public final void setChecked(boolean value)
```


يحصل أو يضبط تحديد المكوّن

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | boolean |  |

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


يحصل أو يضبط موضع المكوّن

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


يحصل أو يضبط موضع المكوّن

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


يحصل أو يضبط لون المكوّن

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


يحصل أو يضبط لون المكوّن

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Integer |  |

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


يحصل أو يضبط صندوق النمط

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


يحصل أو يضبط صندوق النمط

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Byte |  |

### equals(CheckBoxComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-}
```
public final boolean equals(CheckBoxComponent other)
```


يقارن مكوّنات CheckBox باستخدام طريقة IEquatable Equals

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) | كائن CheckBoxComponent للمقارنة مع الكائن الحالي |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


يقارن مكوّنات CheckBox باستخدام طريقة Equals القياسية للكائن

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | java.lang.Object | الكائن للمقارنة مع الكائن الحالي |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


يعيد HashCode لمكوّن CheckBox

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


يرجع كائنًا جديدًا بنفس القيم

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
| معامل | نوع | الوصف |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
