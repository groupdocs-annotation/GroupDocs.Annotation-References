---
title: "ImageAnnotation"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل خصائص التعليق التوضيحي للصورة"
type: docs
weight: 16
url: /ar/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

يمثل خصائص التعليق التوضيحي للصورة

--------------------

 **Learn more** 

 *  
 *  
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | ينشئ مثيلاً جديدًا من الفئة [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation). |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getBox()](#getBox--) | يحصل أو يضبط موضع التعليق |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | يحصل أو يضبط موضع التعليق |
| [getImagePath()](#getImagePath--) | يحصل أو يعيّن مسار الصورة |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | يحصل أو يعيّن مسار الصورة |
| [getImageData()](#getImageData--) | يحصل أو يعيّن بيانات الصورة |
| [setImageData(String value)](#setImageData-java.lang.String-) | يحصل أو يعيّن بيانات الصورة |
| [getImageExtension()](#getImageExtension--) | يحصل أو يعيّن بيانات الصورة |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | يحصل أو يضبط شفافية التعليق |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | يحصل أو يضبط شفافية التعليق |
| [getAngle()](#getAngle--) | يحصل أو يعيّن زاوية دوران التعليق |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | يحصل أو يعيّن زاوية دوران التعليق |
| [getZIndex()](#getZIndex--) | يحصل أو يعيّن مؤشر z-index. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | يحصل أو يضبط لون قلم التعليق |
| [getImage()](#getImage--) | يحصل على كائن الصورة |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | يقارن تعليقات الصورة باستخدام طريقة IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | يقارن تعليقات الصورة باستخدام طريقة Equals القياسية للكائن |
| [hashCode()](#hashCode--) | يرجع HashCode لتعليق الصورة |
| [deepClone()](#deepClone--) | يرجع كائنًا جديدًا بنفس القيم |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


ينشئ مثيلاً جديدًا من الفئة [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation).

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

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


يحصل أو يعيّن مسار الصورة

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


يحصل أو يعيّن مسار الصورة

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


يحصل أو يعيّن بيانات الصورة

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


يحصل أو يعيّن بيانات الصورة

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


يحصل أو يعيّن بيانات الصورة

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.String |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


يحصل أو يضبط شفافية التعليق

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


يحصل أو يضبط شفافية التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Double |  |

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


يحصل أو يعيّن زاوية دوران التعليق

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


يحصل أو يعيّن زاوية دوران التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


يحصل أو يعيّن مؤشر z-index. القيمة الافتراضية هي 0

خاصية **z-index** تحدد ترتيب التكدس للعنصر.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


يحصل أو يضبط لون قلم التعليق

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


يحصل على كائن الصورة

**Returns:**
com.aspose.ms.System.Drawing.Image - 
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


يقارن تعليقات الصورة باستخدام طريقة IEquatable Equals

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | كائن ImageAnnotation للمقارنة مع الكائن الحالي |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


يقارن تعليقات الصورة باستخدام طريقة Equals القياسية للكائن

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


يرجع HashCode لتعليق الصورة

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
