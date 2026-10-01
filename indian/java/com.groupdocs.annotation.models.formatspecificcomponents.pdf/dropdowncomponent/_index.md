---
title: "DropdownComponent"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "ड्रॉपडाउन घटक गुणों का प्रतिनिधित्व करता है"
type: docs
weight: 12
url: /hi/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

ड्रॉपडाउन घटक गुणों का प्रतिनिधित्व करता है

--------------------

 **Learn more** 

 *  
 *  
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | नया उदाहरण इनिशियलाइज़ करता है [CheckBoxComponent](../../com.groupdocs.annotation.models.formatSpecificComponents.pdf/checkboxcomponent) क्लास। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [getOptions()](#getOptions--) | घटक पर क्लिक करने पर दिखाए जाने वाले विकल्पों (ड्रॉपडाउन आइटम) की सूची |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | घटक पर क्लिक करने पर दिखाए जाने वाले विकल्पों (ड्रॉपडाउन आइटम) की सूची |
| [getSelectedOption()](#getSelectedOption--) | डिफ़ॉल्ट रूप से चयनित होने वाले विकल्प की संख्या |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | डिफ़ॉल्ट रूप से चयनित होने वाले विकल्प की संख्या |
| [getPlaceholder()](#getPlaceholder--) | जब अभी तक कोई विकल्प चयनित नहीं हुआ हो तो दिखाने के लिए पाठ |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | जब अभी तक कोई विकल्प चयनित नहीं हुआ हो तो दिखाने के लिए पाठ |
| [getBox()](#getBox--) | घटक की स्थिति प्राप्त करता है या सेट करता है |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | घटक की स्थिति प्राप्त करता है या सेट करता है |
| [getPenColor()](#getPenColor--) | घटक की पेन का रंग प्राप्त करता है या सेट करता है |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | घटक की पेन का रंग प्राप्त करता है या सेट करता है |
| [getPenStyle()](#getPenStyle--) | घटक की पेन शैली प्राप्त करता है या सेट करता है |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | घटक की पेन शैली प्राप्त करता है या सेट करता है |
| [getPenWidth()](#getPenWidth--) | घटक की पेन की चौड़ाई प्राप्त करता है या सेट करता है |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | घटक की पेन की चौड़ाई प्राप्त करता है या सेट करता है |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | IEquatable Equals मेथड का उपयोग करके ड्रॉपडाउन कंपोनेंट की तुलना करता है |
| [equals(Object obj)](#equals-java.lang.Object-) | स्टैंडर्ड ऑब्जेक्ट Equals मेथड का उपयोग करके ड्रॉपडाउन कंपोनेंट्स की तुलना करता है |
| [hashCode()](#hashCode--) | ड्रॉपडाउन कंपोनेंट का हैशकोड लौटाता है |
| [deepClone()](#deepClone--) | समान मानों के साथ नया इंस्टेंस लौटाता है |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


नया उदाहरण इनिशियलाइज़ करता है [CheckBoxComponent](../../com.groupdocs.annotation.models.formatSpecificComponents.pdf/checkboxcomponent) क्लास।

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


घटक पर क्लिक करने पर दिखाए जाने वाले विकल्पों (ड्रॉपडाउन आइटम) की सूची

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


घटक पर क्लिक करने पर दिखाए जाने वाले विकल्पों (ड्रॉपडाउन आइटम) की सूची

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


डिफ़ॉल्ट रूप से चयनित होने वाले विकल्प की संख्या

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


डिफ़ॉल्ट रूप से चयनित होने वाले विकल्प की संख्या

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


जब अभी तक कोई विकल्प चयनित नहीं हुआ हो तो दिखाने के लिए पाठ

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


जब अभी तक कोई विकल्प चयनित नहीं हुआ हो तो दिखाने के लिए पाठ

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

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

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


घटक की पेन का रंग प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


घटक की पेन का रंग प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


घटक की पेन शैली प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


घटक की पेन शैली प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


घटक की पेन की चौड़ाई प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


घटक की पेन की चौड़ाई प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


IEquatable Equals मेथड का उपयोग करके ड्रॉपडाउन कंपोनेंट की तुलना करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | वर्तमान ऑब्जेक्ट के साथ तुलना करने के लिए DropdownComponent ऑब्जेक्ट |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


स्टैंडर्ड ऑब्जेक्ट Equals मेथड का उपयोग करके ड्रॉपडाउन कंपोनेंट्स की तुलना करता है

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


ड्रॉपडाउन कंपोनेंट का हैशकोड लौटाता है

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
