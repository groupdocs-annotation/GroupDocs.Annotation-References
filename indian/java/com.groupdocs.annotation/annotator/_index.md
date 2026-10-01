---
title: "Annotator"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "यह दस्तावेज़ एनोटेशन प्रक्रिया को नियंत्रित करने वाली मुख्य क्लास का प्रतिनिधित्व करता है।"
type: docs
weight: 10
url: /hi/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

यह दस्तावेज़ एनोटेशन प्रक्रिया को नियंत्रित करने वाली मुख्य क्लास का प्रतिनिधित्व करता है।
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | दस्तावेज़ पथ को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | दस्तावेज़ पथ को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | दस्तावेज़ पथ को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | दस्तावेज़ पथ को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | दस्तावेज़ स्ट्रीम को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | दस्तावेज़ स्ट्रीम को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | दस्तावेज़ स्ट्रीम को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | inputStream स्ट्रीम को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [getDocument()](#getDocument--) | दस्तावेज़ |
| [getRotation()](#getRotation--) | दस्तावेज़ घूर्णन |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | दस्तावेज़ घूर्णन |
| [getProcessPages()](#getProcessPages--) | दस्तावेज़ पृष्ठ |
| [setProcessPages(int value)](#setProcessPages-int-) | दस्तावेज़ पृष्ठ |
| [save()](#save--) | एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [save(OutputStream document)](#save-java.io.OutputStream-) | एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [save(String filePath)](#save-java.lang.String-) | एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद outputStream को सहेजता है। |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [dispose()](#dispose--) | नष्ट करें |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | दस्तावेज़ में एनोटेशन जोड़ता है |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | एक दस्तावेज़ में एनोटेशन का संग्रह जोड़ता है। |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | दस्तावेज़ एनोटेशन को अपडेट करता है। |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | दस्तावेज़ एनोटेशन के संग्रह को अपडेट करता है। |
| [remove(int annotationId)](#remove-int-) | Id द्वारा दस्तावेज़ से एनोटेशन हटाता है। |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | दस्तावेज़ से एनोटेशन हटाता है। |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | प्रदान किए गए एनोटेशन आईडी द्वारा दस्तावेज़ से एनोटेशन का संग्रह हटाता है। |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | प्रदान किए गए एनोटेशन आईडी द्वारा दस्तावेज़ से एनोटेशन का संग्रह हटाता है। |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | दस्तावेज़ से एनोटेशन का संग्रह हटाता है। |
| [get()](#get--) | दस्तावेज़ एनोटेशन के संग्रह प्राप्त करता है। |
| [getVersionsList()](#getVersionsList--) | संस्करण प्राप्त करें। |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | संस्करणों से एनोटेशन प्राप्त करें। |
| [get(int type)](#get-int-) | एनोटेशन प्रकार द्वारा दस्तावेज़ एनोटेशन का संग्रह प्राप्त करता है। |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | दस्तावेज़ से XML फ़ाइल में एनोटेशन आयात करें। |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | XML दस्तावेज़ से एनोटेशन निर्यात करें। |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


दस्तावेज़ पथ को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | filePath | java.lang.String | फ़ाइल पथ |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


दस्तावेज़ पथ को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| filePath | java.lang.String | फ़ाइल पथ |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | लोड विकल्प |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(String filePath, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, AnnotatorSettings settings)
```


दस्तावेज़ पथ को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| filePath | java.lang.String | फ़ाइल पथ |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | एनोटेटर सेटिंग्स |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


दस्तावेज़ पथ को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| filePath | java.lang.String | फ़ाइल पथ |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | लोड विकल्प |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | एनोटेटर सेटिंग्स |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(InputStream inputStream) {#Annotator-java.io.InputStream-}
```
public Annotator(InputStream inputStream)
```


दस्तावेज़ स्ट्रीम को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | दस्तावेज़ स्ट्रीम |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


दस्तावेज़ स्ट्रीम को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| inputStream | java.io.InputStream | दस्तावेज़ स्ट्रीम |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | लोड विकल्प |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(InputStream inputStream, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, AnnotatorSettings settings)
```


दस्तावेज़ स्ट्रीम को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| inputStream | java.io.InputStream | दस्तावेज़ स्ट्रीम |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | एनोटेटर सेटिंग्स |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


inputStream स्ट्रीम को स्वीकार करने वाली एनोटेटर क्लास को प्रारम्भ करें

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| inputStream | java.io.InputStream | दस्तावेज़ स्ट्रीम |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | लोड विकल्प |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | एनोटेटर सेटिंग्स |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### getDocument() {#getDocument--}
```
public final Document getDocument()
```


दस्तावेज़

**Returns:**
[Document](../../com.groupdocs.annotation/document) - 
### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


दस्तावेज़ घूर्णन

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


दस्तावेज़ घूर्णन

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


दस्तावेज़ पृष्ठ

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


दस्तावेज़ पृष्ठ

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | int |  |

### save() {#save--}
```
public final void save()
```


एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है।

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | सेव विकल्प। |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | दस्तावेज़ | java.io.OutputStream | आउटपुट स्ट्रीम। |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | filePath | java.lang.String | आउटपुट फ़ाइल पथ। |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद outputStream को सहेजता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| outputStream | java.io.OutputStream | आउटपुट स्ट्रीम। |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | सेव विकल्प। |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


एनोटेशन जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| filePath | java.lang.String | आउटपुट फ़ाइल पथ। |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | सेव विकल्प। |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


नष्ट करें

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


दस्तावेज़ में एनोटेशन जोड़ता है

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | जोड़ने के लिए एनोटेशन। |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


एक दस्तावेज़ में एनोटेशन का संग्रह जोड़ता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | एनोटेशन | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | जोड़ने के लिए एनोटेशन सूची। |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


दस्तावेज़ एनोटेशन को अपडेट करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | अपडेट करने के लिए एनोटेशन (Id प्रदान किया जाना चाहिए)। |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


दस्तावेज़ एनोटेशन के संग्रह को अपडेट करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | एनोटेशन | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | सेट की जाने वाली एनोटेशन सूची। |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


Id द्वारा दस्तावेज़ से एनोटेशन हटाता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | annotationId | int | हटाए जाने वाले एनोटेशन का आईडी। |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


दस्तावेज़ से एनोटेशन हटाता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | हटाया जाना वाला एनोटेशन। |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


प्रदान किए गए एनोटेशन आईडी द्वारा दस्तावेज़ से एनोटेशन का संग्रह हटाता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | हटाए जाने वाले एनोटेशन का आईडी। |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


प्रदान किए गए एनोटेशन आईडी द्वारा दस्तावेज़ से एनोटेशन का संग्रह हटाता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | हटाए जाने वाले एनोटेशन का आईडी। |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


दस्तावेज़ से एनोटेशन का संग्रह हटाता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | हटाए जाने वाले एनोटेशन। |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


दस्तावेज़ एनोटेशन के संग्रह प्राप्त करता है।

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - एनोटेशन की सूची।

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


संस्करण प्राप्त करें।

**Returns:**
java.util.List<java.lang.Object> - संस्करणों की सूची।
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


संस्करणों से एनोटेशन प्राप्त करें।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| संस्करण | java.lang.Object | आपके द्वारा वापस प्राप्त करने के लिए संस्करण की कुंजी। |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - विशिष्ट संस्करणों से एनोटेशन की सूची। यदि null होगा तो अंतिम लौटाएगा।
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


एनोटेशन प्रकार द्वारा दस्तावेज़ एनोटेशन का संग्रह प्राप्त करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | type | int | वापस किए जाने वाले एनोटेशन प्रकार। |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - प्रकार के अनुसार एनोटेशन की सूची।
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


दस्तावेज़ से XML फ़ाइल में एनोटेशन आयात करें।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | outputPath | java.lang.String | आउटपुट फ़ाइल पथ। |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


XML दस्तावेज़ से एनोटेशन निर्यात करें।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
|  | filePath | java.lang.String | इनपुट फ़ाइल पथ। |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




