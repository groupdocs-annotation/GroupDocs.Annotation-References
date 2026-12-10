---
title: "Annotator"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示控制文档批注过程的主要类。"
type: docs
weight: 10
url: /zh/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

表示控制文档批注过程的主要类。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | 初始化接受文档路径的注释器类 |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | 初始化接受文档路径的注释器类 |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | 初始化接受文档路径的注释器类 |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | 初始化接受文档路径的注释器类 |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | 初始化接受文档流的注释器类 |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | 初始化接受文档流的注释器类 |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | 初始化接受文档流的注释器类 |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | 初始化接受 inputStream 流的注释器类 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getDocument()](#getDocument--) | 文档 |
| [getRotation()](#getRotation--) | 文档旋转 |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | 文档旋转 |
| [getProcessPages()](#getProcessPages--) | 文档页数 |
| [setProcessPages(int value)](#setProcessPages-int-) | 文档页数 |
| [save()](#save--) | 在添加、更新或删除注释后保存文档。 |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | 在添加、更新或删除注释后保存文档。 |
| [save(OutputStream document)](#save-java.io.OutputStream-) | 在添加、更新或删除注释后保存文档。 |
| [save(String filePath)](#save-java.lang.String-) | 在添加、更新或删除注释后保存文档。 |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | 在添加、更新或删除注释后保存 outputStream。 |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | 在添加、更新或删除注释后保存文档。 |
| [dispose()](#dispose--) | 释放 |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | 向文档添加注释 |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | 向文档添加注释集合。 |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | 更新文档注释。 |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | 更新文档注释集合。 |
| [remove(int annotationId)](#remove-int-) | 按 Id 从文档中删除注释。 |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | 从文档中删除注释。 |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | 按提供的注释 ID 从文档中删除注释集合。 |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | 按提供的注释 ID 从文档中删除注释集合。 |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | 从文档中删除注释集合。 |
| [get()](#get--) | 获取文档注释集合。 |
| [getVersionsList()](#getVersionsList--) | 获取版本。 |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | 从版本获取注释。 |
| [get(int type)](#get-int-) | 按注释类型获取文档注释集合。 |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | 将注释从文档导入到 XML 文件。 |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | 从 XML 文档导出注释。 |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


初始化接受文档路径的注释器类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | filePath | java.lang.String | 文件路径 |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


初始化接受文档路径的注释器类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | java.lang.String | 文件路径 |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | 加载选项 |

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


初始化接受文档路径的注释器类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | java.lang.String | 文件路径 |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | 注释器设置 |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


初始化接受文档路径的注释器类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | java.lang.String | 文件路径 |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | 加载选项 |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | 注释器设置 |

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


初始化接受文档流的注释器类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | 文档流 |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


初始化接受文档流的注释器类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| inputStream | java.io.InputStream | 文档流 |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | 加载选项 |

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


初始化接受文档流的注释器类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| inputStream | java.io.InputStream | 文档流 |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | 注释器设置 |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


初始化接受 inputStream 流的注释器类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| inputStream | java.io.InputStream | 文档流 |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | 加载选项 |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | 注释器设置 |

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


文档

**Returns:**
[Document](../../com.groupdocs.annotation/document) - 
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

### save() {#save--}
```
public final void save()
```


在添加、更新或删除注释后保存文档。

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


在添加、更新或删除注释后保存文档。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | 保存选项。 |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


在添加、更新或删除注释后保存文档。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | 文档 | java.io.OutputStream | 输出流。 |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


在添加、更新或删除注释后保存文档。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | filePath | java.lang.String | 输出文件路径。 |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


在添加、更新或删除注释后保存 outputStream。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| outputStream | java.io.OutputStream | 输出流。 |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | 保存选项。 |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


在添加、更新或删除注释后保存文档。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | java.lang.String | 输出文件路径。 |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | 保存选项。 |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


释放

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


向文档添加注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | 要添加的批注。 |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


向文档添加注释集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | 批注 | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | 要添加的批注列表。 |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


更新文档注释。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | 要更新的批注（应提供 Id）。 |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


更新文档注释集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | 批注 | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | 将要设置的批注列表。 |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


按 Id 从文档中删除注释。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | annotationId | int | 必须删除的批注 ID。 |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


从文档中删除注释。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | 必须删除的批注。 |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


按提供的注释 ID 从文档中删除注释集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | 必须删除的批注 ID。 |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


按提供的注释 ID 从文档中删除注释集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | 必须删除的批注 ID。 |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


从文档中删除注释集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | 必须删除的批注。 |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


获取文档注释集合。

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - 批注列表。

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


获取版本。

**Returns:**
java.util.List<java.lang.Object> - 版本列表。
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


从版本获取注释。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 版本 | java.lang.Object | 您想返回的版本的键 |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - 来自特定版本的注释列表。如果为 null 将返回最后一个。
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


按注释类型获取文档注释集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | 类型 | int | 必须返回的注释类型。 |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - 按类型的注释列表。
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


将注释从文档导入到 XML 文件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | outputPath | java.lang.String | 输出文件路径。 |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


从 XML 文档导出注释。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
|  | filePath | java.lang.String | 输入文件路径。 |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




