---
title: "ButtonComponent"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "बटन गुणों का प्रतिनिधित्व करता है"
type: docs
weight: 10
url: /hi/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent)
```
public class ButtonComponent extends AnnotationBase implements IButtonComponent
```

बटन गुणों का प्रतिनिधित्व करता है

--------------------

 **Learn more** 

 *  
 *  
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [ButtonComponent()](#ButtonComponent--) | नया उदाहरण इनिशियलाइज़ करता है [ButtonComponent](../../com.groupdocs.annotation.models.formatSpecificComponents.pdf/buttoncomponent) क्लास। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [getBox()](#getBox--) | घटक की स्थिति प्राप्त करता है या सेट करता है |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | घटक की स्थिति प्राप्त करता है या सेट करता है |
| [getStyle()](#getStyle--) | एनोटेशन बॉर्डर प्राप्त करता है या सेट करता है |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | एनोटेशन बॉर्डर प्राप्त करता है या सेट करता है |
| [getBorderWidth()](#getBorderWidth--) | एनोटेशन बॉर्डर की चौड़ाई प्राप्त करता है या सेट करता है |
| [setBorderWidth(Integer value)](#setBorderWidth-java.lang.Integer-) | एनोटेशन बॉर्डर की चौड़ाई प्राप्त करता है या सेट करता है |
| [getBorderColor()](#getBorderColor--) | एनोटेशन बॉर्डर का रंग प्राप्त करता है या सेट करता है |
| [setBorderColor(Integer value)](#setBorderColor-java.lang.Integer-) | एनोटेशन बॉर्डर का रंग प्राप्त करता है या सेट करता है |
| [getAlternateName()](#getAlternateName--) | घटक का वैकल्पिक नाम प्राप्त करता है या सेट करता है। वैकल्पिक नाम Adobe Acrobat में फ़ील्ड टूलटिप के रूप में उपयोग किया जाता है। |
| [setAlternateName(String value)](#setAlternateName-java.lang.String-) | घटक का वैकल्पिक नाम प्राप्त करता है या सेट करता है। वैकल्पिक नाम Adobe Acrobat में फ़ील्ड टूलटिप के रूप में उपयोग किया जाता है। |
| [getPartialName()](#getPartialName--) | घटक का आंशिक नाम प्राप्त करता है या सेट करता है |
| [setPartialName(String value)](#setPartialName-java.lang.String-) | घटक का आंशिक नाम प्राप्त करता है या सेट करता है |
| [getNormalCaption()](#getNormalCaption--) | घटक का सामान्य कैप्शन प्राप्त करता है या सेट करता है |
| [setNormalCaption(String value)](#setNormalCaption-java.lang.String-) | घटक का सामान्य कैप्शन प्राप्त करता है या सेट करता है |
| [getRolloverCaption()](#getRolloverCaption--) | बटन का रोलओवर कैप्शन प्राप्त करता है या सेट करता है, जो उपयोगकर्ता के कर्सर को सक्रिय क्षेत्र में ले जाने पर बिना माउस बटन दबाए प्रदर्शित होगा। |
| [setRolloverCaption(String value)](#setRolloverCaption-java.lang.String-) | बटन का रोलओवर कैप्शन प्राप्त करता है या सेट करता है, जो उपयोगकर्ता के कर्सर को सक्रिय क्षेत्र में ले जाने पर बिना माउस बटन दबाए प्रदर्शित होगा। |
| [getPenColor()](#getPenColor--) | घटक की पेन का रंग प्राप्त करता है या सेट करता है |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | घटक की पेन का रंग प्राप्त करता है या सेट करता है |
| [getButtonColor()](#getButtonColor--) | घटक का रंग प्राप्त करता है या सेट करता है |
| [setButtonColor(Integer value)](#setButtonColor-java.lang.Integer-) | घटक का रंग प्राप्त करता है या सेट करता है |
| [equals(ButtonComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-) | IEquatable Equals मेथड का उपयोग करके बटन कंपोनेंट्स की तुलना करता है |
| [equals(Object obj)](#equals-java.lang.Object-) | स्टैंडर्ड ऑब्जेक्ट Equals मेथड का उपयोग करके बटन कंपोनेंट्स की तुलना करता है |
| [hashCode()](#hashCode--) | बटन कंपोनेंट का हैशकोड लौटाता है |
| [deepClone()](#deepClone--) | समान मानों के साथ नया इंस्टेंस लौटाता है |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ButtonComponent() {#ButtonComponent--}
```
public ButtonComponent()
```


नया उदाहरण इनिशियलाइज़ करता है [ButtonComponent](../../com.groupdocs.annotation.models.formatSpecificComponents.pdf/buttoncomponent) क्लास।

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


घटक की स्थिति प्राप्त करता है या सेट करता है

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


घटक की स्थिति प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


एनोटेशन बॉर्डर प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


एनोटेशन बॉर्डर प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Byte |  |

### getBorderWidth() {#getBorderWidth--}
```
public final Integer getBorderWidth()
```


एनोटेशन बॉर्डर की चौड़ाई प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Integer -
### setBorderWidth(Integer value) {#setBorderWidth-java.lang.Integer-}
```
public final void setBorderWidth(Integer value)
```


एनोटेशन बॉर्डर की चौड़ाई प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### getBorderColor() {#getBorderColor--}
```
public final Integer getBorderColor()
```


एनोटेशन बॉर्डर का रंग प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Integer -
### setBorderColor(Integer value) {#setBorderColor-java.lang.Integer-}
```
public final void setBorderColor(Integer value)
```


एनोटेशन बॉर्डर का रंग प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### getAlternateName() {#getAlternateName--}
```
public final String getAlternateName()
```


घटक का वैकल्पिक नाम प्राप्त करता है या सेट करता है। वैकल्पिक नाम Adobe Acrobat में फ़ील्ड टूलटिप के रूप में उपयोग किया जाता है।

**Returns:**
java.lang.String -
### setAlternateName(String value) {#setAlternateName-java.lang.String-}
```
public final void setAlternateName(String value)
```


घटक का वैकल्पिक नाम प्राप्त करता है या सेट करता है। वैकल्पिक नाम Adobe Acrobat में फ़ील्ड टूलटिप के रूप में उपयोग किया जाता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### getPartialName() {#getPartialName--}
```
public final String getPartialName()
```


घटक का आंशिक नाम प्राप्त करता है या सेट करता है

**Returns:**
java.lang.String -
### setPartialName(String value) {#setPartialName-java.lang.String-}
```
public final void setPartialName(String value)
```


घटक का आंशिक नाम प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### getNormalCaption() {#getNormalCaption--}
```
public final String getNormalCaption()
```


घटक का सामान्य कैप्शन प्राप्त करता है या सेट करता है

**Returns:**
java.lang.String -
### setNormalCaption(String value) {#setNormalCaption-java.lang.String-}
```
public final void setNormalCaption(String value)
```


घटक का सामान्य कैप्शन प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### getRolloverCaption() {#getRolloverCaption--}
```
public final String getRolloverCaption()
```


बटन का रोलओवर कैप्शन प्राप्त करता है या सेट करता है, जो उपयोगकर्ता के कर्सर को सक्रिय क्षेत्र में ले जाने पर बिना माउस बटन दबाए प्रदर्शित होगा।

**Returns:**
java.lang.String -
### setRolloverCaption(String value) {#setRolloverCaption-java.lang.String-}
```
public final void setRolloverCaption(String value)
```


बटन का रोलओवर कैप्शन प्राप्त करता है या सेट करता है, जो उपयोगकर्ता के कर्सर को सक्रिय क्षेत्र में ले जाने पर बिना माउस बटन दबाए प्रदर्शित होगा।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


घटक की पेन का रंग प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


घटक की पेन का रंग प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### getButtonColor() {#getButtonColor--}
```
public final Integer getButtonColor()
```


घटक का रंग प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Integer -
### setButtonColor(Integer value) {#setButtonColor-java.lang.Integer-}
```
public final void setButtonColor(Integer value)
```


घटक का रंग प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### equals(ButtonComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-}
```
public final boolean equals(ButtonComponent other)
```


IEquatable Equals मेथड का उपयोग करके बटन कंपोनेंट्स की तुलना करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| other | [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) | वर्तमान ऑब्जेक्ट के साथ तुलना करने के लिए ButtonComponent ऑब्जेक्ट |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


स्टैंडर्ड ऑब्जेक्ट Equals मेथड का उपयोग करके बटन कंपोनेंट्स की तुलना करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| obj | java.lang.Object | वर्तमान ऑब्जेक्ट के साथ तुलना करने के लिए ऑब्जेक्ट |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


बटन कंपोनेंट का हैशकोड लौटाता है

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
