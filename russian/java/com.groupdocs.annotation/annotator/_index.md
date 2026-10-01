---
title: "Аннотатор"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет основной класс, который управляет процессом аннотирования документа."
type: docs
weight: 10
url: /ru/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

Представляет основной класс, который управляет процессом аннотирования документа.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | Инициализировать класс аннотатора, который принимает путь к документу |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | Инициализировать класс аннотатора, который принимает путь к документу |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | Инициализировать класс аннотатора, который принимает путь к документу |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Инициализировать класс аннотатора, который принимает путь к документу |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | Инициализировать класс аннотатора, который принимает поток документа |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | Инициализировать класс аннотатора, который принимает поток документа |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | Инициализировать класс аннотатора, который принимает поток документа |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Инициализировать класс аннотатора, который принимает поток inputStream |
## Методы

| Метод | Описание |
| --- | --- |
| [getDocument()](#getDocument--) | Документ |
| [getRotation()](#getRotation--) | Поворот документа |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Поворот документа |
| [getProcessPages()](#getProcessPages--) | Страницы документа |
| [setProcessPages(int value)](#setProcessPages-int-) | Страницы документа |
| [save()](#save--) | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [save(String filePath)](#save-java.lang.String-) | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | Сохраняет outputStream после добавления, обновления или удаления аннотаций. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [dispose()](#dispose--) | Освободить |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Добавляет аннотацию в документ |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Добавляет коллекцию аннотаций в документ. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Обновляет аннотацию документа. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Обновляет коллекцию аннотаций документа. |
| [remove(int annotationId)](#remove-int-) | Удаляет аннотацию из документа по идентификатору. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Удаляет аннотацию из документа. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | Удаляет коллекцию аннотаций из документа по предоставленным идентификаторам аннотаций. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | Удаляет коллекцию аннотаций из документа по предоставленным идентификаторам аннотаций. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Удаляет коллекцию аннотаций из документа. |
| [get()](#get--) | Получает коллекции аннотаций документа. |
| [getVersionsList()](#getVersionsList--) | Получить версии. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | Получить аннотации из версий. |
| [get(int type)](#get-int-) | Получает коллекцию аннотаций документа по типу аннотации. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | Импортировать аннотации из документа в XML‑файл. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | Экспортировать аннотации из XML‑документа. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


Инициализировать класс аннотатора, который принимает путь к документу

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | filePath | java.lang.String | Путь к файлу |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


Инициализировать класс аннотатора, который принимает путь к документу

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Путь к файлу |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Параметры загрузки |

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


Инициализировать класс аннотатора, который принимает путь к документу

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Путь к файлу |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Настройки аннотатора |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


Инициализировать класс аннотатора, который принимает путь к документу

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Путь к файлу |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Параметры загрузки |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Настройки аннотатора |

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


Инициализировать класс аннотатора, который принимает поток документа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | Поток документа |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


Инициализировать класс аннотатора, который принимает поток документа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| inputStream | java.io.InputStream | Поток документа |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Параметры загрузки |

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


Инициализировать класс аннотатора, который принимает поток документа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| inputStream | java.io.InputStream | Поток документа |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Настройки аннотатора |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


Инициализировать класс аннотатора, который принимает поток inputStream

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| inputStream | java.io.InputStream | Поток документа |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Параметры загрузки |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Настройки аннотатора |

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


Документ

**Returns:**
[Document](../../com.groupdocs.annotation/document) - 
### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Поворот документа

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Поворот документа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Страницы документа

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Страницы документа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### save() {#save--}
```
public final void save()
```


Сохраняет документ после добавления, обновления или удаления аннотаций.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


Сохраняет документ после добавления, обновления или удаления аннотаций.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Параметры сохранения. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


Сохраняет документ после добавления, обновления или удаления аннотаций.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | документ | java.io.OutputStream | Выходной поток. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Сохраняет документ после добавления, обновления или удаления аннотаций.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | filePath | java.lang.String | Путь к выходному файлу. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


Сохраняет outputStream после добавления, обновления или удаления аннотаций.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| outputStream | java.io.OutputStream | Выходной поток. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Параметры сохранения. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


Сохраняет документ после добавления, обновления или удаления аннотаций.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Путь к выходному файлу. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Параметры сохранения. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


Освободить

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


Добавляет аннотацию в документ

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Аннотация для добавления. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


Добавляет коллекцию аннотаций в документ.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | аннотации | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Список аннотаций для добавления. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


Обновляет аннотацию документа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Аннотация для обновления (необходимо указать Id). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


Обновляет коллекцию аннотаций документа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | аннотации | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Список аннотаций, который будет установлен. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


Удаляет аннотацию из документа по идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | annotationId | int | Id аннотации, которую необходимо удалить. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


Удаляет аннотацию из документа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Аннотация, которую необходимо удалить. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


Удаляет коллекцию аннотаций из документа по предоставленным идентификаторам аннотаций.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Id аннотации, которую необходимо удалить. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


Удаляет коллекцию аннотаций из документа по предоставленным идентификаторам аннотаций.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | Id аннотации, которую необходимо удалить. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


Удаляет коллекцию аннотаций из документа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Аннотации, которые необходимо удалить. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


Получает коллекции аннотаций документа.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Список аннотаций.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


Получить версии.

**Returns:**
java.util.List<java.lang.Object> - Список версий.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


Получить аннотации из версий.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| версия | java.lang.Object | Ключ версии, которую вы хотите вернуть |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Список аннотаций из конкретных версий. Если null, будет возвращена последняя.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


Получает коллекцию аннотаций документа по типу аннотации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | тип | int | Тип аннотаций, который должен быть возвращён. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Список аннотаций по типу.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


Импортировать аннотации из документа в XML‑файл.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | outputPath | java.lang.String | Путь к выходному файлу. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


Экспортировать аннотации из XML‑документа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | filePath | java.lang.String | Путь к входному файлу. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




