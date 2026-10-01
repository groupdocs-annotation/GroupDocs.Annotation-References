---
title: "Rectangle"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل مستطيل."
type: docs
weight: 13
url: /ar/java/com.groupdocs.annotation.models/rectangle/
---
**Inheritance:**
java.lang.Object
```
public class Rectangle
```

يمثل مستطيل.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Rectangle()](#Rectangle--) |  |
| [Rectangle(float x, float y, float width, float height)](#Rectangle-float-float-float-float-) | ينشئ مثيلًا جديدًا من الفئة [Rectangle](../../com.groupdocs.annotation.models/rectangle) class. |
| [Rectangle(Rectangle rectangle)](#Rectangle-com.groupdocs.annotation.models.Rectangle-) | ينشئ مثيلًا جديدًا من الفئة [Rectangle](../../com.groupdocs.annotation.models/rectangle) class. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [opEquality(Rectangle left, Rectangle right)](#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | يقارن كائنين من نوع Rectangle. |
| [opInequality(Rectangle left, Rectangle right)](#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | يقارن كائنين من نوع Rectangle. |
| [equals(Rectangle obj1, Rectangle obj2)](#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) |  |
| [getX()](#getX--) | يحصل أو يعيّن قيمة x. |
| [setX(float value)](#setX-float-) | يحصل أو يعيّن قيمة x. |
| [getY()](#getY--) | يحصل أو يعيّن قيمة y. |
| [setY(float value)](#setY-float-) | يحصل أو يعيّن قيمة y. |
| [getWidth()](#getWidth--) | يحصل أو يعيّن العرض. |
| [setWidth(float value)](#setWidth-float-) | يحصل أو يعيّن العرض. |
| [getHeight()](#getHeight--) | يحصل أو يعيّن الارتفاع. |
| [setHeight(float value)](#setHeight-float-) | يحصل أو يعيّن الارتفاع. |
| [equals(Object obj)](#equals-java.lang.Object-) | يحدد ما إذا كان المستطيل المحدد يساوي المستطيل الحالي. |
| [hashCode()](#hashCode--) | يعمل كدالة التجزئة الافتراضية. |
| [toString()](#toString--) |  |
### Rectangle() {#Rectangle--}
```
public Rectangle()
```


### Rectangle(float x, float y, float width, float height) {#Rectangle-float-float-float-float-}
```
public Rectangle(float x, float y, float width, float height)
```


ينشئ مثيلًا جديدًا من الفئة [Rectangle](../../com.groupdocs.annotation.models/rectangle) class.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | float | الـ x. |
| y | float | الـ y. |
| العرض | float | العرض. |
| الارتفاع | float | الارتفاع. |

### Rectangle(Rectangle rectangle) {#Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public Rectangle(Rectangle rectangle)
```


ينشئ مثيلًا جديدًا من الفئة [Rectangle](../../com.groupdocs.annotation.models/rectangle) class.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rectangle | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | المستطيل. |

### opEquality(Rectangle left, Rectangle right) {#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opEquality(Rectangle left, Rectangle right)
```


يقارن كائنين من نوع Rectangle. النتيجة تحدد ما إذا كانت قيم خصائص Rectangle.X و Rectangle.Y و Rectangle.Width و Rectangle.Height لكائنَي Rectangle متساوية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | مستطيل للمقارنة. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | مستطيل للمقارنة. |

**Returns:**
منطقي - true إذا كانت قيم Rectangle.X و Rectangle.Y و Rectangle.Width و Rectangle.Height للجهتين اليسرى واليمنى متساوية؛ وإلا false.
### opInequality(Rectangle left, Rectangle right) {#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opInequality(Rectangle left, Rectangle right)
```


يقارن كائنين من نوع Rectangle. النتيجة تحدد ما إذا كانت قيم خصائص Rectangle.X و Rectangle.Y و Rectangle.Width و Rectangle.Height لكائنَي Rectangle غير متساوية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | مستطيل للمقارنة. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | مستطيل للمقارنة. |

**Returns:**
منطقي - true إذا كانت قيم Rectangle.X و Rectangle.Y و Rectangle.Width و Rectangle.Height للجهتين اليسرى واليمنى غير متساوية؛ وإلا false.
### equals(Rectangle obj1, Rectangle obj2) {#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean equals(Rectangle obj1, Rectangle obj2)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj1 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |
| obj2 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


يحصل أو يعيّن قيمة x.

القيمة: الـ x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


يحصل أو يعيّن قيمة x.

القيمة: الـ x.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | float |  |

### getY() {#getY--}
```
public final float getY()
```


يحصل أو يعيّن قيمة y.

القيمة: الـ y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


يحصل أو يعيّن قيمة y.

القيمة: الـ y.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | float |  |

### getWidth() {#getWidth--}
```
public final float getWidth()
```


يحصل أو يعيّن العرض.

القيمة: العرض.

**Returns:**
float -
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


يحصل أو يعيّن العرض.

القيمة: العرض.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | float |  |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


يحصل أو يعيّن الارتفاع.

القيمة: الارتفاع.

**Returns:**
float -
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


يحصل أو يعيّن الارتفاع.

القيمة: الارتفاع.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


يحدد ما إذا كان المستطيل المحدد يساوي المستطيل الحالي.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | java.lang.Object | المستطيل للمقارنة مع المستطيل الحالي. |

**Returns:**
منطقي -   إذا كان المستطيل المحدد مساويًا للمستطيل الحالي؛ وإلا،  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


يعمل كدالة التجزئة الافتراضية.

**Returns:**
int - رمز تجزئة للمستطيل الحالي.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
