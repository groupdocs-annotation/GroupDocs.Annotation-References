---
title: "AnnotationBase"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Basisklasse für alle Anmerkungstypen"
type: docs
weight: 10
url: /de/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

Basisklasse für alle Anmerkungstypen
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | Liest oder legt die eindeutige Kennung der Annotation fest |
| [setId(int value)](#setId-int-) | Liest oder legt die eindeutige Kennung der Annotation fest |
| [getCreatedOn()](#getCreatedOn--) | Liest oder legt das Erstellungsdatum der Annotation fest |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | Liest oder legt das Erstellungsdatum der Annotation fest |
| [getMessage()](#getMessage--) | Liest oder legt die Nachricht der Annotation fest |
| [setMessage(String value)](#setMessage-java.lang.String-) | Liest oder legt die Nachricht der Annotation fest |
| [getPageNumber()](#getPageNumber--) | Ermittelt oder legt die zu annotierende Seitenzahl fest |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | Ermittelt oder legt die zu annotierende Seitenzahl fest |
| [getReplies()](#getReplies--) | Stellt die Sammlung von Anmerkungsantworten dar |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | Stellt die Sammlung von Anmerkungsantworten dar |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | Textzustand vor der Anmerkung |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | Textzustand vor der Anmerkung |
| [getType()](#getType--) | Ermittelt oder legt den Anmerkungstyp fest |
| [setType(int value)](#setType-int-) | Ermittelt oder legt den Anmerkungstyp fest |
| [getUser()](#getUser--) | Ermittelt oder legt den Ersteller der Anmerkung fest |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Ermittelt oder legt den Ersteller der Anmerkung fest |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Vergleicht Basis-Anmerkungen mit der IEquatable Equals-Methode |
| [equals(Object obj)](#equals-java.lang.Object-) | Vergleicht Basis-Annotationen mit der standardmäßigen Objekt-Equals-Methode |
| [hashCode()](#hashCode--) | Gibt den HashCode der AnnotationBase-Nachricht, PageNumber und Typ-Eigenschaften zurück |
| [deepClone()](#deepClone--) | Gibt eine neue Instanz mit denselben Werten zurück |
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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Zähler | int |  |

### getId() {#getId--}
```
public final int getId()
```


Liest oder legt die eindeutige Kennung der Annotation fest

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Liest oder legt die eindeutige Kennung der Annotation fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


Liest oder legt das Erstellungsdatum der Annotation fest

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


Liest oder legt das Erstellungsdatum der Annotation fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


Liest oder legt die Nachricht der Annotation fest

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


Liest oder legt die Nachricht der Annotation fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


Ermittelt oder legt die zu annotierende Seitenzahl fest

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


Ermittelt oder legt die zu annotierende Seitenzahl fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


Stellt die Sammlung von Anmerkungsantworten dar

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


Stellt die Sammlung von Anmerkungsantworten dar

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


Textzustand vor der Anmerkung

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


Textzustand vor der Anmerkung

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


Ermittelt oder legt den Anmerkungstyp fest

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


Ermittelt oder legt den Anmerkungstyp fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Ermittelt oder legt den Ersteller der Anmerkung fest

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Ermittelt oder legt den Ersteller der Anmerkung fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


Vergleicht Basis-Anmerkungen mit der IEquatable Equals-Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Das AnnotationBase-Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Vergleicht Basis-Annotationen mit der standardmäßigen Objekt-Equals-Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | java.lang.Object | Das Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Gibt den HashCode der AnnotationBase-Nachricht, PageNumber und Typ-Eigenschaften zurück

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Gibt eine neue Instanz mit denselben Werten zurück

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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
