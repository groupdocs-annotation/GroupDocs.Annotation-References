---
title: "AreaAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل خصائص التعليق التوضيحي للمنطقة"
type: docs
weight: 11
url: /ar/java/com.groupdocs.annotation.models.annotationmodels/areaannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase), com.groupdocs.annotation.models.annotationmodels.AnnotationBaseProps

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IAreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iareaannotation)
```
public class AreaAnnotation extends AnnotationBaseProps implements IAreaAnnotation
```

يمثل خصائص التعليق التوضيحي للمنطقة
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [AreaAnnotation()](#AreaAnnotation--) | ينشئ مثيلاً جديداً من الفئة [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation). |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getPenStyle()](#getPenStyle--) | يحصل أو يضبط نمط قلم التعليق |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | يحصل أو يضبط نمط قلم التعليق |
| [equals(AreaAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.AreaAnnotation-) | يقارن تعليقات المنطقة باستخدام طريقة IEquatable Equals |
| [deepClone()](#deepClone--) | يرجع كائنًا جديدًا بنفس القيم |
| [equals(Object o)](#equals-java.lang.Object-) |  |
| [hashCode()](#hashCode--) |  |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AreaAnnotation() {#AreaAnnotation--}
```
public AreaAnnotation()
```


ينشئ مثيلاً جديداً من الفئة [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation).

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


يحصل أو يضبط نمط قلم التعليق

**Returns:**
java.lang.Byte -
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


يحصل أو يضبط نمط قلم التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Byte |  |

### equals(AreaAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.AreaAnnotation-}
```
public final boolean equals(AreaAnnotation other)
```


يقارن تعليقات المنطقة باستخدام طريقة IEquatable Equals

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) | كائن AreaAnnotation للمقارنة مع الكائن الحالي |

**Returns:**
boolean -
### deepClone() {#deepClone--}
```
public Object deepClone()
```


يرجع كائنًا جديدًا بنفس القيم

**Returns:**
java.lang.Object -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


يقارن التعليقات الأساسية باستخدام طريقة Equals القياسية للكائن

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


يعيد قيمة HashCode لخصائص Message و PageNumber و Type في AnnotationBase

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
| معامل | نوع | الوصف |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
