---
title: "FileCache"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Stelt een lokale cache op schijf voor."
type: docs
weight: 10
url: /nl/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

Stelt een lokale cache op schijf voor.
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [FileCache()](#FileCache--) | Initialiseert een nieuw exemplaar van de [FileCache](../../com.groupdocs.annotation.cache/filecache) klasse. |
| [FileCache(String path)](#FileCache-java.lang.String-) | Initialiseert een nieuw exemplaar van de [FileCache](../../com.groupdocs.annotation.cache/filecache) klasse. |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | Retourneert alle bestandsnamen die de filter bevatten in de bestandsnaam. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | Serialiseert gegevens naar de lokale schijf. |
### FileCache() {#FileCache--}
```
public FileCache()
```


Initialiseert een nieuw exemplaar van de [FileCache](../../com.groupdocs.annotation.cache/filecache) klasse.

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


Initialiseert een nieuw exemplaar van de [FileCache](../../com.groupdocs.annotation.cache/filecache) klasse.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | java.lang.String | Pad waar cachegegevens worden opgeslagen |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


Retourneert alle bestandsnamen die de filter bevatten in de bestandsnaam.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| filter | java.lang.String | De te gebruiken filter. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Bestandsnamen die de filter bevatten in de bestandsnaam.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


Serialiseert gegevens naar de lokale schijf.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sleutel | java.lang.String | Een unieke identifier voor het cache‑item. |
| waarde | java.lang.Object | Het object om te serialiseren. |

