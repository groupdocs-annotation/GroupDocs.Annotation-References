---
title: "Point"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل نقطة."
type: docs
weight: 12
url: /ar/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

يمثل نقطة.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | ينشئ مثيلاً جديدًا من بنية [Point](../../com.groupdocs.annotation.models/point) struct. |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | ينشئ مثيلاً جديدًا من فئة [Point](../../com.groupdocs.annotation.models/point) class. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | يقارن كائنين من نوع Point. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | يقارن كائنين من نوع Point. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | يحصل أو يعيّن قيمة x. |
| [setX(float value)](#setX-float-) | يحصل أو يعيّن قيمة x. |
| [getY()](#getY--) | يحصل أو يعيّن قيمة y. |
| [setY(float value)](#setY-float-) | يحصل أو يعيّن قيمة y. |
| [equals(Object obj)](#equals-java.lang.Object-) | يحدد ما إذا كانت النقطة المحددة مساوية للنقطة الحالية. |
| [hashCode()](#hashCode--) | يعمل كدالة التجزئة الافتراضية. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


ينشئ مثيلاً جديدًا من بنية [Point](../../com.groupdocs.annotation.models/point) struct.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | float | الـ x. |
| y | float | الـ y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


ينشئ مثيلاً جديدًا من فئة [Point](../../com.groupdocs.annotation.models/point) class.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | مصدر النقطة. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


يقارن كائنين من نوع Point. النتيجة تحدد ما إذا كانت قيم خصائص Point.X و Point.Y لكائنين Point متساوية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | نقطة للمقارنة. |
| right | [Point](../../com.groupdocs.annotation.models/point) | نقطة للمقارنة. |

**Returns:**
منطقي - true إذا كانت قيم Point.X و Point.Y للجهتين اليسرى واليمنى متساوية؛ وإلا false.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


يقارن كائنين من نوع Point. النتيجة تحدد ما إذا كانت قيم خصائص Point.X و Point.Y لكائنين Point غير متساوية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | نقطة للمقارنة. |
| right | [Point](../../com.groupdocs.annotation.models/point) | نقطة للمقارنة. |

**Returns:**
منطقي - true إذا كانت قيم Point.X و Point.Y للجهتين اليسرى واليمنى غير متساوية؛ وإلا false.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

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

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


يحدد ما إذا كانت النقطة المحددة مساوية للنقطة الحالية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | java.lang.Object | النقطة للمقارنة مع النقطة الحالية. |

**Returns:**
boolean -   إذا كانت النقطة المحددة مساوية للنقطة الحالية؛ وإلا،  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


يعمل كدالة التجزئة الافتراضية.

**Returns:**
int - رمز تجزئة للنقطة الحالية.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
