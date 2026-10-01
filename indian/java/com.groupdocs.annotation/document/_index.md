---
title: "दस्तावेज़"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "दस्तावेज़ गुणों का प्रतिनिधित्व करता है"
type: docs
weight: 12
url: /hi/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

दस्तावेज़ गुणों का प्रतिनिधित्व करता है
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | नए [Document](../../com.groupdocs.annotation/document) क्लास का उदाहरण प्रारंभ करता है। |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | नए [Document](../../com.groupdocs.annotation/document) क्लास का उदाहरण प्रारंभ करता है। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | दस्तावेज़ का नाम |
| [setName(String value)](#setName-java.lang.String-) | दस्तावेज़ का नाम |
| [getStreamSize()](#getStreamSize--) | दस्तावेज़ का आकार |
| [createStream()](#createStream--) | दस्तावेज़ इनपुट स्ट्रीम बनाता है |
| [getPassword()](#getPassword--) | दस्तावेज़ पासवर्ड |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | दस्तावेज़ घूर्णन |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | दस्तावेज़ घूर्णन |
| [getProcessPages()](#getProcessPages--) | दस्तावेज़ पृष्ठ |
| [setProcessPages(int value)](#setProcessPages-int-) | दस्तावेज़ पृष्ठ |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | दस्तावेज़ पृष्ठों का पूर्वावलोकन उत्पन्न करता है। |
| [getDocumentInfo()](#getDocumentInfo--) | दस्तावेज़ के बारे में जानकारी प्राप्त करता है - दस्तावेज़ प्रकार और आकार, पृष्ठों की संख्या आदि। |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | छवि की गुणवत्ता बदलें और छवि को दस्तावेज़ में जोड़ें |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


नए [Document](../../com.groupdocs.annotation/document) क्लास का उदाहरण प्रारंभ करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| stream | java.io.InputStream | दस्तावेज़ स्ट्रीम। |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


नए [Document](../../com.groupdocs.annotation/document) क्लास का उदाहरण प्रारंभ करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| stream | java.io.InputStream | दस्तावेज़ स्ट्रीम। |
| password | java.lang.String | दस्तावेज़ पासवर्ड। |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


दस्तावेज़ का नाम

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


दस्तावेज़ का नाम

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


दस्तावेज़ का आकार

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


दस्तावेज़ इनपुट स्ट्रीम बनाता है

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


दस्तावेज़ पासवर्ड

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.lang.String |  |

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

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


दस्तावेज़ पृष्ठों का पूर्वावलोकन उत्पन्न करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | दस्तावेज़ प्रीव्यू विकल्प |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


दस्तावेज़ के बारे में जानकारी प्राप्त करता है - दस्तावेज़ प्रकार और आकार, पृष्ठों की संख्या आदि।

**Returns:**
[IDocumentInfo](../../com.groupdocs.annotation/idocumentinfo) - 
### close() {#close--}
```
public void close()
```




### addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality) {#addImageToDocument-java.lang.String-java.lang.String-int-int-}
```
public void addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)
```


छवि की गुणवत्ता बदलें और छवि को दस्तावेज़ में जोड़ें

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| dataDir | java.lang.String | इनपुट PDF फ़ाइल का पथ निर्दिष्ट करें |
| jpgFileName | java.lang.String | JPG फ़ाइल का पथ |
| pageNumber | int | पृष्ठ जहाँ छवि सम्मिलित की जाएगी |
| imageQuality | int | छवि की गुणवत्ता 1 से 100 तक सेट करें, "1" - सबसे छोटी रिज़ॉल्यूशन है, "100" - सबसे बड़ी रिज़ॉल्यूशन है |

