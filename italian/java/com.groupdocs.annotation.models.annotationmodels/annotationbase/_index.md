---
title: "AnnotationBase"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Classe base per tutti i tipi di annotazione"
type: docs
weight: 10
url: /it/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

Classe base per tutti i tipi di annotazione
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | Ottiene o imposta l'identificatore univoco dell'annotazione |
| [setId(int value)](#setId-int-) | Ottiene o imposta l'identificatore univoco dell'annotazione |
| [getCreatedOn()](#getCreatedOn--) | Ottiene o imposta la data di creazione dell'annotazione |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | Ottiene o imposta la data di creazione dell'annotazione |
| [getMessage()](#getMessage--) | Ottiene o imposta il messaggio dell'annotazione |
| [setMessage(String value)](#setMessage-java.lang.String-) | Ottiene o imposta il messaggio dell'annotazione |
| [getPageNumber()](#getPageNumber--) | Ottiene o imposta il numero di pagina da annotare |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | Ottiene o imposta il numero di pagina da annotare |
| [getReplies()](#getReplies--) | Rappresenta la raccolta delle risposte all'annotazione |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | Rappresenta la raccolta delle risposte all'annotazione |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | Stato del testo prima dell'annotazione |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | Stato del testo prima dell'annotazione |
| [getType()](#getType--) | Ottiene o imposta il tipo di annotazione |
| [setType(int value)](#setType-int-) | Ottiene o imposta il tipo di annotazione |
| [getUser()](#getUser--) | Ottiene o imposta il creatore dell'annotazione |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Ottiene o imposta il creatore dell'annotazione |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Confronta le annotazioni di base usando il metodo Equals di IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Confronta le annotazioni Base usando il metodo standard Equals dell'oggetto |
| [hashCode()](#hashCode--) | Restituisce l'HashCode delle proprietà Message, PageNumber e Type di AnnotationBase |
| [deepClone()](#deepClone--) | Restituisce una nuova istanza con gli stessi valori |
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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| contatore | int |  |

### getId() {#getId--}
```
public final int getId()
```


Ottiene o imposta l'identificatore univoco dell'annotazione

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Ottiene o imposta l'identificatore univoco dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


Ottiene o imposta la data di creazione dell'annotazione

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


Ottiene o imposta la data di creazione dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


Ottiene o imposta il messaggio dell'annotazione

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


Ottiene o imposta il messaggio dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


Ottiene o imposta il numero di pagina da annotare

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


Ottiene o imposta il numero di pagina da annotare

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


Rappresenta la raccolta delle risposte all'annotazione

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


Rappresenta la raccolta delle risposte all'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


Stato del testo prima dell'annotazione

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


Stato del testo prima dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


Ottiene o imposta il tipo di annotazione

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


Ottiene o imposta il tipo di annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Ottiene o imposta il creatore dell'annotazione

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Ottiene o imposta il creatore dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


Confronta le annotazioni di base usando il metodo Equals di IEquatable

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | L'oggetto AnnotationBase da confrontare con l'oggetto corrente |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Confronta le annotazioni Base usando il metodo standard Equals dell'oggetto

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| obj | java.lang.Object | L'oggetto da confrontare con l'oggetto corrente |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Restituisce l'HashCode delle proprietà Message, PageNumber e Type di AnnotationBase

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Restituisce una nuova istanza con gli stessi valori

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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
