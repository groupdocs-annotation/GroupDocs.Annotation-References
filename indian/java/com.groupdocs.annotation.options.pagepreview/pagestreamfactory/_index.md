---
title: "PageStreamFactory"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "इंटरफ़ेस जो आउटपुट पेज प्रीव्यू स्ट्रीम बनाने / रिलीज़ करने की विधि को परिभाषित करता है।"
type: docs
weight: 14
url: /hi/java/com.groupdocs.annotation.options.pagepreview/pagestreamfactory/
---```
public interface PageStreamFactory
```

Interface that defines method to create / release output page preview stream.
## Methods

| Method | Description |
| --- | --- |
| [createPageStream(int pageNumber)](#createPageStream-int-) | Method to create output page preview stream. |
| [closePageStream(int pageNumber, OutputStream pageStream)](#closePageStream-int-java.io.OutputStream-) | Method to release output page preview stream |
### createPageStream(int pageNumber) {#createPageStream-int-}
```
public abstract OutputStream createPageStream(int pageNumber)
```


Method to create output page preview stream.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| pageNumber | int |  |

**Returns:**
java.io.OutputStream - 
### closePageStream(int pageNumber, OutputStream pageStream) {#closePageStream-int-java.io.OutputStream-}
```
public abstract void closePageStream(int pageNumber, OutputStream pageStream)
```


Method to release output page preview stream

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| pageNumber | int |  |
| pageStream | java.io.OutputStream |  |

