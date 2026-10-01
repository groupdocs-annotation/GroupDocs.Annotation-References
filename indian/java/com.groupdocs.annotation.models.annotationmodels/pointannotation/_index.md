---
title: "PointAnnotation"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "बिंदु एनोटेशन गुणों का प्रतिनिधित्व करता है"
type: docs
weight: 18
url: /hi/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

बिंदु एनोटेशन गुणों का प्रतिनिधित्व करता है
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | नए [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) क्लास का इंस्टेंस इनिशियलाइज़ करता है। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [getBox()](#getBox--) | annotation स्थिति को प्राप्त या सेट करता है |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | annotation स्थिति को प्राप्त या सेट करता है |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | IEquatable Equals मेथड का उपयोग करके पॉइंट एनोटेशन की तुलना करता है |
| [equals(Object o)](#equals-java.lang.Object-) | स्टैंडर्ड ऑब्जेक्ट Equals मेथड का उपयोग करके पॉइंट एनोटेशन की तुलना करता है |
| [hashCode()](#hashCode--) | पॉइंट एनोटेशन का हैशकोड रिटर्न करता है |
| [deepClone()](#deepClone--) | समान मानों के साथ नया इंस्टेंस लौटाता है |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


नए [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) क्लास का इंस्टेंस इनिशियलाइज़ करता है।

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

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


IEquatable Equals मेथड का उपयोग करके पॉइंट एनोटेशन की तुलना करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | वर्तमान ऑब्जेक्ट के साथ तुलना करने के लिए PointAnnotation ऑब्जेक्ट |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


स्टैंडर्ड ऑब्जेक्ट Equals मेथड का उपयोग करके पॉइंट एनोटेशन की तुलना करता है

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


पॉइंट एनोटेशन का हैशकोड रिटर्न करता है

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


समान मानों के साथ नया इंस्टेंस लौटाता है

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
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
