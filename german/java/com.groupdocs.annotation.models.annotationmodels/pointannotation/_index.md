---
title: "PointAnnotation"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt Eigenschaften der Punktannotation dar"
type: docs
weight: 18
url: /de/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

Stellt Eigenschaften der Punktannotation dar
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | Initialisiert eine neue Instanz der Klasse [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation). |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getBox()](#getBox--) | Liest oder setzt die Position der Anmerkung |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Liest oder setzt die Position der Anmerkung |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | Vergleicht Punkt-Anmerkungen mit der IEquatable Equals-Methode |
| [equals(Object o)](#equals-java.lang.Object-) | Vergleicht Punkt-Anmerkungen mit der standardmäßigen Objekt-Equals-Methode |
| [hashCode()](#hashCode--) | Gibt den HashCode der Punkt-Anmerkung zurück |
| [deepClone()](#deepClone--) | Gibt eine neue Instanz mit denselben Werten zurück |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


Initialisiert eine neue Instanz der Klasse [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Liest oder setzt die Position der Anmerkung

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Liest oder setzt die Position der Anmerkung

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


Vergleicht Punkt-Anmerkungen mit der IEquatable Equals-Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | Das PointAnnotation-Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Vergleicht Punkt-Anmerkungen mit der standardmäßigen Objekt-Equals-Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| o | java.lang.Object | Das Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Gibt den HashCode der Punkt-Anmerkung zurück

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Gibt eine neue Instanz mit denselben Werten zurück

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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
