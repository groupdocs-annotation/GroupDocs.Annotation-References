---
title: "Antwort"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt eine Annotationsantwort dar."
type: docs
weight: 14
url: /de/java/com.groupdocs.annotation.models/reply/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable
```
public class Reply implements System.ICloneable, Cloneable
```

Stellt eine Annotationsantwort dar.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [Reply()](#Reply--) |  |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getId()](#getId--) | Antwort-ID |
| [setId(int value)](#setId-int-) | Antwort-ID |
| [getUser()](#getUser--) | Ersteller der Antwort |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Ersteller der Antwort |
| [getComment()](#getComment--) | Antwortkommentar |
| [setComment(String value)](#setComment-java.lang.String-) | Antwortkommentar |
| [getRepliedOn()](#getRepliedOn--) | Erstellungsdatum der Antwort |
| [setRepliedOn(Date value)](#setRepliedOn-java.util.Date-) | Erstellungsdatum der Antwort |
| [getParentReply()](#getParentReply--) | Elternantwort |
| [setParentReply(Reply value)](#setParentReply-com.groupdocs.annotation.models.Reply-) | Elternantwort |
| [deepClone()](#deepClone--) | Gibt eine neue Instanz mit denselben Werten zurück |
| [clone()](#clone--) |  |
| [toString()](#toString--) |  |
### Reply() {#Reply--}
```
public Reply()
```


### getId() {#getId--}
```
public final int getId()
```


Antwort-ID

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Antwort-ID

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Ersteller der Antwort

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Ersteller der Antwort

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### getComment() {#getComment--}
```
public final String getComment()
```


Antwortkommentar

**Returns:**
java.lang.String -
### setComment(String value) {#setComment-java.lang.String-}
```
public final void setComment(String value)
```


Antwortkommentar

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### getRepliedOn() {#getRepliedOn--}
```
public final Date getRepliedOn()
```


Erstellungsdatum der Antwort

**Returns:**
java.util.Date -
### setRepliedOn(Date value) {#setRepliedOn-java.util.Date-}
```
public final void setRepliedOn(Date value)
```


Erstellungsdatum der Antwort

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.util.Date |  |

### getParentReply() {#getParentReply--}
```
public final Reply getParentReply()
```


Elternantwort

**Returns:**
[Reply](../../com.groupdocs.annotation.models/reply) - 
### setParentReply(Reply value) {#setParentReply-com.groupdocs.annotation.models.Reply-}
```
public final void setParentReply(Reply value)
```


Elternantwort

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Reply](../../com.groupdocs.annotation.models/reply) |  |

### deepClone() {#deepClone--}
```
public final Object deepClone()
```


Gibt eine neue Instanz mit denselben Werten zurück

**Returns:**
java.lang.Object -
### clone() {#clone--}
```
public Object clone()
```




**Returns:**
java.lang.Object
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
