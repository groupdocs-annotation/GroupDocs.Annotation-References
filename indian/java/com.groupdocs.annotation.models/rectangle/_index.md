---
title: "Rectangle"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "आयत का प्रतिनिधित्व करता है।"
type: docs
weight: 13
url: /hi/java/com.groupdocs.annotation.models/rectangle/
---
**Inheritance:**
java.lang.Object
```
public class Rectangle
```

आयत का प्रतिनिधित्व करता है।
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [Rectangle()](#Rectangle--) |  |
| [Rectangle(float x, float y, float width, float height)](#Rectangle-float-float-float-float-) | नए [Rectangle](../../com.groupdocs.annotation.models/rectangle) वर्ग का एक नया उदाहरण प्रारंभ करता है। |
| [Rectangle(Rectangle rectangle)](#Rectangle-com.groupdocs.annotation.models.Rectangle-) | नए [Rectangle](../../com.groupdocs.annotation.models/rectangle) वर्ग का एक नया उदाहरण प्रारंभ करता है। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [opEquality(Rectangle left, Rectangle right)](#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | दो Rectangle वस्तुओं की तुलना करता है। |
| [opInequality(Rectangle left, Rectangle right)](#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | दो Rectangle वस्तुओं की तुलना करता है। |
| [equals(Rectangle obj1, Rectangle obj2)](#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) |  |
| [getX()](#getX--) | x प्राप्त करता है या सेट करता है। |
| [setX(float value)](#setX-float-) | x प्राप्त करता है या सेट करता है। |
| [getY()](#getY--) | y प्राप्त करता है या सेट करता है। |
| [setY(float value)](#setY-float-) | y प्राप्त करता है या सेट करता है। |
| [getWidth()](#getWidth--) | चौड़ाई प्राप्त करता है या सेट करता है। |
| [setWidth(float value)](#setWidth-float-) | चौड़ाई प्राप्त करता है या सेट करता है। |
| [getHeight()](#getHeight--) | ऊँचाई प्राप्त करता है या सेट करता है। |
| [setHeight(float value)](#setHeight-float-) | ऊँचाई प्राप्त करता है या सेट करता है। |
| [equals(Object obj)](#equals-java.lang.Object-) | निर्धारित करता है कि निर्दिष्ट rectangle वर्तमान rectangle के बराबर है या नहीं। |
| [hashCode()](#hashCode--) | डिफ़ॉल्ट हैश फ़ंक्शन के रूप में कार्य करता है। |
| [toString()](#toString--) |  |
### Rectangle() {#Rectangle--}
```
public Rectangle()
```


### Rectangle(float x, float y, float width, float height) {#Rectangle-float-float-float-float-}
```
public Rectangle(float x, float y, float width, float height)
```


नए [Rectangle](../../com.groupdocs.annotation.models/rectangle) वर्ग का एक नया उदाहरण प्रारंभ करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| x | float | यह x. |
| y | float | यह y. |
| चौड़ाई | float | यह चौड़ाई. |
| ऊँचाई | float | यह ऊँचाई. |

### Rectangle(Rectangle rectangle) {#Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public Rectangle(Rectangle rectangle)
```


नए [Rectangle](../../com.groupdocs.annotation.models/rectangle) वर्ग का एक नया उदाहरण प्रारंभ करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| rectangle | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | यह आयत. |

### opEquality(Rectangle left, Rectangle right) {#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opEquality(Rectangle left, Rectangle right)
```


दो Rectangle ऑब्जेक्ट्स की तुलना करता है। परिणाम यह निर्दिष्ट करता है कि दो Rectangle ऑब्जेक्ट्स की Rectangle.X, Rectangle.Y, Rectangle.Width और Rectangle.Height प्रॉपर्टीज़ के मान समान हैं।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | तुलना करने के लिए एक Rectangle। |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | तुलना करने के लिए एक Rectangle। |

**Returns:**
boolean - यदि बाएँ और दाएँ के Rectangle.X, Rectangle.Y, Rectangle.Width और Rectangle.Height मान समान हैं तो true; अन्यथा false.
### opInequality(Rectangle left, Rectangle right) {#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opInequality(Rectangle left, Rectangle right)
```


दो Rectangle ऑब्जेक्ट्स की तुलना करता है। परिणाम यह निर्दिष्ट करता है कि दो Rectangle ऑब्जेक्ट्स की Rectangle.X, Rectangle.Y, Rectangle.Width और Rectangle.Height प्रॉपर्टीज़ के मान समान नहीं हैं।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | तुलना करने के लिए एक Rectangle। |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | तुलना करने के लिए एक Rectangle। |

**Returns:**
boolean - यदि बाएँ और दाएँ के Rectangle.X, Rectangle.Y, Rectangle.Width और Rectangle.Height मान समान नहीं हैं तो true; अन्यथा false.
### equals(Rectangle obj1, Rectangle obj2) {#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean equals(Rectangle obj1, Rectangle obj2)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| obj1 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |
| obj2 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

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

### getWidth() {#getWidth--}
```
public final float getWidth()
```


चौड़ाई प्राप्त करता है या सेट करता है।

मान: यह चौड़ाई.

**Returns:**
float -
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


चौड़ाई प्राप्त करता है या सेट करता है।

मान: यह चौड़ाई.

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | float |  |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


ऊँचाई प्राप्त करता है या सेट करता है।

मान: यह ऊँचाई.

**Returns:**
float -
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


ऊँचाई प्राप्त करता है या सेट करता है।

मान: यह ऊँचाई.

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


निर्धारित करता है कि निर्दिष्ट rectangle वर्तमान rectangle के बराबर है या नहीं।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| obj | java.lang.Object | वर्तमान आयत के साथ तुलना करने के लिए आयत। |

**Returns:**
boolean - यदि निर्दिष्ट आयत वर्तमान आयत के बराबर है; अन्यथा,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


डिफ़ॉल्ट हैश फ़ंक्शन के रूप में कार्य करता है।

**Returns:**
int - वर्तमान आयत के लिए एक हैश कोड।
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
