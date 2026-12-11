---
title: "Risposta"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta una risposta all'annotazione."
type: docs
weight: 14
url: /it/java/com.groupdocs.annotation.models/reply/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable
```
public class Reply implements System.ICloneable, Cloneable
```

Rappresenta una risposta all'annotazione.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [Reply()](#Reply--) |  |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getId()](#getId--) | ID risposta |
| [setId(int value)](#setId-int-) | ID risposta |
| [getUser()](#getUser--) | Creatore della risposta |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Creatore della risposta |
| [getComment()](#getComment--) | Commento della risposta |
| [setComment(String value)](#setComment-java.lang.String-) | Commento della risposta |
| [getRepliedOn()](#getRepliedOn--) | Data di creazione della risposta |
| [setRepliedOn(Date value)](#setRepliedOn-java.util.Date-) | Data di creazione della risposta |
| [getParentReply()](#getParentReply--) | Risposta genitore |
| [setParentReply(Reply value)](#setParentReply-com.groupdocs.annotation.models.Reply-) | Risposta genitore |
| [deepClone()](#deepClone--) | Restituisce una nuova istanza con gli stessi valori |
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


ID risposta

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


ID risposta

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Creatore della risposta

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Creatore della risposta

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### getComment() {#getComment--}
```
public final String getComment()
```


Commento della risposta

**Returns:**
java.lang.String -
### setComment(String value) {#setComment-java.lang.String-}
```
public final void setComment(String value)
```


Commento della risposta

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getRepliedOn() {#getRepliedOn--}
```
public final Date getRepliedOn()
```


Data di creazione della risposta

**Returns:**
java.util.Date -
### setRepliedOn(Date value) {#setRepliedOn-java.util.Date-}
```
public final void setRepliedOn(Date value)
```


Data di creazione della risposta

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.util.Date |  |

### getParentReply() {#getParentReply--}
```
public final Reply getParentReply()
```


Risposta genitore

**Returns:**
[Reply](../../com.groupdocs.annotation.models/reply) - 
### setParentReply(Reply value) {#setParentReply-com.groupdocs.annotation.models.Reply-}
```
public final void setParentReply(Reply value)
```


Risposta genitore

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Reply](../../com.groupdocs.annotation.models/reply) |  |

### deepClone() {#deepClone--}
```
public final Object deepClone()
```


Restituisce una nuova istanza con gli stessi valori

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
