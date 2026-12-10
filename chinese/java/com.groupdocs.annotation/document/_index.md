---
title: "文档"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示文档属性"
type: docs
weight: 12
url: /zh/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

表示文档属性
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | 初始化 [Document](../../com.groupdocs.annotation/document) 类的新实例。 |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | 初始化 [Document](../../com.groupdocs.annotation/document) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | 文档名称 |
| [setName(String value)](#setName-java.lang.String-) | 文档名称 |
| [getStreamSize()](#getStreamSize--) | 文档大小 |
| [createStream()](#createStream--) | 创建 Document 输入流 |
| [getPassword()](#getPassword--) | 文档密码 |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | 文档旋转 |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | 文档旋转 |
| [getProcessPages()](#getProcessPages--) | 文档页数 |
| [setProcessPages(int value)](#setProcessPages-int-) | 文档页数 |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | 生成文档页面预览。 |
| [getDocumentInfo()](#getDocumentInfo--) | 获取文档信息 - 文档类型、大小、页数等。 |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | 更改图像质量并将图像添加到文档中 |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


初始化 [Document](../../com.groupdocs.annotation/document) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 流 | java.io.InputStream | 文档流。 |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


初始化 [Document](../../com.groupdocs.annotation/document) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 流 | java.io.InputStream | 文档流。 |
| 密码 | java.lang.String | 文档密码。 |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


文档名称

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


文档名称

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


文档大小

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


创建 Document 输入流

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


文档密码

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


文档旋转

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


文档旋转

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


文档页数

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


文档页数

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


生成文档页面预览。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | 文档预览选项 |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


获取文档信息 - 文档类型、大小、页数等。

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


更改图像质量并将图像添加到文档中

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dataDir | java.lang.String | 指定输入 PDF 文件的路径 |
| jpgFileName | java.lang.String | JPG 文件的路径 |
| pageNumber | int | 要插入图像的页面 |
| imageQuality | int | 将图像质量设置为 1 到 100，"1" - 为最小分辨率，"100" - 为最大分辨率 |

