---
title: "PolylineAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل خصائص التعليق التوضيحي للخط المتعدد"
type: docs
weight: 19
url: /ar/java/com.groupdocs.annotation.models.annotationmodels/polylineannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase), com.groupdocs.annotation.models.annotationmodels.AnnotationBasePropsV3

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPolylineAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipolylineannotation)
```
public class PolylineAnnotation extends AnnotationBasePropsV3 implements IPolylineAnnotation
```

يمثل خصائص التعليق التوضيحي للخط المتعدد
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [PolylineAnnotation()](#PolylineAnnotation--) | ينشئ مثيلاً جديداً من الفئة [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation). |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getSvgPath()](#getSvgPath--) | يحصل أو يعيّن مسار SVG للتعليق |
| [setSvgPath(String value)](#setSvgPath-java.lang.String-) | يحصل أو يعيّن مسار SVG للتعليق |
| [equals(PolylineAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PolylineAnnotation-) | يقارن تعليقات Polyline باستخدام طريقة IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | يقارن تعليقات Polyline باستخدام طريقة Equals القياسية للكائن |
| [hashCode()](#hashCode--) | يعيد HashCode لتعليق Polyline |
| [deepClone()](#deepClone--) | يرجع كائنًا جديدًا بنفس القيم |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PolylineAnnotation() {#PolylineAnnotation--}
```
public PolylineAnnotation()
```


ينشئ مثيلاً جديداً من الفئة [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation).

### getSvgPath() {#getSvgPath--}
```
public final String getSvgPath()
```


يحصل أو يعيّن مسار SVG للتعليق

**Returns:**
java.lang.String -
### setSvgPath(String value) {#setSvgPath-java.lang.String-}
```
public final void setSvgPath(String value)
```


يحصل أو يعيّن مسار SVG للتعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.String |  |

### equals(PolylineAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PolylineAnnotation-}
```
public final boolean equals(PolylineAnnotation other)
```


يقارن تعليقات Polyline باستخدام طريقة IEquatable Equals

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [PolylineAnnotation](../../com.groupdocs.annotation.models.annotationmodels/polylineannotation) | كائن PolylineAnnotation للمقارنة مع الكائن الحالي |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


يقارن تعليقات Polyline باستخدام طريقة Equals القياسية للكائن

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


يعيد HashCode لتعليق Polyline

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
