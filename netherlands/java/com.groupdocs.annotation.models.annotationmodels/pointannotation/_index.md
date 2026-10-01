---
title: "PointAnnotation"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Geeft eigenschappen van puntannotatie weer"
type: docs
weight: 18
url: /nl/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

Geeft eigenschappen van puntannotatie weer
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | Initialiseert een nieuw exemplaar van de klasse [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation). |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [getBox()](#getBox--) | Haalt de annotatiepositie op of stelt deze in |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Haalt de annotatiepositie op of stelt deze in |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | Vergelijkt puntannotaties met behulp van de IEquatable Equals‑methode |
| [equals(Object o)](#equals-java.lang.Object-) | Vergelijkt puntannotaties met behulp van de standaard object Equals‑methode |
| [hashCode()](#hashCode--) | Retourneert de hashcode van puntannotatie |
| [deepClone()](#deepClone--) | Retourneert een nieuw exemplaar met dezelfde waarden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


Initialiseert een nieuw exemplaar van de klasse [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Haalt de annotatiepositie op of stelt deze in

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Haalt de annotatiepositie op of stelt deze in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


Vergelijkt puntannotaties met behulp van de IEquatable Equals‑methode

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | Het PointAnnotation‑object om te vergelijken met het huidige object |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Vergelijkt puntannotaties met behulp van de standaard object Equals‑methode

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| o | java.lang.Object | Het object om te vergelijken met het huidige object |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Retourneert de hashcode van puntannotatie

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Retourneert een nieuw exemplaar met dezelfde waarden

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
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
