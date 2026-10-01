---
title: "PointAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل خصائص التعليق التوضيحي للنقطة"
type: docs
weight: 18
url: /ar/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

يمثل خصائص التعليق التوضيحي للنقطة
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | يُنشئ نسخة جديدة من الفئة [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation). |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getBox()](#getBox--) | يحصل أو يضبط موضع التعليق |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | يحصل أو يضبط موضع التعليق |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | يقارن تعليقات Point باستخدام طريقة IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | يقارن تعليقات Point باستخدام طريقة Equals القياسية للكائن |
| [hashCode()](#hashCode--) | يعيد HashCode لتعليق Point |
| [deepClone()](#deepClone--) | يرجع كائنًا جديدًا بنفس القيم |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


يُنشئ نسخة جديدة من الفئة [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


يحصل أو يضبط موضع التعليق

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


يحصل أو يضبط موضع التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


يقارن تعليقات Point باستخدام طريقة IEquatable Equals

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | كائن PointAnnotation للمقارنة مع الكائن الحالي |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


يقارن تعليقات Point باستخدام طريقة Equals القياسية للكائن

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| o | java.lang.Object | الكائن للمقارنة مع الكائن الحالي |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


يعيد HashCode لتعليق Point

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
