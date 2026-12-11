---
title: "HighlightAnnotation"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt Eigenschaften der Hervorhebungsannotation dar"
type: docs
weight: 15
url: /de/java/com.groupdocs.annotation.models.annotationmodels/highlightannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IHighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ihighlightannotation)
```
public class HighlightAnnotation extends AnnotationBase implements IHighlightAnnotation
```

Stellt Eigenschaften der Hervorhebungsannotation dar
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [HighlightAnnotation()](#HighlightAnnotation--) | Initialisiert eine neue Instanz der Klasse [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation). |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getBackgroundColor()](#getBackgroundColor--) | Liest oder setzt die Hintergrundfarbe der Anmerkung |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | Liest oder setzt die Hintergrundfarbe der Anmerkung |
| [getFontColor()](#getFontColor--) | Liest oder setzt die Schriftfarbe des Anmerkungstextes |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Liest oder setzt die Schriftfarbe des Anmerkungstextes |
| [getOpacity()](#getOpacity--) | Liest oder setzt die Deckkraft der Anmerkung |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Liest oder setzt die Deckkraft der Anmerkung |
| [getPoints()](#getPoints--) | Liest oder setzt die Sammlung von Punkten, die Rechtecke mit Text beschreiben |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Liest oder setzt die Sammlung von Punkten, die Rechtecke mit Text beschreiben |
| [equals(HighlightAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.HighlightAnnotation-) | Vergleicht Highlight-Anmerkungen mit der IEquatable Equals‑Methode |
| [equals(Object obj)](#equals-java.lang.Object-) | Vergleicht Highlight-Anmerkungen mit der standardmäßigen Object‑Equals‑Methode |
| [hashCode()](#hashCode--) | Gibt den HashCode der Highlight-Annotation zurück |
| [deepClone()](#deepClone--) | Gibt eine neue Instanz mit denselben Werten zurück |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### HighlightAnnotation() {#HighlightAnnotation--}
```
public HighlightAnnotation()
```


Initialisiert eine neue Instanz der Klasse [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation).

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


Liest oder setzt die Hintergrundfarbe der Anmerkung

**Returns:**
java.lang.Integer
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
```


Liest oder setzt die Hintergrundfarbe der Anmerkung

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Integer |  |

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


Liest oder setzt die Schriftfarbe des Anmerkungstextes

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


Liest oder setzt die Schriftfarbe des Anmerkungstextes

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Integer |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Liest oder setzt die Deckkraft der Anmerkung

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Liest oder setzt die Deckkraft der Anmerkung

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Double |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


Liest oder setzt die Sammlung von Punkten, die Rechtecke mit Text beschreiben

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Liest oder setzt die Sammlung von Punkten, die Rechtecke mit Text beschreiben

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.util.List<com.groupdocs.annotation.models.Point> |  |

### equals(HighlightAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.HighlightAnnotation-}
```
public final boolean equals(HighlightAnnotation other)
```


Vergleicht Highlight-Anmerkungen mit der IEquatable Equals‑Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| other | [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) | Das HighlightAnnotation-Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Vergleicht Highlight-Anmerkungen mit der standardmäßigen Object‑Equals‑Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | java.lang.Object | Das Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Gibt den HashCode der Highlight-Annotation zurück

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
