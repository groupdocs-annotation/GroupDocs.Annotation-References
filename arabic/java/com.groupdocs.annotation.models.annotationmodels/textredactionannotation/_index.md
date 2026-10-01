---
title: "TextRedactionAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل خصائص التعليق التوضيحي لإزالة النص"
type: docs
weight: 26
url: /ar/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

يمثل خصائص التعليق التوضيحي لإزالة النص
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | ينشئ مثلاً جديداً من الفئة [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getFontColor()](#getFontColor--) | يحصل أو يضبط لون خط نص التعليق |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | يحصل أو يضبط لون خط نص التعليق |
| [getPoints()](#getPoints--) | يحصل أو يضبط مجموعة النقاط التي تصف المستطيلات التي تحتوي على نص |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | يحصل أو يضبط مجموعة النقاط التي تصف المستطيلات التي تحتوي على نص |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | يقارن تعليقات حذف النص باستخدام طريقة IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | يقارن تعليقات حذف النص باستخدام طريقة Equals القياسية للكائن |
| [hashCode()](#hashCode--) | يعيد قيمة HashCode لتعليق حذف النص |
| [deepClone()](#deepClone--) | يرجع كائنًا جديدًا بنفس القيم |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


ينشئ مثلاً جديداً من الفئة [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation)

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


يحصل أو يضبط لون خط نص التعليق

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


يحصل أو يضبط لون خط نص التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Integer |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


يحصل أو يضبط مجموعة النقاط التي تصف المستطيلات التي تحتوي على نص

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


يحصل أو يضبط مجموعة النقاط التي تصف المستطيلات التي تحتوي على نص

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.util.List<com.groupdocs.annotation.models.Point> |  |

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


يقارن تعليقات حذف النص باستخدام طريقة IEquatable Equals

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | كائن TextRedactionAnnotation للمقارنة مع الكائن الحالي |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


يقارن تعليقات حذف النص باستخدام طريقة Equals القياسية للكائن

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


يعيد قيمة HashCode لتعليق حذف النص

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
