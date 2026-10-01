---
title: "FileCache"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar en lokal cache på disk."
type: docs
weight: 10
url: /sv/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

Representerar en lokal cache på disk.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [FileCache()](#FileCache--) | Initierar en ny instans av klassen [FileCache](../../com.groupdocs.annotation.cache/filecache). |
| [FileCache(String path)](#FileCache-java.lang.String-) | Initierar en ny instans av klassen [FileCache](../../com.groupdocs.annotation.cache/filecache). |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | Returnerar alla filnamn som innehåller filtret i filnamnet. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | Serialiserar data till den lokala disken. |
### FileCache() {#FileCache--}
```
public FileCache()
```


Initierar en ny instans av klassen [FileCache](../../com.groupdocs.annotation.cache/filecache).

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


Initierar en ny instans av klassen [FileCache](../../com.groupdocs.annotation.cache/filecache).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | java.lang.String | Sökväg där cachedata kommer att sparas |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


Returnerar alla filnamn som innehåller filtret i filnamnet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filter | java.lang.String | Filtret att använda. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Filnamn som innehåller filtret i filnamnet.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


Serialiserar data till den lokala disken.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| nyckel | java.lang.String | En unik identifierare för cacheposten. |
| värde | java.lang.Object | Objektet att serialisera. |

