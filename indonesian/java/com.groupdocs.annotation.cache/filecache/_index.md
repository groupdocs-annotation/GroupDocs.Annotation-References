---
title: "FileCache"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Mewakili cache lokal di disk."
type: docs
weight: 10
url: /id/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

Mewakili cache lokal di disk.
## Constructors

| Constructor | Deskripsi |
| --- | --- |
| [FileCache()](#FileCache--) | Menginisialisasi instance baru dari [FileCache](../../com.groupdocs.annotation.cache/filecache) kelas. |
| [FileCache(String path)](#FileCache-java.lang.String-) | Menginisialisasi instance baru dari [FileCache](../../com.groupdocs.annotation.cache/filecache) kelas. |
## Methods

| Method | Deskripsi |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | Mengembalikan semua nama file yang mengandung filter dalam nama file. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | Menyerialkan data ke disk lokal. |
### FileCache() {#FileCache--}
```
public FileCache()
```


Menginisialisasi instance baru dari [FileCache](../../com.groupdocs.annotation.cache/filecache) kelas.

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


Menginisialisasi instance baru dari [FileCache](../../com.groupdocs.annotation.cache/filecache) kelas.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| jalur | java.lang.String | Jalur tempat data cache akan disimpan |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


Mengembalikan semua nama file yang mengandung filter dalam nama file.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| filter | java.lang.String | Filter yang akan digunakan. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Nama file yang mengandung filter dalam nama file.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


Menyerialkan data ke disk lokal.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| kunci | java.lang.String | Pengidentifikasi unik untuk entri cache. |
| value | java.lang.Object | Objek yang akan diserialkan. |

