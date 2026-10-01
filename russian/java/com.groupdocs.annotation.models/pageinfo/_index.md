---
title: "PageInfo"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет информацию о странице документа."
type: docs
weight: 10
url: /ru/java/com.groupdocs.annotation.models/pageinfo/
---
**Inheritance:**
java.lang.Object
```
public class PageInfo
```

Представляет информацию о странице документа.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [PageInfo()](#PageInfo--) |  |
| [PageInfo(int width, int height)](#PageInfo-int-int-) | Инициализирует новый экземпляр класса [PageInfo](../../com.groupdocs.annotation.models/pageinfo). |
| [PageInfo(PageInfo pageInfo)](#PageInfo-com.groupdocs.annotation.models.PageInfo-) | Инициализирует новый экземпляр класса [PageInfo](../../com.groupdocs.annotation.models/pageinfo). |
## Методы

| Метод | Описание |
| --- | --- |
| [getWidth()](#getWidth--) | Ширина страницы |
| [setWidth(int value)](#setWidth-int-) | Ширина страницы |
| [getHeight()](#getHeight--) | Высота страницы |
| [setHeight(int value)](#setHeight-int-) | Высота страницы |
| [getPageNumber()](#getPageNumber--) | Номер страницы |
| [setPageNumber(int value)](#setPageNumber-int-) | Номер страницы |
| [getTextLines()](#getTextLines--) | Информация о строках текста |
| [setTextLines(List<TextLineInfo> value)](#setTextLines-java.util.List-com.groupdocs.annotation.models.TextLineInfo--) | Информация о строках текста |
| [equals(Object obj)](#equals-java.lang.Object-) |  |
| [equals(PageInfo obj1, PageInfo obj2)](#equals-com.groupdocs.annotation.models.PageInfo-com.groupdocs.annotation.models.PageInfo-) |  |
| [hashCode()](#hashCode--) |  |
### PageInfo() {#PageInfo--}
```
public PageInfo()
```


### PageInfo(int width, int height) {#PageInfo-int-int-}
```
public PageInfo(int width, int height)
```


Инициализирует новый экземпляр класса [PageInfo](../../com.groupdocs.annotation.models/pageinfo).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| width | int | Ширина страницы. |
| height | int | Высота страницы. |

### PageInfo(PageInfo pageInfo) {#PageInfo-com.groupdocs.annotation.models.PageInfo-}
```
public PageInfo(PageInfo pageInfo)
```


Инициализирует новый экземпляр класса [PageInfo](../../com.groupdocs.annotation.models/pageinfo).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| pageInfo | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) | Источник информации о странице. |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Ширина страницы

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Ширина страницы

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Высота страницы

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Высота страницы

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### getPageNumber() {#getPageNumber--}
```
public final int getPageNumber()
```


Номер страницы

**Returns:**
int -
### setPageNumber(int value) {#setPageNumber-int-}
```
public final void setPageNumber(int value)
```


Номер страницы

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### getTextLines() {#getTextLines--}
```
public final List<TextLineInfo> getTextLines()
```


Информация о строках текста

**Returns:**
java.util.List<com.groupdocs.annotation.models.TextLineInfo> -
### setTextLines(List<TextLineInfo> value) {#setTextLines-java.util.List-com.groupdocs.annotation.models.TextLineInfo--}
```
public final void setTextLines(List<TextLineInfo> value)
```


Информация о строках текста

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.util.List<com.groupdocs.annotation.models.TextLineInfo> |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object |  |

**Returns:**
boolean
### equals(PageInfo obj1, PageInfo obj2) {#equals-com.groupdocs.annotation.models.PageInfo-com.groupdocs.annotation.models.PageInfo-}
```
public static boolean equals(PageInfo obj1, PageInfo obj2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj1 | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) |  |
| obj2 | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) |  |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```




**Returns:**
int
