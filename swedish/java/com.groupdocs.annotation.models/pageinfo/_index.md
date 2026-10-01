---
title: "PageInfo"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar information om dokumentsida."
type: docs
weight: 10
url: /sv/java/com.groupdocs.annotation.models/pageinfo/
---
**Inheritance:**
java.lang.Object
```
public class PageInfo
```

Representerar information om dokumentsida.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [PageInfo()](#PageInfo--) |  |
| [PageInfo(int width, int height)](#PageInfo-int-int-) | Initierar en ny instans av klassen [PageInfo](../../com.groupdocs.annotation.models/pageinfo). |
| [PageInfo(PageInfo pageInfo)](#PageInfo-com.groupdocs.annotation.models.PageInfo-) | Initierar en ny instans av klassen [PageInfo](../../com.groupdocs.annotation.models/pageinfo). |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getWidth()](#getWidth--) | Sidbredd |
| [setWidth(int value)](#setWidth-int-) | Sidbredd |
| [getHeight()](#getHeight--) | Sidhöjd |
| [setHeight(int value)](#setHeight-int-) | Sidhöjd |
| [getPageNumber()](#getPageNumber--) | Sidnummer |
| [setPageNumber(int value)](#setPageNumber-int-) | Sidnummer |
| [getTextLines()](#getTextLines--) | Information om textrader |
| [setTextLines(List<TextLineInfo> value)](#setTextLines-java.util.List-com.groupdocs.annotation.models.TextLineInfo--) | Information om textrader |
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


Initierar en ny instans av klassen [PageInfo](../../com.groupdocs.annotation.models/pageinfo).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| bredd | int | Sidbredd. |
| höjd | int | Sidhöjd. |

### PageInfo(PageInfo pageInfo) {#PageInfo-com.groupdocs.annotation.models.PageInfo-}
```
public PageInfo(PageInfo pageInfo)
```


Initierar en ny instans av klassen [PageInfo](../../com.groupdocs.annotation.models/pageinfo).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| pageInfo | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) | Källa för sidinformation. |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Sidbredd

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Sidbredd

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Sidhöjd

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Sidhöjd

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### getPageNumber() {#getPageNumber--}
```
public final int getPageNumber()
```


Sidnummer

**Returns:**
int -
### setPageNumber(int value) {#setPageNumber-int-}
```
public final void setPageNumber(int value)
```


Sidnummer

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### getTextLines() {#getTextLines--}
```
public final List<TextLineInfo> getTextLines()
```


Information om textrader

**Returns:**
java.util.List<com.groupdocs.annotation.models.TextLineInfo> -
### setTextLines(List<TextLineInfo> value) {#setTextLines-java.util.List-com.groupdocs.annotation.models.TextLineInfo--}
```
public final void setTextLines(List<TextLineInfo> value)
```


Information om textrader

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.util.List<com.groupdocs.annotation.models.TextLineInfo> |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | java.lang.Object |  |

**Returns:**
boolean
### equals(PageInfo obj1, PageInfo obj2) {#equals-com.groupdocs.annotation.models.PageInfo-com.groupdocs.annotation.models.PageInfo-}
```
public static boolean equals(PageInfo obj1, PageInfo obj2)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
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
