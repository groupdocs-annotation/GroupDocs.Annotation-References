---
title: "WatermarkAnnotation"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "वॉटरमार्क एनोटेशन गुणों का प्रतिनिधित्व करता है"
type: docs
weight: 28
url: /hi/java/com.groupdocs.annotation.models.annotationmodels/watermarkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IWatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iwatermarkannotation)
```
public class WatermarkAnnotation extends AnnotationBase implements IWatermarkAnnotation
```

वॉटरमार्क एनोटेशन गुणों का प्रतिनिधित्व करता है
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [WatermarkAnnotation()](#WatermarkAnnotation--) | नए [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation) क्लास का उदाहरण आरंभ करता है। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [getBox()](#getBox--) | annotation स्थिति को प्राप्त या सेट करता है |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | annotation स्थिति को प्राप्त या सेट करता है |
| [getAutoScale()](#getAutoScale--) | watermar के लिए ऑटो स्केल को प्राप्त करता है या सेट करता है |
| [setAutoScale(Boolean value)](#setAutoScale-java.lang.Boolean-) | watermar के लिए ऑटो स्केल को प्राप्त करता है या सेट करता है |
| [getText()](#getText--) | वॉटरमार्क टेक्स्ट को प्राप्त करता है या सेट करता है |
| [setText(String value)](#setText-java.lang.String-) | वॉटरमार्क टेक्स्ट को प्राप्त करता है या सेट करता है |
| [getFontColor()](#getFontColor--) | वॉटरमार्क टेक्स्ट फ़ॉन्ट रंग को प्राप्त करता है या सेट करता है |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | वॉटरमार्क टेक्स्ट फ़ॉन्ट रंग को प्राप्त करता है या सेट करता है |
| [getFontFamily()](#getFontFamily--) | वॉटरमार्क टेक्स्ट फ़ॉन्ट फ़ैमिली को प्राप्त करता है या सेट करता है |
| [setFontFamily(String value)](#setFontFamily-java.lang.String-) | वॉटरमार्क टेक्स्ट फ़ॉन्ट फ़ैमिली को प्राप्त करता है या सेट करता है |
| [getFontSize()](#getFontSize--) | वॉटरमार्क टेक्स्ट फ़ॉन्ट आकार को प्राप्त करता है या सेट करता है |
| [setFontSize(Double value)](#setFontSize-java.lang.Double-) | वॉटरमार्क टेक्स्ट फ़ॉन्ट आकार को प्राप्त करता है या सेट करता है |
| [getOpacity()](#getOpacity--) | annotation opacity को प्राप्त या सेट करता है |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | annotation opacity को प्राप्त या सेट करता है |
| [getAngle()](#getAngle--) | वॉटरमार्क रोटेशन एंगल को प्राप्त करता है या सेट करता है |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | वॉटरमार्क रोटेशन एंगल को प्राप्त करता है या सेट करता है |
| [equals(WatermarkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.WatermarkAnnotation-) | IEquatable Equals मेथड का उपयोग करके Watermark Annotations की तुलना करता है |
| [equals(Object o)](#equals-java.lang.Object-) | स्टैंडर्ड ऑब्जेक्ट Equals मेथड का उपयोग करके Watermark Annotations की तुलना करता है |
| [hashCode()](#hashCode--) | Watermark Annotation का HashCode लौटाता है |
| [deepClone()](#deepClone--) | समान मानों के साथ नया इंस्टेंस लौटाता है |
| [getHorizontalAlignment()](#getHorizontalAlignment--) | डॉक्यूमेंट पर वॉटरमार्क क्षैतिज संरेखण को प्राप्त करता है या सेट करता है |
| [setHorizontalAlignment(Integer value)](#setHorizontalAlignment-java.lang.Integer-) | डॉक्यूमेंट पर वॉटरमार्क क्षैतिज संरेखण को प्राप्त करता है या सेट करता है |
| [getVerticalAlignment()](#getVerticalAlignment--) | डॉक्यूमेंट पर वॉटरमार्क लंबवत संरेखण को प्राप्त करता है या सेट करता है |
| [setVerticalAlignment(Integer value)](#setVerticalAlignment-java.lang.Integer-) | डॉक्यूमेंट पर वॉटरमार्क लंबवत संरेखण को प्राप्त करता है या सेट करता है |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### WatermarkAnnotation() {#WatermarkAnnotation--}
```
public WatermarkAnnotation()
```


नए [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation) क्लास का उदाहरण आरंभ करता है।

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


annotation स्थिति को प्राप्त या सेट करता है

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


annotation स्थिति को प्राप्त या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getAutoScale() {#getAutoScale--}
```
public final Boolean getAutoScale()
```


watermar के लिए ऑटो स्केल को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Boolean -
### setAutoScale(Boolean value) {#setAutoScale-java.lang.Boolean-}
```
public final void setAutoScale(Boolean value)
```


watermar के लिए ऑटो स्केल को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Boolean |  |

### getText() {#getText--}
```
public final String getText()
```


वॉटरमार्क टेक्स्ट को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.String -
### setText(String value) {#setText-java.lang.String-}
```
public final void setText(String value)
```


वॉटरमार्क टेक्स्ट को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


वॉटरमार्क टेक्स्ट फ़ॉन्ट रंग को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


वॉटरमार्क टेक्स्ट फ़ॉन्ट रंग को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### getFontFamily() {#getFontFamily--}
```
public final String getFontFamily()
```


वॉटरमार्क टेक्स्ट फ़ॉन्ट फ़ैमिली को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.String -
### setFontFamily(String value) {#setFontFamily-java.lang.String-}
```
public final void setFontFamily(String value)
```


वॉटरमार्क टेक्स्ट फ़ॉन्ट फ़ैमिली को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### getFontSize() {#getFontSize--}
```
public final Double getFontSize()
```


वॉटरमार्क टेक्स्ट फ़ॉन्ट आकार को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Double -
### setFontSize(Double value) {#setFontSize-java.lang.Double-}
```
public final void setFontSize(Double value)
```


वॉटरमार्क टेक्स्ट फ़ॉन्ट आकार को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Double |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


annotation opacity को प्राप्त या सेट करता है

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


annotation opacity को प्राप्त या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Double |  |

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


वॉटरमार्क रोटेशन एंगल को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Double -
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


वॉटरमार्क रोटेशन एंगल को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Double |  |

### equals(WatermarkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.WatermarkAnnotation-}
```
public final boolean equals(WatermarkAnnotation other)
```


IEquatable Equals मेथड का उपयोग करके Watermark Annotations की तुलना करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| other | [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation) | वर्तमान ऑब्जेक्ट के साथ तुलना करने के लिए WatermarkAnnotation ऑब्जेक्ट |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


स्टैंडर्ड ऑब्जेक्ट Equals मेथड का उपयोग करके Watermark Annotations की तुलना करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| o | java.lang.Object | वर्तमान ऑब्जेक्ट के साथ तुलना करने के लिए ऑब्जेक्ट |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Watermark Annotation का HashCode लौटाता है

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


समान मानों के साथ नया इंस्टेंस लौटाता है

**Returns:**
java.lang.Object -
### getHorizontalAlignment() {#getHorizontalAlignment--}
```
public final Integer getHorizontalAlignment()
```


डॉक्यूमेंट पर वॉटरमार्क क्षैतिज संरेखण को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Integer -
### setHorizontalAlignment(Integer value) {#setHorizontalAlignment-java.lang.Integer-}
```
public final void setHorizontalAlignment(Integer value)
```


डॉक्यूमेंट पर वॉटरमार्क क्षैतिज संरेखण को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### getVerticalAlignment() {#getVerticalAlignment--}
```
public final Integer getVerticalAlignment()
```


डॉक्यूमेंट पर वॉटरमार्क लंबवत संरेखण को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Integer -
### setVerticalAlignment(Integer value) {#setVerticalAlignment-java.lang.Integer-}
```
public final void setVerticalAlignment(Integer value)
```


डॉक्यूमेंट पर वॉटरमार्क लंबवत संरेखण को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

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
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
