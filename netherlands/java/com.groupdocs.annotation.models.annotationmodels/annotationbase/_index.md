---
title: "AnnotationBase"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Basisklasse voor alle annotatietypen"
type: docs
weight: 10
url: /nl/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

Basisklasse voor alle annotatietypen
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | Haalt op of stelt de unieke identifier van de annotatie in |
| [setId(int value)](#setId-int-) | Haalt op of stelt de unieke identifier van de annotatie in |
| [getCreatedOn()](#getCreatedOn--) | Haalt op of stelt de aanmaakdatum van de annotatie in |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | Haalt op of stelt de aanmaakdatum van de annotatie in |
| [getMessage()](#getMessage--) | Haalt op of stelt het bericht van de annotatie in |
| [setMessage(String value)](#setMessage-java.lang.String-) | Haalt op of stelt het bericht van de annotatie in |
| [getPageNumber()](#getPageNumber--) | Haalt of stelt paginanummer in dat moet worden geannoteerd |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | Haalt of stelt paginanummer in dat moet worden geannoteerd |
| [getReplies()](#getReplies--) | Stelt de collectie van annotatieresponsen voor |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | Stelt de collectie van annotatieresponsen voor |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | Tekststatus vóór annotatie |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | Tekststatus vóór annotatie |
| [getType()](#getType--) | Haalt op of stelt annotatietype in |
| [setType(int value)](#setType-int-) | Haalt op of stelt annotatietype in |
| [getUser()](#getUser--) | Haalt op of stelt annotatie‑maker in |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Haalt op of stelt annotatie‑maker in |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Vergelijkt basisannotaties met behulp van de IEquatable Equals‑methode |
| [equals(Object obj)](#equals-java.lang.Object-) | Vergelijkt basisannotaties met behulp van de standaard object Equals-methode |
| [hashCode()](#hashCode--) | Retourneert de hashcode van de AnnotationBase Message-, PageNumber- en Type-eigenschappen |
| [deepClone()](#deepClone--) | Retourneert een nieuw exemplaar met dezelfde waarden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AnnotationBase() {#AnnotationBase--}
```
public AnnotationBase()
```


### getCounter() {#getCounter--}
```
public static int getCounter()
```




**Returns:**
int
### setCounter(int counter) {#setCounter-int-}
```
public static void setCounter(int counter)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| teller | int |  |

### getId() {#getId--}
```
public final int getId()
```


Haalt op of stelt de unieke identifier van de annotatie in

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Haalt op of stelt de unieke identifier van de annotatie in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


Haalt op of stelt de aanmaakdatum van de annotatie in

**Returns:**
java.util.Date - 
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


Haalt op of stelt de aanmaakdatum van de annotatie in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


Haalt op of stelt het bericht van de annotatie in

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


Haalt op of stelt het bericht van de annotatie in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


Haalt of stelt paginanummer in dat moet worden geannoteerd

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


Haalt of stelt paginanummer in dat moet worden geannoteerd

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


Stelt de collectie van annotatieresponsen voor

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


Stelt de collectie van annotatieresponsen voor

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


Tekststatus vóór annotatie

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


Tekststatus vóór annotatie

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


Haalt op of stelt annotatietype in

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


Haalt op of stelt annotatietype in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Haalt op of stelt annotatie‑maker in

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Haalt op of stelt annotatie‑maker in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


Vergelijkt basisannotaties met behulp van de IEquatable Equals‑methode

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Het AnnotationBase‑object om te vergelijken met het huidige object |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Vergelijkt basisannotaties met behulp van de standaard object Equals-methode

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| obj | java.lang.Object | Het object om te vergelijken met het huidige object |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Retourneert de hashcode van de AnnotationBase Message-, PageNumber- en Type-eigenschappen

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Retourneert een nieuw exemplaar met dezelfde waarden

**Returns:**
java.lang.Object -
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(ToStringStyle toStringStyle) {#toString-org.apache.commons.lang3.builder.ToStringStyle-}
```
public String toString(ToStringStyle toStringStyle)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
