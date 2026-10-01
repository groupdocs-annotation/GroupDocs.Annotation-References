---
title: "AnnotationBase"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "الفئة الأساسية لجميع أنواع التعليقات التوضيحية"
type: docs
weight: 10
url: /ar/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

الفئة الأساسية لجميع أنواع التعليقات التوضيحية
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | الحصول أو تعيين معرف فريد للتعليق |
| [setId(int value)](#setId-int-) | الحصول أو تعيين معرف فريد للتعليق |
| [getCreatedOn()](#getCreatedOn--) | الحصول أو تعيين تاريخ إنشاء التعليق |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | الحصول أو تعيين تاريخ إنشاء التعليق |
| [getMessage()](#getMessage--) | الحصول أو تعيين رسالة التعليق |
| [setMessage(String value)](#setMessage-java.lang.String-) | الحصول أو تعيين رسالة التعليق |
| [getPageNumber()](#getPageNumber--) | يحصل أو يعيّن رقم الصفحة التي سيتم التعليق عليها |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | يحصل أو يعيّن رقم الصفحة التي سيتم التعليق عليها |
| [getReplies()](#getReplies--) | يمثل مجموعة ردود التعليقات |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | يمثل مجموعة ردود التعليقات |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | حالة النص قبل التعليق |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | حالة النص قبل التعليق |
| [getType()](#getType--) | يحصل أو يعيّن نوع التعليق |
| [setType(int value)](#setType-int-) | يحصل أو يعيّن نوع التعليق |
| [getUser()](#getUser--) | يحصل أو يعيّن منشئ التعليق |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | يحصل أو يعيّن منشئ التعليق |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals |
| [equals(Object obj)](#equals-java.lang.Object-) | يقارن التعليقات الأساسية باستخدام طريقة Equals القياسية للكائن |
| [hashCode()](#hashCode--) | يعيد قيمة HashCode لخصائص Message و PageNumber و Type في AnnotationBase |
| [deepClone()](#deepClone--) | يرجع كائنًا جديدًا بنفس القيم |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AnnotationBase() {#AnnotationBase--}
```
public AnnotationBase()
```


### getCounter() {#getCounter--}
```
public static int getCounter()
```




**Returns:**
int
### setCounter(int counter) {#setCounter-int-}
```
public static void setCounter(int counter)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| عداد | int |  |

### getId() {#getId--}
```
public final int getId()
```


الحصول أو تعيين معرف فريد للتعليق

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


الحصول أو تعيين معرف فريد للتعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


الحصول أو تعيين تاريخ إنشاء التعليق

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


الحصول أو تعيين تاريخ إنشاء التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


الحصول أو تعيين رسالة التعليق

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


الحصول أو تعيين رسالة التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


يحصل أو يعيّن رقم الصفحة التي سيتم التعليق عليها

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


يحصل أو يعيّن رقم الصفحة التي سيتم التعليق عليها

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


يمثل مجموعة ردود التعليقات

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


يمثل مجموعة ردود التعليقات

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


حالة النص قبل التعليق

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


حالة النص قبل التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


يحصل أو يعيّن نوع التعليق

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


يحصل أو يعيّن نوع التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


يحصل أو يعيّن منشئ التعليق

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


يحصل أو يعيّن منشئ التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


يقارن التعليقات الأساسية باستخدام طريقة IEquatable Equals

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | كائن AnnotationBase للمقارنة مع الكائن الحالي |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


يقارن التعليقات الأساسية باستخدام طريقة Equals القياسية للكائن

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


يعيد قيمة HashCode لخصائص Message و PageNumber و Type في AnnotationBase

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
