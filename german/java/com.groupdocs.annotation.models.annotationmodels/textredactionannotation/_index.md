---
title: "TextRedactionAnnotation"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt Eigenschaften der Text-Redaktionsannotation dar"
type: docs
weight: 26
url: /de/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

Stellt Eigenschaften der Text-Redaktionsannotation dar
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | Initialisiert eine neue Instanz der Klasse [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation). |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getFontColor()](#getFontColor--) | Liest oder setzt die Schriftfarbe des Anmerkungstextes |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Liest oder setzt die Schriftfarbe des Anmerkungstextes |
| [getPoints()](#getPoints--) | Liest oder setzt die Sammlung von Punkten, die Rechtecke mit Text beschreiben |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Liest oder setzt die Sammlung von Punkten, die Rechtecke mit Text beschreiben |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | Vergleicht Text-Redaktions-Anmerkungen mit der IEquatable Equals-Methode |
| [equals(Object o)](#equals-java.lang.Object-) | Vergleicht Text-Redaktions-Anmerkungen mit der standardmäßigen Objekt-Equals-Methode |
| [hashCode()](#hashCode--) | Gibt den HashCode der Text-Redaktions-Anmerkung zurück |
| [deepClone()](#deepClone--) | Gibt eine neue Instanz mit denselben Werten zurück |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


Initialisiert eine neue Instanz der Klasse [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation).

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

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


Vergleicht Text-Redaktions-Anmerkungen mit der IEquatable Equals-Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | Das TextRedactionAnnotation-Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Vergleicht Text-Redaktions-Anmerkungen mit der standardmäßigen Objekt-Equals-Methode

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


Gibt den HashCode der Text-Redaktions-Anmerkung zurück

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
