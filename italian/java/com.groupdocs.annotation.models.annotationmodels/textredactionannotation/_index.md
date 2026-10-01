---
title: "TextRedactionAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta le proprietà dell'annotazione di redazione del testo"
type: docs
weight: 26
url: /it/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

Rappresenta le proprietà dell'annotazione di redazione del testo
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | Inizializza una nuova istanza della classe [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getFontColor()](#getFontColor--) | Ottiene o imposta il colore del carattere del testo dell'annotazione |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Ottiene o imposta il colore del carattere del testo dell'annotazione |
| [getPoints()](#getPoints--) | Ottiene o imposta la collezione di punti che descrivono i rettangoli con testo |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Ottiene o imposta la collezione di punti che descrivono i rettangoli con testo |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | Confronta le Annotazioni di Redazione Testo usando il metodo Equals di IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Confronta le Annotazioni di Redazione Testo usando il metodo standard Equals dell'oggetto |
| [hashCode()](#hashCode--) | Restituisce l'hash code dell'Annotazione di Redazione Testo |
| [deepClone()](#deepClone--) | Restituisce una nuova istanza con gli stessi valori |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


Inizializza una nuova istanza della classe [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation).

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


Ottiene o imposta il colore del carattere del testo dell'annotazione

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


Ottiene o imposta il colore del carattere del testo dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Integer |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


Ottiene o imposta la collezione di punti che descrivono i rettangoli con testo

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Ottiene o imposta la collezione di punti che descrivono i rettangoli con testo

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.util.List<com.groupdocs.annotation.models.Point> |  |

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


Confronta le Annotazioni di Redazione Testo usando il metodo Equals di IEquatable

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | L'oggetto TextRedactionAnnotation da confrontare con l'oggetto corrente |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Confronta le Annotazioni di Redazione Testo usando il metodo standard Equals dell'oggetto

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


Restituisce l'hash code dell'Annotazione di Redazione Testo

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
