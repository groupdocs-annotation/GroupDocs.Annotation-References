---
title: "PreviewOptions"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "दस्तावेज़ प्रीव्यू विकल्पों का प्रतिनिधित्व करता है।"
type: docs
weight: 11
url: /hi/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

दस्तावेज़ प्रीव्यू विकल्पों का प्रतिनिधित्व करता है।
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | एक नया उदाहरण प्रारंभ करता है [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) वर्ग का। |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | एक नया उदाहरण प्रारंभ करता है [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) वर्ग का। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम बनाने की विधि को परिभाषित करता है। |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम बनाने की विधि को परिभाषित करता है। |
| [getReleasePageStream()](#getReleasePageStream--) | डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम को हटाने की विधि को परिभाषित करता है। |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम को हटाने की विधि को परिभाषित करता है। |
| [getWidth()](#getWidth--) | पेज प्रीव्यू की चौड़ाई। |
| [setWidth(int value)](#setWidth-int-) | पेज प्रीव्यू की चौड़ाई। |
| [getHeight()](#getHeight--) | पेज प्रीव्यू की ऊँचाई। |
| [setHeight(int value)](#setHeight-int-) | पेज प्रीव्यू की ऊँचाई। |
| [getPageNumbers()](#getPageNumbers--) | पेज नंबर जो प्रीव्यू किए जाएंगे। |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | पेज नंबर जो प्रीव्यू किए जाएंगे। |
| [getPreviewFormat()](#getPreviewFormat--) | प्रीव्यू इमेज फ़ॉर्मेट। |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | प्रीव्यू इमेज फ़ॉर्मेट। |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | वह प्रॉपर्टी जो नियंत्रित करती है कि क्या टिप्पणी प्रीव्यू पर उत्पन्न होंगी। |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | वह प्रॉपर्टी जो नियंत्रित करती है कि क्या टिप्पणी प्रीव्यू पर उत्पन्न होंगी। |
| [getRenderAnnotations()](#getRenderAnnotations--) | वह प्रॉपर्टी जो नियंत्रित करती है कि क्या एनोटेशन प्रीव्यू पर उत्पन्न होंगी। |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | वह प्रॉपर्टी जो नियंत्रित करती है कि क्या एनोटेशन प्रीव्यू पर उत्पन्न होंगी। |
| [getWorksheetColumns()](#getWorksheetColumns--) | जेनरेट करने के लिए वर्कशीट कॉलम। |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | जेनरेट करने के लिए वर्कशीट कॉलम। |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


एक नया उदाहरण प्रारंभ करता है [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) वर्ग का।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम बनाने की विधि को परिभाषित करता है। |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


एक नया उदाहरण प्रारंभ करता है [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) वर्ग का।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम बनाने की विधि को परिभाषित करता है। |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम को रिलीज़ करने की विधि को परिभाषित करता है। |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम बनाने की विधि को परिभाषित करता है।

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम बनाने की विधि को परिभाषित करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम को हटाने की विधि को परिभाषित करता है।

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


डेलीगेट जो आउटपुट पेज प्रीव्यू स्ट्रीम को हटाने की विधि को परिभाषित करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


पेज प्रीव्यू की चौड़ाई।

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


पेज प्रीव्यू की चौड़ाई।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


पेज प्रीव्यू की ऊँचाई।

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


पेज प्रीव्यू की ऊँचाई।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


पेज नंबर जो प्रीव्यू किए जाएंगे।

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


पेज नंबर जो प्रीव्यू किए जाएंगे।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


प्रीव्यू इमेज फ़ॉर्मेट।

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


प्रीव्यू इमेज फ़ॉर्मेट।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | int |  |

### getResolution() {#getResolution--}
```
public int getResolution()
```




**Returns:**
int
### setResolution(int value) {#setResolution-int-}
```
public void setResolution(int value)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


वह प्रॉपर्टी जो नियंत्रित करती है कि क्या टिप्पणी प्रीव्यू पर उत्पन्न होंगी। डिफ़ॉल्ट स्थिति - true। अब केवल MS Word दस्तावेज़ में समर्थित।

**Returns:**
boolean -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


वह प्रॉपर्टी जो नियंत्रित करती है कि क्या टिप्पणी प्रीव्यू पर उत्पन्न होंगी। डिफ़ॉल्ट स्थिति - true। अब केवल MS Word दस्तावेज़ में समर्थित।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


वह प्रॉपर्टी जो नियंत्रित करती है कि क्या एनोटेशन प्रीव्यू पर उत्पन्न होंगी। डिफ़ॉल्ट स्थिति - true।

**Returns:**
boolean -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


वह प्रॉपर्टी जो नियंत्रित करती है कि क्या एनोटेशन प्रीव्यू पर उत्पन्न होंगी। डिफ़ॉल्ट स्थिति - true।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


जेनरेट करने के लिए वर्कशीट कॉलम। जनरेशन निर्दिष्ट क्रम में आगे बढ़ता है।

**Returns:**
java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> -
### getWorksheetColumnsInternal() {#getWorksheetColumnsInternal--}
```
public System.Collections.Generic.List<WorksheetColumnsRange> getWorksheetColumnsInternal()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange>
### setWorksheetColumns(List<WorksheetColumnsRange> value) {#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public final void setWorksheetColumns(List<WorksheetColumnsRange> value)
```


जेनरेट करने के लिए वर्कशीट कॉलम। जनरेशन निर्दिष्ट क्रम में आगे बढ़ता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मान | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

