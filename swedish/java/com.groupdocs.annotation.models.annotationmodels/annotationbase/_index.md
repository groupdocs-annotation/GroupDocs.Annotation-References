---
title: "AnnotationBase"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Basisklass för alla annoteringstyper"
type: docs
weight: 10
url: /sv/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

Basisklass för alla annoteringstyper
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | Hämtar eller anger unik identifierare för annotationen |
| [setId(int value)](#setId-int-) | Hämtar eller anger unik identifierare för annotationen |
| [getCreatedOn()](#getCreatedOn--) | Hämtar eller anger skapelsedatum för annotationen |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | Hämtar eller anger skapelsedatum för annotationen |
| [getMessage()](#getMessage--) | Hämtar eller anger meddelande för annotationen |
| [setMessage(String value)](#setMessage-java.lang.String-) | Hämtar eller anger meddelande för annotationen |
| [getPageNumber()](#getPageNumber--) | Hämtar eller anger sidnummer som ska annoteras |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | Hämtar eller anger sidnummer som ska annoteras |
| [getReplies()](#getReplies--) | Representerar samling av svar på annoteringar |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | Representerar samling av svar på annoteringar |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | Textstatus före annotering |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | Textstatus före annotering |
| [getType()](#getType--) | Hämtar eller anger typ av annotering |
| [setType(int value)](#setType-int-) | Hämtar eller anger typ av annotering |
| [getUser()](#getUser--) | Hämtar eller anger skapare av annotering |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Hämtar eller anger skapare av annotering |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Jämför basannoteringar med IEquatable Equals-metoden |
| [equals(Object obj)](#equals-java.lang.Object-) | Jämför basannotationer med standardobjektets Equals‑metod |
| [hashCode()](#hashCode--) | Returnerar HashCode för AnnotationBase Message, PageNumber och Type Properties |
| [deepClone()](#deepClone--) | Returnerar en ny instans med samma värden |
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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| räknare | int |  |

### getId() {#getId--}
```
public final int getId()
```


Hämtar eller anger unik identifierare för annotationen

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Hämtar eller anger unik identifierare för annotationen

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


Hämtar eller anger skapelsedatum för annotationen

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


Hämtar eller anger skapelsedatum för annotationen

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


Hämtar eller anger meddelande för annotationen

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


Hämtar eller anger meddelande för annotationen

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


Hämtar eller anger sidnummer som ska annoteras

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


Hämtar eller anger sidnummer som ska annoteras

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


Representerar samling av svar på annoteringar

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


Representerar samling av svar på annoteringar

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


Textstatus före annotering

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


Textstatus före annotering

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


Hämtar eller anger typ av annotering

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


Hämtar eller anger typ av annotering

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Hämtar eller anger skapare av annotering

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Hämtar eller anger skapare av annotering

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


Jämför basannoteringar med IEquatable Equals-metoden

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | AnnotationBase-objektet att jämföra med det aktuella objektet |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Jämför basannotationer med standardobjektets Equals‑metod

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | java.lang.Object | Objektet att jämföra med det aktuella objektet |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Returnerar HashCode för AnnotationBase Message, PageNumber och Type Properties

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Returnerar en ny instans med samma värden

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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
