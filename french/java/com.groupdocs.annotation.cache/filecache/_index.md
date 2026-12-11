---
title: "FileCache"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente un cache local sur disque."
type: docs
weight: 10
url: /fr/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

Représente un cache local sur disque.
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [FileCache()](#FileCache--) | Initialise une nouvelle instance de la classe [FileCache](../../com.groupdocs.annotation.cache/filecache). |
| [FileCache(String path)](#FileCache-java.lang.String-) | Initialise une nouvelle instance de la classe [FileCache](../../com.groupdocs.annotation.cache/filecache). |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | Renvoie tous les noms de fichiers qui contiennent le filtre dans le nom de fichier. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | Sérialise les données sur le disque local. |
### FileCache() {#FileCache--}
```
public FileCache()
```


Initialise une nouvelle instance de la classe [FileCache](../../com.groupdocs.annotation.cache/filecache).

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


Initialise une nouvelle instance de la classe [FileCache](../../com.groupdocs.annotation.cache/filecache).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | java.lang.String | Chemin où les données du cache seront enregistrées |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


Renvoie tous les noms de fichiers qui contiennent le filtre dans le nom de fichier.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| filtre | java.lang.String | Le filtre à utiliser. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Noms de fichiers qui contiennent le filtre dans le nom de fichier.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


Sérialise les données sur le disque local.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| clé | java.lang.String | Un identifiant unique pour l'entrée du cache. |
| valeur | java.lang.Object | L'objet à sérialiser. |

