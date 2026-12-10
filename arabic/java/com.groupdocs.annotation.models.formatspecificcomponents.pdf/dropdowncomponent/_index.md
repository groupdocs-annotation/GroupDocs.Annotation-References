---
title: "DropdownComponent"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل خصائص مكوّن القائمة المنسدلة"
type: docs
weight: 12
url: /ar/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

يمثل خصائص مكوّن القائمة المنسدلة

--------------------

 **Learn more** 

 *  
 *  
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | يُنشئ مثلاً جديدًا من الفئة [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getOptions()](#getOptions--) | قائمة الخيارات (عناصر القائمة المنسدلة) التي تُعرض عند النقر على المكوّن |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | قائمة الخيارات (عناصر القائمة المنسدلة) التي تُعرض عند النقر على المكوّن |
| [getSelectedOption()](#getSelectedOption--) | عدد الخيار الذي يُختار افتراضيًا |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | عدد الخيار الذي يُختار افتراضيًا |
| [getPlaceholder()](#getPlaceholder--) | النص المعروض عندما لم يتم اختيار أي خيار بعد |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | النص المعروض عندما لم يتم اختيار أي خيار بعد |
| [getBox()](#getBox--) | يحصل أو يضبط موضع المكوّن |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | يحصل أو يضبط موضع المكوّن |
| [getPenColor()](#getPenColor--) | يحصل أو يضبط لون القلم للمكوّن |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | يحصل أو يضبط لون القلم للمكوّن |
| [getPenStyle()](#getPenStyle--) | يحصل أو يضبط نمط قلم المكوّن |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | يحصل أو يضبط نمط قلم المكوّن |
| [getPenWidth()](#getPenWidth--) | يحصل أو يضبط عرض قلم المكوّن |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | يحصل أو يضبط عرض قلم المكوّن |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | يقارن مكوّن Dropdown باستخدام طريقة IEquatable Equals |
| [equals(Object obj)](#equals-java.lang.Object-) | يقارن مكوّنات Dropdown باستخدام طريقة Equals القياسية للكائن |
| [hashCode()](#hashCode--) | يعيد HashCode لمكوّن Dropdown |
| [deepClone()](#deepClone--) | يرجع كائنًا جديدًا بنفس القيم |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


يُنشئ مثلاً جديدًا من الفئة [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


قائمة الخيارات (عناصر القائمة المنسدلة) التي تُعرض عند النقر على المكوّن

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


قائمة الخيارات (عناصر القائمة المنسدلة) التي تُعرض عند النقر على المكوّن

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


عدد الخيار الذي يُختار افتراضيًا

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


عدد الخيار الذي يُختار افتراضيًا

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


النص المعروض عندما لم يتم اختيار أي خيار بعد

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


النص المعروض عندما لم يتم اختيار أي خيار بعد

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.String |  |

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


يحصل أو يضبط لون القلم للمكوّن

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


يحصل أو يضبط لون القلم للمكوّن

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


يحصل أو يضبط نمط قلم المكوّن

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


يحصل أو يضبط نمط قلم المكوّن

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


يحصل أو يضبط عرض قلم المكوّن

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


يحصل أو يضبط عرض قلم المكوّن

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


يقارن مكوّن Dropdown باستخدام طريقة IEquatable Equals

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | كائن DropdownComponent للمقارنة مع الكائن الحالي |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


يقارن مكوّنات Dropdown باستخدام طريقة Equals القياسية للكائن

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


يعيد HashCode لمكوّن Dropdown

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
