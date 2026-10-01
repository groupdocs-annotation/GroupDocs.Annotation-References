---
title: "Ответ"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет ответ на аннотацию."
type: docs
weight: 14
url: /ru/java/com.groupdocs.annotation.models/reply/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable
```
public class Reply implements System.ICloneable, Cloneable
```

Представляет ответ на аннотацию.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [Reply()](#Reply--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [getId()](#getId--) | ID ответа |
| [setId(int value)](#setId-int-) | ID ответа |
| [getUser()](#getUser--) | Создатель ответа |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Создатель ответа |
| [getComment()](#getComment--) | Комментарий ответа |
| [setComment(String value)](#setComment-java.lang.String-) | Комментарий ответа |
| [getRepliedOn()](#getRepliedOn--) | Дата создания ответа |
| [setRepliedOn(Date value)](#setRepliedOn-java.util.Date-) | Дата создания ответа |
| [getParentReply()](#getParentReply--) | Ответ родителя |
| [setParentReply(Reply value)](#setParentReply-com.groupdocs.annotation.models.Reply-) | Ответ родителя |
| [deepClone()](#deepClone--) | Возвращает новый экземпляр с теми же значениями |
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


ID ответа

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


ID ответа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Создатель ответа

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Создатель ответа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### getComment() {#getComment--}
```
public final String getComment()
```


Комментарий ответа

**Returns:**
java.lang.String -
### setComment(String value) {#setComment-java.lang.String-}
```
public final void setComment(String value)
```


Комментарий ответа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### getRepliedOn() {#getRepliedOn--}
```
public final Date getRepliedOn()
```


Дата создания ответа

**Returns:**
java.util.Date -
### setRepliedOn(Date value) {#setRepliedOn-java.util.Date-}
```
public final void setRepliedOn(Date value)
```


Дата создания ответа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.util.Date |  |

### getParentReply() {#getParentReply--}
```
public final Reply getParentReply()
```


Ответ родителя

**Returns:**
[Reply](../../com.groupdocs.annotation.models/reply) - 
### setParentReply(Reply value) {#setParentReply-com.groupdocs.annotation.models.Reply-}
```
public final void setParentReply(Reply value)
```


Ответ родителя

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Reply](../../com.groupdocs.annotation.models/reply) |  |

### deepClone() {#deepClone--}
```
public final Object deepClone()
```


Возвращает новый экземпляр с теми же значениями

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
