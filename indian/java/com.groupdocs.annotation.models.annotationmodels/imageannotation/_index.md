---
title: "ImageAnnotation"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "छवि एनोटेशन गुणों का प्रतिनिधित्व करता है"
type: docs
weight: 16
url: /hi/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

छवि एनोटेशन गुणों का प्रतिनिधित्व करता है

--------------------

 **Learn more** 

 *  
 *  
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | नया उदाहरण प्रारंभ करता है [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) क्लास का। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [getBox()](#getBox--) | annotation स्थिति को प्राप्त या सेट करता है |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | annotation स्थिति को प्राप्त या सेट करता है |
| [getImagePath()](#getImagePath--) | छवि पथ को प्राप्त करता है या सेट करता है |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | छवि पथ को प्राप्त करता है या सेट करता है |
| [getImageData()](#getImageData--) | छवि डेटा को प्राप्त करता है या सेट करता है |
| [setImageData(String value)](#setImageData-java.lang.String-) | छवि डेटा को प्राप्त करता है या सेट करता है |
| [getImageExtension()](#getImageExtension--) | छवि डेटा को प्राप्त करता है या सेट करता है |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | annotation opacity को प्राप्त या सेट करता है |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | annotation opacity को प्राप्त या सेट करता है |
| [getAngle()](#getAngle--) | एनोटेशन घूर्णन कोण को प्राप्त करता है या सेट करता है |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | एनोटेशन घूर्णन कोण को प्राप्त करता है या सेट करता है |
| [getZIndex()](#getZIndex--) | z-index को प्राप्त करता है या सेट करता है। |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | annotation pen color को प्राप्त या सेट करता है |
| [getImage()](#getImage--) | छवि ऑब्जेक्ट को प्राप्त करता है |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | IEquatable Equals मेथड का उपयोग करके Image Annotations की तुलना करता है |
| [equals(Object o)](#equals-java.lang.Object-) | मानक ऑब्जेक्ट Equals मेथड का उपयोग करके Image Annotations की तुलना करता है |
| [hashCode()](#hashCode--) | Image Annotation का HashCode लौटाता है |
| [deepClone()](#deepClone--) | समान मानों के साथ नया इंस्टेंस लौटाता है |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


नया उदाहरण प्रारंभ करता है [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) क्लास का।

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

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


छवि पथ को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


छवि पथ को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


छवि डेटा को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


छवि डेटा को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


छवि डेटा को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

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


एनोटेशन घूर्णन कोण को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


एनोटेशन घूर्णन कोण को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


z-index को प्राप्त करता है या सेट करता है। डिफ़ॉल्ट मान 0 है।

यह  **z-index**  प्रॉपर्टी एक तत्व के स्टैक क्रम को निर्दिष्ट करती है।

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


annotation pen color को प्राप्त या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


छवि ऑब्जेक्ट को प्राप्त करता है

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


IEquatable Equals मेथड का उपयोग करके Image Annotations की तुलना करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | वर्तमान ऑब्जेक्ट के साथ तुलना करने के लिए ImageAnnotation ऑब्जेक्ट |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


मानक ऑब्जेक्ट Equals मेथड का उपयोग करके Image Annotations की तुलना करता है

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


Image Annotation का HashCode लौटाता है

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
