---
title: "TextRedactionAnnotation"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar egenskaper för textmaskeringsannotering"
type: docs
weight: 26
url: /sv/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

Representerar egenskaper för textmaskeringsannotering
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | Initierar en ny instans av klassen [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation). |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getFontColor()](#getFontColor--) | Hämtar eller anger färg för annoteringens textfont |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Hämtar eller anger färg för annoteringens textfont |
| [getPoints()](#getPoints--) | Hämtar eller anger en samling punkter som beskriver rektanglar med text |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Hämtar eller anger en samling punkter som beskriver rektanglar med text |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | Jämför textredigeringsannotationer med IEquatable Equals‑metoden |
| [equals(Object o)](#equals-java.lang.Object-) | Jämför textredigeringsannotationer med standardobjektets Equals‑metod |
| [hashCode()](#hashCode--) | Returnerar hashkod för textredigeringsannotation |
| [deepClone()](#deepClone--) | Returnerar en ny instans med samma värden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


Initierar en ny instans av klassen [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation).

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


Hämtar eller anger färg för annoteringens textfont

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


Hämtar eller anger färg för annoteringens textfont

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


Hämtar eller anger en samling punkter som beskriver rektanglar med text

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Hämtar eller anger en samling punkter som beskriver rektanglar med text

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.util.List<com.groupdocs.annotation.models.Point> |  |

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


Jämför textredigeringsannotationer med IEquatable Equals‑metoden

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | TextRedactionAnnotation‑objektet att jämföra med det aktuella objektet |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Jämför textredigeringsannotationer med standardobjektets Equals‑metod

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


Returnerar hashkod för textredigeringsannotation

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
