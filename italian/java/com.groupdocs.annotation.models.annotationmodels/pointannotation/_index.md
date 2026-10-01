---
title: "PointAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta le proprietà dell'annotazione punto"
type: docs
weight: 18
url: /it/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

Rappresenta le proprietà dell'annotazione punto
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | Inizializza una nuova istanza della classe [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getBox()](#getBox--) | Ottiene o imposta la posizione dell'annotazione |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Ottiene o imposta la posizione dell'annotazione |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | Confronta le annotazioni Point usando il metodo Equals di IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Confronta le annotazioni Point usando il metodo Equals standard dell'oggetto |
| [hashCode()](#hashCode--) | Restituisce l'hash code dell'annotazione Point |
| [deepClone()](#deepClone--) | Restituisce una nuova istanza con gli stessi valori |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


Inizializza una nuova istanza della classe [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Ottiene o imposta la posizione dell'annotazione

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Ottiene o imposta la posizione dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


Confronta le annotazioni Point usando il metodo Equals di IEquatable

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | L'oggetto PointAnnotation da confrontare con l'oggetto corrente |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Confronta le annotazioni Point usando il metodo Equals standard dell'oggetto

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| o | java.lang.Object | L'oggetto da confrontare con l'oggetto corrente |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Restituisce l'hash code dell'annotazione Point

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
