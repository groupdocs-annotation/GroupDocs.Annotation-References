---
title: "FileCache"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt einen lokalen Festplattencache dar."
type: docs
weight: 10
url: /de/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

Stellt einen lokalen Festplattencache dar.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [FileCache()](#FileCache--) | Initialisiert eine neue Instanz der Klasse [FileCache](../../com.groupdocs.annotation.cache/filecache). |
| [FileCache(String path)](#FileCache-java.lang.String-) | Initialisiert eine neue Instanz der Klasse [FileCache](../../com.groupdocs.annotation.cache/filecache). |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | Gibt alle Dateinamen zurück, die den Filter im Dateinamen enthalten. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | Serialisiert Daten auf die lokale Festplatte. |
### FileCache() {#FileCache--}
```
public FileCache()
```


Initialisiert eine neue Instanz der Klasse [FileCache](../../com.groupdocs.annotation.cache/filecache).

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


Initialisiert eine neue Instanz der Klasse [FileCache](../../com.groupdocs.annotation.cache/filecache).

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | java.lang.String | Pfad, an dem die Cache-Daten gespeichert werden |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


Gibt alle Dateinamen zurück, die den Filter im Dateinamen enthalten.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Filter | java.lang.String | Der zu verwendende Filter. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Dateinamen, die den Filter im Dateinamen enthalten.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


Serialisiert Daten auf die lokale Festplatte.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Schlüssel | java.lang.String | Ein eindeutiger Bezeichner für den Cache-Eintrag. |
| Wert | java.lang.Object | Das zu serialisierende Objekt. |

