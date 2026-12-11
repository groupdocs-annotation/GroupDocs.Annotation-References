---
title: "TextRedactionAnnotation"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "टेक्स्ट रिडैक्शन एनोटेशन गुणों का प्रतिनिधित्व करता है"
type: docs
weight: 26
url: /hi/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

टेक्स्ट रिडैक्शन एनोटेशन गुणों का प्रतिनिधित्व करता है
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | नए [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) क्लास का इंस्टेंस इनिशियलाइज़ करता है। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [getFontColor()](#getFontColor--) | एनोटेशन पाठ फ़ॉन्ट रंग प्राप्त करता है या सेट करता है |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | एनोटेशन पाठ फ़ॉन्ट रंग प्राप्त करता है या सेट करता है |
| [getPoints()](#getPoints--) | पाठ के साथ आयतों का वर्णन करने वाले बिंदुओं का संग्रह प्राप्त करता है या सेट करता है |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | पाठ के साथ आयतों का वर्णन करने वाले बिंदुओं का संग्रह प्राप्त करता है या सेट करता है |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | IEquatable Equals मेथड का उपयोग करके Text Redaction एनोटेशन की तुलना करता है |
| [equals(Object o)](#equals-java.lang.Object-) | मानक ऑब्जेक्ट Equals मेथड का उपयोग करके Text Redaction एनोटेशन की तुलना करता है |
| [hashCode()](#hashCode--) | Text Redaction एनोटेशन का हैशकोड लौटाता है |
| [deepClone()](#deepClone--) | समान मानों के साथ नया इंस्टेंस लौटाता है |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


नए [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) क्लास का इंस्टेंस इनिशियलाइज़ करता है।

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


एनोटेशन पाठ फ़ॉन्ट रंग प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


एनोटेशन पाठ फ़ॉन्ट रंग प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


पाठ के साथ आयतों का वर्णन करने वाले बिंदुओं का संग्रह प्राप्त करता है या सेट करता है

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


पाठ के साथ आयतों का वर्णन करने वाले बिंदुओं का संग्रह प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.util.List<com.groupdocs.annotation.models.Point> |  |

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


IEquatable Equals मेथड का उपयोग करके Text Redaction एनोटेशन की तुलना करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | वर्तमान ऑब्जेक्ट के साथ तुलना करने के लिए TextRedactionAnnotation ऑब्जेक्ट |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


मानक ऑब्जेक्ट Equals मेथड का उपयोग करके Text Redaction एनोटेशन की तुलना करता है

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


Text Redaction एनोटेशन का हैशकोड लौटाता है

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
