---
title: "AnnotationBase"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Classe de base pour tous les types d'annotation"
type: docs
weight: 10
url: /fr/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

Classe de base pour tous les types d'annotation
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | Obtient ou définit l'identifiant unique de l'annotation |
| [setId(int value)](#setId-int-) | Obtient ou définit l'identifiant unique de l'annotation |
| [getCreatedOn()](#getCreatedOn--) | Obtient ou définit la date de création de l'annotation |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | Obtient ou définit la date de création de l'annotation |
| [getMessage()](#getMessage--) | Obtient ou définit le message de l'annotation |
| [setMessage(String value)](#setMessage-java.lang.String-) | Obtient ou définit le message de l'annotation |
| [getPageNumber()](#getPageNumber--) | Obtient ou définit le numéro de page à annoter |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | Obtient ou définit le numéro de page à annoter |
| [getReplies()](#getReplies--) | Représente la collection des réponses d'annotation |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | Représente la collection des réponses d'annotation |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | État du texte avant l'annotation |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | État du texte avant l'annotation |
| [getType()](#getType--) | Obtient ou définit le type d'annotation |
| [setType(int value)](#setType-int-) | Obtient ou définit le type d'annotation |
| [getUser()](#getUser--) | Obtient ou définit le créateur de l'annotation |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Obtient ou définit le créateur de l'annotation |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Compare les annotations de base en utilisant la méthode Equals de IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Compare les annotations Base en utilisant la méthode Equals standard de l'objet |
| [hashCode()](#hashCode--) | Renvoie le HashCode des propriétés Message, PageNumber et Type de AnnotationBase |
| [deepClone()](#deepClone--) | Renvoie une nouvelle instance avec les mêmes valeurs |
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
| Paramètre | Type | Description |
| --- | --- | --- |
| compteur | int |  |

### getId() {#getId--}
```
public final int getId()
```


Obtient ou définit l'identifiant unique de l'annotation

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Obtient ou définit l'identifiant unique de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


Obtient ou définit la date de création de l'annotation

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


Obtient ou définit la date de création de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


Obtient ou définit le message de l'annotation

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


Obtient ou définit le message de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


Obtient ou définit le numéro de page à annoter

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


Obtient ou définit le numéro de page à annoter

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


Représente la collection des réponses d'annotation

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


Représente la collection des réponses d'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


État du texte avant l'annotation

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


État du texte avant l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


Obtient ou définit le type d'annotation

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


Obtient ou définit le type d'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Obtient ou définit le créateur de l'annotation

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Obtient ou définit le créateur de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


Compare les annotations de base en utilisant la méthode Equals de IEquatable

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | L'objet AnnotationBase à comparer avec l'objet actuel |

**Returns:**
booléen -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Compare les annotations Base en utilisant la méthode Equals standard de l'objet

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | L'objet à comparer avec l'objet actuel |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Renvoie le HashCode des propriétés Message, PageNumber et Type de AnnotationBase

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Renvoie une nouvelle instance avec les mêmes valeurs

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
| Paramètre | Type | Description |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
