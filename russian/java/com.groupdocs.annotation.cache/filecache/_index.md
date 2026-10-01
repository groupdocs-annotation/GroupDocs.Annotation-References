---
title: "FileCache"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет локальный кэш на диске."
type: docs
weight: 10
url: /ru/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

Представляет локальный кэш на диске.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [FileCache()](#FileCache--) | Инициализирует новый экземпляр класса [FileCache](../../com.groupdocs.annotation.cache/filecache). |
| [FileCache(String path)](#FileCache-java.lang.String-) | Инициализирует новый экземпляр класса [FileCache](../../com.groupdocs.annotation.cache/filecache). |
## Методы

| Метод | Описание |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | Возвращает все имена файлов, которые содержат фильтр в имени файла. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | Сериализует данные на локальный диск. |
### FileCache() {#FileCache--}
```
public FileCache()
```


Инициализирует новый экземпляр класса [FileCache](../../com.groupdocs.annotation.cache/filecache).

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


Инициализирует новый экземпляр класса [FileCache](../../com.groupdocs.annotation.cache/filecache).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | java.lang.String | Путь, где будут сохраняться данные кэша |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


Возвращает все имена файлов, которые содержат фильтр в имени файла.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| фильтр | java.lang.String | Фильтр, который будет использоваться. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Имена файлов, которые содержат фильтр в имени файла.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


Сериализует данные на локальный диск.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| ключ | java.lang.String | Уникальный идентификатор записи кэша. |
| значение | java.lang.Object | Объект для сериализации. |

