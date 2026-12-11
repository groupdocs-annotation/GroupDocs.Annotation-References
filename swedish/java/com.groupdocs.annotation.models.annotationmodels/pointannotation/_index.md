---
title: "PointAnnotation"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar egenskaper för punktannotering"
type: docs
weight: 18
url: /sv/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

Representerar egenskaper för punktannotering
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | Initierar en ny instans av klassen [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation). |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getBox()](#getBox--) | Hämtar eller anger annoteringsposition |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Hämtar eller anger annoteringsposition |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | Jämför punktannoteringar med IEquatable Equals-metoden |
| [equals(Object o)](#equals-java.lang.Object-) | Jämför punktannoteringar med standardobjektets Equals-metod |
| [hashCode()](#hashCode--) | Returnerar hashkod för punktannotering |
| [deepClone()](#deepClone--) | Returnerar en ny instans med samma värden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


Initierar en ny instans av klassen [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Hämtar eller anger annoteringsposition

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Hämtar eller anger annoteringsposition

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


Jämför punktannoteringar med IEquatable Equals-metoden

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | PointAnnotation-objektet att jämföra med det aktuella objektet |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Jämför punktannoteringar med standardobjektets Equals-metod

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| o | java.lang.Object | Objektet att jämföra med det aktuella objektet |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Returnerar hashkod för punktannotering

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Returnerar en ny instans med samma värden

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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
