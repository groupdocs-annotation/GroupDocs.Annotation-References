---
title: "Документ"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет свойства документа"
type: docs
weight: 12
url: /ru/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

Представляет свойства документа
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | Инициализирует новый экземпляр класса [Document](../../com.groupdocs.annotation/document). |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | Инициализирует новый экземпляр класса [Document](../../com.groupdocs.annotation/document). |
## Методы

| Метод | Описание |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | Имя документа |
| [setName(String value)](#setName-java.lang.String-) | Имя документа |
| [getStreamSize()](#getStreamSize--) | Размер документа |
| [createStream()](#createStream--) | Создаёт поток ввода документа |
| [getPassword()](#getPassword--) | Пароль документа |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | Поворот документа |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Поворот документа |
| [getProcessPages()](#getProcessPages--) | Страницы документа |
| [setProcessPages(int value)](#setProcessPages-int-) | Страницы документа |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | Создаёт предварительный просмотр страниц документа. |
| [getDocumentInfo()](#getDocumentInfo--) | Получает информацию о документе - тип документа и размер, количество страниц и т.д. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | Изменить качество изображения и добавить изображение в документ |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


Инициализирует новый экземпляр класса [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | java.io.InputStream | Поток документа. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


Инициализирует новый экземпляр класса [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | java.io.InputStream | Поток документа. |
| пароль | java.lang.String | Пароль документа. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


Имя документа

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Имя документа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


Размер документа

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


Создаёт поток ввода документа

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


Пароль документа

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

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

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


Создаёт предварительный просмотр страниц документа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | Параметры предварительного просмотра документа |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


Получает информацию о документе - тип документа и размер, количество страниц и т.д.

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


Изменить качество изображения и добавить изображение в документ

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| dataDir | java.lang.String | Укажите путь к входному PDF-файлу |
| jpgFileName | java.lang.String | Путь к JPG-файлу |
| pageNumber | int | Страница, в которую будет вставлено изображение |
| imageQuality | int | Установите качество изображения от 1 до 100, "1" - наименьшее разрешение, "100" - наибольшее |

