---
title: "FileCache"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta una cache locale su disco."
type: docs
weight: 10
url: /it/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

Rappresenta una cache locale su disco.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [FileCache()](#FileCache--) | Inizializza una nuova istanza della classe [FileCache](../../com.groupdocs.annotation.cache/filecache). |
| [FileCache(String path)](#FileCache-java.lang.String-) | Inizializza una nuova istanza della classe [FileCache](../../com.groupdocs.annotation.cache/filecache). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | Restituisce tutti i nomi file che contengono il filtro nel nome del file. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | Serializza i dati sul disco locale. |
### FileCache() {#FileCache--}
```
public FileCache()
```


Inizializza una nuova istanza della classe [FileCache](../../com.groupdocs.annotation.cache/filecache).

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


Inizializza una nuova istanza della classe [FileCache](../../com.groupdocs.annotation.cache/filecache).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | java.lang.String | Percorso in cui verranno salvati i dati della cache |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


Restituisce tutti i nomi file che contengono il filtro nel nome del file.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filtro | java.lang.String | Il filtro da utilizzare. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Nomi file che contengono il filtro nel nome del file.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


Serializza i dati sul disco locale.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| chiave | java.lang.String | Un identificatore univoco per la voce della cache. |
| valore | java.lang.Object | L'oggetto da serializzare. |

