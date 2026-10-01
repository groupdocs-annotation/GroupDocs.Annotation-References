---
title: "AnnotationBase"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Базовый класс для всех типов аннотаций"
type: docs
weight: 10
url: /ru/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

Базовый класс для всех типов аннотаций
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | Получает или задает уникальный идентификатор аннотации |
| [setId(int value)](#setId-int-) | Получает или задает уникальный идентификатор аннотации |
| [getCreatedOn()](#getCreatedOn--) | Получает или задает дату создания аннотации |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | Получает или задает дату создания аннотации |
| [getMessage()](#getMessage--) | Получает или задает сообщение аннотации |
| [setMessage(String value)](#setMessage-java.lang.String-) | Получает или задает сообщение аннотации |
| [getPageNumber()](#getPageNumber--) | Получает или задает номер страницы для аннотирования |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | Получает или задает номер страницы для аннотирования |
| [getReplies()](#getReplies--) | Представляет коллекцию ответов аннотации |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | Представляет коллекцию ответов аннотации |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | Состояние текста до аннотирования |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | Состояние текста до аннотирования |
| [getType()](#getType--) | Получает или задает тип аннотации |
| [setType(int value)](#setType-int-) | Получает или задает тип аннотации |
| [getUser()](#getUser--) | Получает или задает создателя аннотации |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Получает или задает создателя аннотации |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Сравнивает базовые аннотации, используя метод IEquatable Equals |
| [equals(Object obj)](#equals-java.lang.Object-) | Сравнивает базовые аннотации, используя стандартный метод object Equals |
| [hashCode()](#hashCode--) | Возвращает HashCode свойств Message, PageNumber и Type класса AnnotationBase |
| [deepClone()](#deepClone--) | Возвращает новый экземпляр с теми же значениями |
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
| Параметр | Тип | Описание |
| --- | --- | --- |
| счётчик | int |  |

### getId() {#getId--}
```
public final int getId()
```


Получает или задает уникальный идентификатор аннотации

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Получает или задает уникальный идентификатор аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


Получает или задает дату создания аннотации

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


Получает или задает дату создания аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


Получает или задает сообщение аннотации

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


Получает или задает сообщение аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


Получает или задает номер страницы для аннотирования

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


Получает или задает номер страницы для аннотирования

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


Представляет коллекцию ответов аннотации

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


Представляет коллекцию ответов аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


Состояние текста до аннотирования

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


Состояние текста до аннотирования

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


Получает или задает тип аннотации

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


Получает или задает тип аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Получает или задает создателя аннотации

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Получает или задает создателя аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


Сравнивает базовые аннотации, используя метод IEquatable Equals

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Объект AnnotationBase для сравнения с текущим объектом |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Сравнивает базовые аннотации, используя стандартный метод object Equals

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object | Объект для сравнения с текущим объектом |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Возвращает HashCode свойств Message, PageNumber и Type класса AnnotationBase

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Возвращает новый экземпляр с теми же значениями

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
| Параметр | Тип | Описание |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
