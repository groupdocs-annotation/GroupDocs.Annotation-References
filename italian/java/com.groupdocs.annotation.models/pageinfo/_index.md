---
title: "PageInfo"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta le informazioni della pagina del documento."
type: docs
weight: 10
url: /it/java/com.groupdocs.annotation.models/pageinfo/
---
**Inheritance:**
java.lang.Object
```
public class PageInfo
```

Rappresenta le informazioni della pagina del documento.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [PageInfo()](#PageInfo--) |  |
| [PageInfo(int width, int height)](#PageInfo-int-int-) | Inizializza una nuova istanza della classe [PageInfo](../../com.groupdocs.annotation.models/pageinfo). |
| [PageInfo(PageInfo pageInfo)](#PageInfo-com.groupdocs.annotation.models.PageInfo-) | Inizializza una nuova istanza della classe [PageInfo](../../com.groupdocs.annotation.models/pageinfo). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getWidth()](#getWidth--) | Larghezza pagina |
| [setWidth(int value)](#setWidth-int-) | Larghezza pagina |
| [getHeight()](#getHeight--) | Altezza pagina |
| [setHeight(int value)](#setHeight-int-) | Altezza pagina |
| [getPageNumber()](#getPageNumber--) | Numero pagina |
| [setPageNumber(int value)](#setPageNumber-int-) | Numero pagina |
| [getTextLines()](#getTextLines--) | Informazioni sulle righe di testo |
| [setTextLines(List<TextLineInfo> value)](#setTextLines-java.util.List-com.groupdocs.annotation.models.TextLineInfo--) | Informazioni sulle righe di testo |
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


Inizializza una nuova istanza della classe [PageInfo](../../com.groupdocs.annotation.models/pageinfo).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| larghezza | int | Larghezza pagina. |
| altezza | int | Altezza pagina. |

### PageInfo(PageInfo pageInfo) {#PageInfo-com.groupdocs.annotation.models.PageInfo-}
```
public PageInfo(PageInfo pageInfo)
```


Inizializza una nuova istanza della classe [PageInfo](../../com.groupdocs.annotation.models/pageinfo).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| pageInfo | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) | Fonte informazioni pagina. |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Larghezza pagina

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Larghezza pagina

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Altezza pagina

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Altezza pagina

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### getPageNumber() {#getPageNumber--}
```
public final int getPageNumber()
```


Numero pagina

**Returns:**
int -
### setPageNumber(int value) {#setPageNumber-int-}
```
public final void setPageNumber(int value)
```


Numero pagina

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### getTextLines() {#getTextLines--}
```
public final List<TextLineInfo> getTextLines()
```


Informazioni sulle righe di testo

**Returns:**
java.util.List<com.groupdocs.annotation.models.TextLineInfo> -
### setTextLines(List<TextLineInfo> value) {#setTextLines-java.util.List-com.groupdocs.annotation.models.TextLineInfo--}
```
public final void setTextLines(List<TextLineInfo> value)
```


Informazioni sulle righe di testo

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.util.List<com.groupdocs.annotation.models.TextLineInfo> |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| obj | java.lang.Object |  |

**Returns:**
boolean
### equals(PageInfo obj1, PageInfo obj2) {#equals-com.groupdocs.annotation.models.PageInfo-com.groupdocs.annotation.models.PageInfo-}
```
public static boolean equals(PageInfo obj1, PageInfo obj2)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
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
