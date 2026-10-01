---
title: "ReleasePageStream"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम रिलीज़ करने की विधि को परिभाषित करता है।"
type: docs
weight: 12
url: /hi/java/com.groupdocs.annotation.options.pagepreview/releasepagestream/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.Delegate, com.aspose.ms.System.MulticastDelegate
```
public abstract class ReleasePageStream extends System.MulticastDelegate
```

डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम रिलीज़ करने की विधि को परिभाषित करता है।
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [ReleasePageStream()](#ReleasePageStream--) |  |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [invoke(int pageNumber, OutputStream pageStream)](#invoke-int-java.io.OutputStream-) |  |
| [beginInvoke(int pageNumber, OutputStream pageStream, System.AsyncCallback callback, Object state)](#beginInvoke-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-) |  |
| [endInvoke(System.IAsyncResult result)](#endInvoke-com.aspose.ms.System.IAsyncResult-) |  |
### ReleasePageStream() {#ReleasePageStream--}
```
public ReleasePageStream()
```


### invoke(int pageNumber, OutputStream pageStream) {#invoke-int-java.io.OutputStream-}
```
public abstract void invoke(int pageNumber, OutputStream pageStream)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| pageNumber | int |  |
| pageStream | java.io.OutputStream |  |

### beginInvoke(int pageNumber, OutputStream pageStream, System.AsyncCallback callback, Object state) {#beginInvoke-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginInvoke(int pageNumber, OutputStream pageStream, System.AsyncCallback callback, Object state)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| pageNumber | int |  |
| pageStream | java.io.OutputStream |  |
| callback | com.aspose.ms.System.AsyncCallback |  |
| state | java.lang.Object |  |

**Returns:**
com.aspose.ms.System.IAsyncResult
### endInvoke(System.IAsyncResult result) {#endInvoke-com.aspose.ms.System.IAsyncResult-}
```
public final void endInvoke(System.IAsyncResult result)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| result | com.aspose.ms.System.IAsyncResult |  |

