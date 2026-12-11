---
title: "Svar"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar ett svar på en annotering."
type: docs
weight: 14
url: /sv/java/com.groupdocs.annotation.models/reply/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable
```
public class Reply implements System.ICloneable, Cloneable
```

Representerar ett svar på en annotering.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [Reply()](#Reply--) |  |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getId()](#getId--) | Svar-ID |
| [setId(int value)](#setId-int-) | Svar-ID |
| [getUser()](#getUser--) | Svarsskapare |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Svarsskapare |
| [getComment()](#getComment--) | Svarskommentar |
| [setComment(String value)](#setComment-java.lang.String-) | Svarskommentar |
| [getRepliedOn()](#getRepliedOn--) | Svarsskapandedatum |
| [setRepliedOn(Date value)](#setRepliedOn-java.util.Date-) | Svarsskapandedatum |
| [getParentReply()](#getParentReply--) | Föräldrasvar |
| [setParentReply(Reply value)](#setParentReply-com.groupdocs.annotation.models.Reply-) | Föräldrasvar |
| [deepClone()](#deepClone--) | Returnerar en ny instans med samma värden |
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


Svar-ID

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Svar-ID

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Svarsskapare

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Svarsskapare

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### getComment() {#getComment--}
```
public final String getComment()
```


Svarskommentar

**Returns:**
java.lang.String -
### setComment(String value) {#setComment-java.lang.String-}
```
public final void setComment(String value)
```


Svarskommentar

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### getRepliedOn() {#getRepliedOn--}
```
public final Date getRepliedOn()
```


Svarsskapandedatum

**Returns:**
java.util.Date -
### setRepliedOn(Date value) {#setRepliedOn-java.util.Date-}
```
public final void setRepliedOn(Date value)
```


Svarsskapandedatum

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.util.Date |  |

### getParentReply() {#getParentReply--}
```
public final Reply getParentReply()
```


Föräldrasvar

**Returns:**
[Reply](../../com.groupdocs.annotation.models/reply) - 
### setParentReply(Reply value) {#setParentReply-com.groupdocs.annotation.models.Reply-}
```
public final void setParentReply(Reply value)
```


Föräldrasvar

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [Reply](../../com.groupdocs.annotation.models/reply) |  |

### deepClone() {#deepClone--}
```
public final Object deepClone()
```


Returnerar en ny instans med samma värden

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
