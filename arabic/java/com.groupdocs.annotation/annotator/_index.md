---
title: "المُعَلّق"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "تمثل الفئة الرئيسية التي تتحكم في عملية تعليق المستند."
type: docs
weight: 10
url: /ar/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

تمثل الفئة الرئيسية التي تتحكم في عملية تعليق المستند.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | تهيئة فئة المُعَلِّق التي تقبل مسار المستند |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | تهيئة فئة المُعَلِّق التي تقبل مسار المستند |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | تهيئة فئة المُعَلِّق التي تقبل مسار المستند |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | تهيئة فئة المُعَلِّق التي تقبل مسار المستند |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | تهيئة فئة المُعَلِّق التي تقبل تدفق المستند |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | تهيئة فئة المُعَلِّق التي تقبل تدفق المستند |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | تهيئة فئة المُعَلِّق التي تقبل تدفق المستند |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | تهيئة فئة المُعَلِّق التي تقبل تدفق inputStream |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getDocument()](#getDocument--) | المستند |
| [getRotation()](#getRotation--) | دوران المستند |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | دوران المستند |
| [getProcessPages()](#getProcessPages--) | صفحات المستند |
| [setProcessPages(int value)](#setProcessPages-int-) | صفحات المستند |
| [save()](#save--) | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية. |
| [save(String filePath)](#save-java.lang.String-) | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | يحفظ outputStream بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية. |
| [dispose()](#dispose--) | تحرير |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | يضيف تعليقًا توضيحيًا إلى المستند |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | يضيف مجموعة من التعليقات التوضيحية إلى مستند. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | يحدّث تعليق المستند. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | يحدّث مجموعة التعليقات التوضيحية للمستند. |
| [remove(int annotationId)](#remove-int-) | يزيل التعليق التوضيحي من المستند حسب المعرف. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | يزيل التعليق التوضيحي من المستند. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | يزيل مجموعة من التعليقات التوضيحية من المستند حسب المعرفات المقدمة. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | يزيل مجموعة من التعليقات التوضيحية من المستند حسب المعرفات المقدمة. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | يزيل مجموعة من التعليقات التوضيحية من المستند. |
| [get()](#get--) | يحصل على مجموعات التعليقات التوضيحية للمستند. |
| [getVersionsList()](#getVersionsList--) | احصل على الإصدارات. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | احصل على التعليقات التوضيحية من الإصدارات. |
| [get(int type)](#get-int-) | يحصل على مجموعة من التعليقات التوضيحية للمستند حسب نوع التعليق. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | استيراد التعليقات التوضيحية من المستند إلى ملف XML. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | تصدير التعليقات التوضيحية من مستند XML. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


تهيئة فئة المُعَلِّق التي تقبل مسار المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | filePath | java.lang.String | مسار الملف |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


تهيئة فئة المُعَلِّق التي تقبل مسار المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| filePath | java.lang.String | مسار الملف |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | خيارات التحميل |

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


تهيئة فئة المُعَلِّق التي تقبل مسار المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| filePath | java.lang.String | مسار الملف |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | إعدادات المُعَلِّق |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


تهيئة فئة المُعَلِّق التي تقبل مسار المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| filePath | java.lang.String | مسار الملف |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | خيارات التحميل |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | إعدادات المُعَلِّق |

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


تهيئة فئة المُعَلِّق التي تقبل تدفق المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | دفق المستند |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


تهيئة فئة المُعَلِّق التي تقبل تدفق المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| inputStream | java.io.InputStream | دفق المستند |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | خيارات التحميل |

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


تهيئة فئة المُعَلِّق التي تقبل تدفق المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| inputStream | java.io.InputStream | دفق المستند |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | إعدادات المُعَلِّق |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


تهيئة فئة المُعَلِّق التي تقبل تدفق inputStream

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| inputStream | java.io.InputStream | دفق المستند |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | خيارات التحميل |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | إعدادات المُعَلِّق |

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


المستند

**Returns:**
[Document](../../com.groupdocs.annotation/document) - 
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

### save() {#save--}
```
public final void save()
```


يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | خيارات الحفظ. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | المستند | java.io.OutputStream | دفق الإخراج. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | filePath | java.lang.String | مسار ملف الإخراج. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


يحفظ outputStream بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| outputStream | java.io.OutputStream | دفق الإخراج. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | خيارات الحفظ. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


يحفظ المستند بعد إضافة أو تحديث أو إزالة التعليقات التوضيحية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| filePath | java.lang.String | مسار ملف الإخراج. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | خيارات الحفظ. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


تحرير

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


يضيف تعليقًا توضيحيًا إلى المستند

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | التعليق لإضافته. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


يضيف مجموعة من التعليقات التوضيحية إلى مستند.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | التعليقات | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | قائمة التعليقات للإضافة. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


يحدّث تعليق المستند.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | التعليق لتحديثه (يجب توفير المعرف). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


يحدّث مجموعة التعليقات التوضيحية للمستند.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | التعليقات | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | قائمة التعليقات التي سيتم تعيينها. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


يزيل التعليق التوضيحي من المستند حسب المعرف.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | annotationId | int | معرف التعليق الذي يجب إزالته. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


يزيل التعليق التوضيحي من المستند.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | التعليق الذي يجب إزالته. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


يزيل مجموعة من التعليقات التوضيحية من المستند حسب المعرفات المقدمة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | معرف التعليق الذي يجب إزالته. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


يزيل مجموعة من التعليقات التوضيحية من المستند حسب المعرفات المقدمة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | معرف التعليق الذي يجب إزالته. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


يزيل مجموعة من التعليقات التوضيحية من المستند.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | التعليقات التي يجب إزالتها. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


يحصل على مجموعات التعليقات التوضيحية للمستند.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - قائمة التعليقات.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


احصل على الإصدارات.

**Returns:**
java.util.List<java.lang.Object> - قائمة الإصدارات.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


احصل على التعليقات التوضيحية من الإصدارات.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| الإصدار | java.lang.Object | مفتاح الإصدار للإصدارات التي تريد إرجاعها |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - قائمة التعليقات التوضيحية من إصدارات محددة. إذا كان null سيعيد الأخير.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


يحصل على مجموعة من التعليقات التوضيحية للمستند حسب نوع التعليق.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | النوع | int | نوع التعليقات التوضيحية الذي يجب إرجاعه. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - قائمة التعليقات التوضيحية حسب النوع.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


استيراد التعليقات التوضيحية من المستند إلى ملف XML.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | outputPath | java.lang.String | مسار ملف الإخراج. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


تصدير التعليقات التوضيحية من مستند XML.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | filePath | java.lang.String | مسار ملف الإدخال. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




