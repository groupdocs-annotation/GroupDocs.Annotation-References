---
title: "FileCache"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa una caché local en disco."
type: docs
weight: 10
url: /es/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

Representa una caché local en disco.
## Constructores

| Constructor | Descripción |
| --- | --- |
| [FileCache()](#FileCache--) | Inicializa una nueva instancia de la clase [FileCache](../../com.groupdocs.annotation.cache/filecache). |
| [FileCache(String path)](#FileCache-java.lang.String-) | Inicializa una nueva instancia de la clase [FileCache](../../com.groupdocs.annotation.cache/filecache). |
## Métodos

| Método | Descripción |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | Devuelve todos los nombres de archivo que contienen el filtro en el nombre del archivo. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | Serializa datos al disco local. |
### FileCache() {#FileCache--}
```
public FileCache()
```


Inicializa una nueva instancia de la clase [FileCache](../../com.groupdocs.annotation.cache/filecache).

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


Inicializa una nueva instancia de la clase [FileCache](../../com.groupdocs.annotation.cache/filecache).

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | java.lang.String | Ruta donde se guardarán los datos de caché |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


Devuelve todos los nombres de archivo que contienen el filtro en el nombre del archivo.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filtro | java.lang.String | El filtro a usar. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Nombres de archivo que contienen el filtro en el nombre del archivo.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


Serializa datos al disco local.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| clave | java.lang.String | Un identificador único para la entrada de caché. |
| valor | java.lang.Object | El objeto a serializar. |

