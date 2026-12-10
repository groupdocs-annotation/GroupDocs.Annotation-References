---
title: "المستند"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل خصائص المستند"
type: docs
weight: 12
url: /ar/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

يمثل خصائص المستند
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | يُنشئ نسخة جديدة من الفئة [Document](../../com.groupdocs.annotation/document). |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | يُنشئ نسخة جديدة من الفئة [Document](../../com.groupdocs.annotation/document). |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | اسم المستند |
| [setName(String value)](#setName-java.lang.String-) | اسم المستند |
| [getStreamSize()](#getStreamSize--) | حجم المستند |
| [createStream()](#createStream--) | ينشئ تدفق إدخال المستند |
| [getPassword()](#getPassword--) | كلمة مرور المستند |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | دوران المستند |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | دوران المستند |
| [getProcessPages()](#getProcessPages--) | صفحات المستند |
| [setProcessPages(int value)](#setProcessPages-int-) | صفحات المستند |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | ينشئ معاينة صفحات المستند. |
| [getDocumentInfo()](#getDocumentInfo--) | يحصل على معلومات حول المستند - نوع المستند وحجمه، عدد الصفحات إلخ. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | تغيير جودة الصورة وإضافة الصورة إلى المستند |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


يُنشئ نسخة جديدة من الفئة [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| تدفق | java.io.InputStream | تدفق المستند. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


يُنشئ نسخة جديدة من الفئة [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| تدفق | java.io.InputStream | تدفق المستند. |
| كلمة المرور | java.lang.String | كلمة مرور المستند. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


اسم المستند

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


اسم المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


حجم المستند

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


ينشئ تدفق إدخال المستند

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


كلمة مرور المستند

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.String |  |

### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


دوران المستند

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


دوران المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


صفحات المستند

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


صفحات المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | int |  |

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


ينشئ معاينة صفحات المستند.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | خيارات معاينة المستند |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


يحصل على معلومات حول المستند - نوع المستند وحجمه، عدد الصفحات إلخ.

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


تغيير جودة الصورة وإضافة الصورة إلى المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| dataDir | java.lang.String | حدد المسار إلى ملف PDF الإدخال |
| jpgFileName | java.lang.String | المسار إلى ملف JPG |
| pageNumber | int | الصفحة التي سيتم إدراج الصورة فيها |
| imageQuality | int | حدد جودة الصورة من 1 إلى 100، "1" - هي أصغر دقة "100" - هي أعلى دقة |

