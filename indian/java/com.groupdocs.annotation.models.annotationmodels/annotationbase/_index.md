---
title: "AnnotationBase"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "सभी एनोटेशन प्रकारों के लिए बेस क्लास"
type: docs
weight: 10
url: /hi/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

सभी एनोटेशन प्रकारों के लिए बेस क्लास
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | एनोटेशन यूनिक आइडेंटिफायर को प्राप्त करता है या सेट करता है |
| [setId(int value)](#setId-int-) | एनोटेशन यूनिक आइडेंटिफायर को प्राप्त करता है या सेट करता है |
| [getCreatedOn()](#getCreatedOn--) | एनोटेशन निर्माण तिथि को प्राप्त करता है या सेट करता है |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | एनोटेशन निर्माण तिथि को प्राप्त करता है या सेट करता है |
| [getMessage()](#getMessage--) | एनोटेशन संदेश को प्राप्त करता है या सेट करता है |
| [setMessage(String value)](#setMessage-java.lang.String-) | एनोटेशन संदेश को प्राप्त करता है या सेट करता है |
| [getPageNumber()](#getPageNumber--) | एनोटेट किए जाने वाले पृष्ठ संख्या को प्राप्त करता है या सेट करता है |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | एनोटेट किए जाने वाले पृष्ठ संख्या को प्राप्त करता है या सेट करता है |
| [getReplies()](#getReplies--) | एनोटेशन उत्तर संग्रह का प्रतिनिधित्व करता है |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | एनोटेशन उत्तर संग्रह का प्रतिनिधित्व करता है |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | एनोटेशन से पहले का टेक्स्ट स्थिति |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | एनोटेशन से पहले का टेक्स्ट स्थिति |
| [getType()](#getType--) | एनोटेशन प्रकार को प्राप्त करता है या सेट करता है |
| [setType(int value)](#setType-int-) | एनोटेशन प्रकार को प्राप्त करता है या सेट करता है |
| [getUser()](#getUser--) | एनोटेशन निर्माता को प्राप्त करता है या सेट करता है |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | एनोटेशन निर्माता को प्राप्त करता है या सेट करता है |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | IEquatable Equals मेथड का उपयोग करके बेस एनोटेशन की तुलना करता है |
| [equals(Object obj)](#equals-java.lang.Object-) | मानक ऑब्जेक्ट Equals विधि का उपयोग करके बेस एनोटेशन की तुलना करता है |
| [hashCode()](#hashCode--) | AnnotationBase के Message, PageNumber और Type प्रॉपर्टीज़ का हैशकोड लौटाता है |
| [deepClone()](#deepClone--) | समान मानों के साथ नया इंस्टेंस लौटाता है |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AnnotationBase() {#AnnotationBase--}
```
public AnnotationBase()
```


### getCounter() {#getCounter--}
```
public static int getCounter()
```




**Returns:**
int
### setCounter(int counter) {#setCounter-int-}
```
public static void setCounter(int counter)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| काउंटर | int |  |

### getId() {#getId--}
```
public final int getId()
```


एनोटेशन यूनिक आइडेंटिफायर को प्राप्त करता है या सेट करता है

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


एनोटेशन यूनिक आइडेंटिफायर को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


एनोटेशन निर्माण तिथि को प्राप्त करता है या सेट करता है

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


एनोटेशन निर्माण तिथि को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


एनोटेशन संदेश को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


एनोटेशन संदेश को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


एनोटेट किए जाने वाले पृष्ठ संख्या को प्राप्त करता है या सेट करता है

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


एनोटेट किए जाने वाले पृष्ठ संख्या को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


एनोटेशन उत्तर संग्रह का प्रतिनिधित्व करता है

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


एनोटेशन उत्तर संग्रह का प्रतिनिधित्व करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


एनोटेशन से पहले का टेक्स्ट स्थिति

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


एनोटेशन से पहले का टेक्स्ट स्थिति

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


एनोटेशन प्रकार को प्राप्त करता है या सेट करता है

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


एनोटेशन प्रकार को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


एनोटेशन निर्माता को प्राप्त करता है या सेट करता है

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


एनोटेशन निर्माता को प्राप्त करता है या सेट करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


IEquatable Equals मेथड का उपयोग करके बेस एनोटेशन की तुलना करता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | वर्तमान ऑब्जेक्ट के साथ तुलना करने के लिए AnnotationBase ऑब्जेक्ट |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


मानक ऑब्जेक्ट Equals विधि का उपयोग करके बेस एनोटेशन की तुलना करता है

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


AnnotationBase के Message, PageNumber और Type प्रॉपर्टीज़ का हैशकोड लौटाता है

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
