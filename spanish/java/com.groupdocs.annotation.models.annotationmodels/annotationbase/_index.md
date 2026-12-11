---
title: "AnnotationBase"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Clase base para todos los tipos de anotación"
type: docs
weight: 10
url: /es/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

Clase base para todos los tipos de anotación
## Constructores

| Constructor | Descripción |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## Métodos

| Método | Descripción |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | Obtiene o establece el identificador único de la anotación |
| [setId(int value)](#setId-int-) | Obtiene o establece el identificador único de la anotación |
| [getCreatedOn()](#getCreatedOn--) | Obtiene o establece la fecha de creación de la anotación |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | Obtiene o establece la fecha de creación de la anotación |
| [getMessage()](#getMessage--) | Obtiene o establece el mensaje de la anotación |
| [setMessage(String value)](#setMessage-java.lang.String-) | Obtiene o establece el mensaje de la anotación |
| [getPageNumber()](#getPageNumber--) | Obtiene o establece el número de página a anotar |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | Obtiene o establece el número de página a anotar |
| [getReplies()](#getReplies--) | Representa la colección de respuestas de anotación |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | Representa la colección de respuestas de anotación |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | Estado del texto antes de la anotación |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | Estado del texto antes de la anotación |
| [getType()](#getType--) | Obtiene o establece el tipo de anotación |
| [setType(int value)](#setType-int-) | Obtiene o establece el tipo de anotación |
| [getUser()](#getUser--) | Obtiene o establece el creador de la anotación |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Obtiene o establece el creador de la anotación |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Compara anotaciones base usando el método Equals de IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Compara anotaciones base usando el método estándar object Equals |
| [hashCode()](#hashCode--) | Devuelve HashCode de las propiedades Message, PageNumber y Type de AnnotationBase |
| [deepClone()](#deepClone--) | Devuelve una nueva instancia con los mismos valores |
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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| contador | int |  |

### getId() {#getId--}
```
public final int getId()
```


Obtiene o establece el identificador único de la anotación

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Obtiene o establece el identificador único de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


Obtiene o establece la fecha de creación de la anotación

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


Obtiene o establece la fecha de creación de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


Obtiene o establece el mensaje de la anotación

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


Obtiene o establece el mensaje de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


Obtiene o establece el número de página a anotar

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


Obtiene o establece el número de página a anotar

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


Representa la colección de respuestas de anotación

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


Representa la colección de respuestas de anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


Estado del texto antes de la anotación

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


Estado del texto antes de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


Obtiene o establece el tipo de anotación

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


Obtiene o establece el tipo de anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Obtiene o establece el creador de la anotación

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Obtiene o establece el creador de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


Compara anotaciones base usando el método Equals de IEquatable

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | El objeto AnnotationBase para comparar con el objeto actual |

**Returns:**
booleano -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Compara anotaciones base usando el método estándar object Equals

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj | java.lang.Object | El objeto para comparar con el objeto actual |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Devuelve HashCode de las propiedades Message, PageNumber y Type de AnnotationBase

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Devuelve una nueva instancia con los mismos valores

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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
