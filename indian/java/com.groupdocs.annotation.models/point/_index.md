---
title: "Point"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "बिंदु का प्रतिनिधित्व करता है।"
type: docs
weight: 12
url: /hi/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

बिंदु का प्रतिनिधित्व करता है।
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | नए [Point](../../com.groupdocs.annotation.models/point) स्ट्रक्ट का एक नया उदाहरण प्रारंभ करता है। |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | नए [Point](../../com.groupdocs.annotation.models/point) क्लास का एक नया उदाहरण प्रारंभ करता है। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | दो Point ऑब्जेक्ट्स की तुलना करता है। |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | दो Point ऑब्जेक्ट्स की तुलना करता है। |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | x प्राप्त करता है या सेट करता है। |
| [setX(float value)](#setX-float-) | x प्राप्त करता है या सेट करता है। |
| [getY()](#getY--) | y प्राप्त करता है या सेट करता है। |
| [setY(float value)](#setY-float-) | y प्राप्त करता है या सेट करता है। |
| [equals(Object obj)](#equals-java.lang.Object-) | निर्धारित करता है कि निर्दिष्ट बिंदु वर्तमान बिंदु के बराबर है या नहीं। |
| [hashCode()](#hashCode--) | डिफ़ॉल्ट हैश फ़ंक्शन के रूप में कार्य करता है। |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


नए [Point](../../com.groupdocs.annotation.models/point) स्ट्रक्ट का एक नया उदाहरण प्रारंभ करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| x | float | यह x. |
| y | float | यह y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


नए [Point](../../com.groupdocs.annotation.models/point) क्लास का एक नया उदाहरण प्रारंभ करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | बिंदु स्रोत। |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


दो Point ऑब्जेक्ट्स की तुलना करता है। परिणाम यह निर्दिष्ट करता है कि दो Point ऑब्जेक्ट्स की Point.X और Point.Y प्रॉपर्टी मान बराबर हैं या नहीं।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | तुलना करने के लिए एक Point। |
| right | [Point](../../com.groupdocs.annotation.models/point) | तुलना करने के लिए एक Point। |

**Returns:**
boolean - यदि बाएँ और दाएँ के Point.X और Point.Y मान बराबर हैं तो true; अन्यथा false।
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


दो Point ऑब्जेक्ट्स की तुलना करता है। परिणाम यह निर्दिष्ट करता है कि दो Point ऑब्जेक्ट्स की Point.X और Point.Y प्रॉपर्टी मान बराबर नहीं हैं।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | तुलना करने के लिए एक Point। |
| right | [Point](../../com.groupdocs.annotation.models/point) | तुलना करने के लिए एक Point। |

**Returns:**
boolean - यदि बाएँ और दाएँ के Point.X और Point.Y मान बराबर नहीं हैं तो true; अन्यथा false।
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


x प्राप्त करता है या सेट करता है।

मान: यह x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


x प्राप्त करता है या सेट करता है।

मान: यह x.

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | float |  |

### getY() {#getY--}
```
public final float getY()
```


y प्राप्त करता है या सेट करता है।

मान: यह y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


y प्राप्त करता है या सेट करता है।

मान: यह y.

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


निर्धारित करता है कि निर्दिष्ट बिंदु वर्तमान बिंदु के बराबर है या नहीं।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| obj | java.lang.Object | वर्तमान बिंदु के साथ तुलना करने के लिए बिंदु। |

**Returns:**
boolean -   यदि निर्दिष्ट बिंदु वर्तमान बिंदु के बराबर है; अन्यथा,  ।
### hashCode() {#hashCode--}
```
public int hashCode()
```


डिफ़ॉल्ट हैश फ़ंक्शन के रूप में कार्य करता है।

**Returns:**
int - वर्तमान बिंदु के लिए हैश कोड।
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
