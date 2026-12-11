---
title: "HighlightAnnotation"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar egenskaper för markeringsannotering"
type: docs
weight: 15
url: /sv/java/com.groupdocs.annotation.models.annotationmodels/highlightannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IHighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ihighlightannotation)
```
public class HighlightAnnotation extends AnnotationBase implements IHighlightAnnotation
```

Representerar egenskaper för markeringsannotering
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [HighlightAnnotation()](#HighlightAnnotation--) | Initierar en ny instans av [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) klass. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getBackgroundColor()](#getBackgroundColor--) | Hämtar eller anger annoteringens bakgrundsfärg |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | Hämtar eller anger annoteringens bakgrundsfärg |
| [getFontColor()](#getFontColor--) | Hämtar eller anger färg för annoteringens textfont |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Hämtar eller anger färg för annoteringens textfont |
| [getOpacity()](#getOpacity--) | Hämtar eller anger annoteringsopacitet |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Hämtar eller anger annoteringsopacitet |
| [getPoints()](#getPoints--) | Hämtar eller anger en samling punkter som beskriver rektanglar med text |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Hämtar eller anger en samling punkter som beskriver rektanglar med text |
| [equals(HighlightAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.HighlightAnnotation-) | Jämför Highlight Annotations med IEquatable Equals-metoden |
| [equals(Object obj)](#equals-java.lang.Object-) | Jämför Highlight Annotations med standardobjektets Equals-metod |
| [hashCode()](#hashCode--) | Returnerar hashkod för Highlight Annotation |
| [deepClone()](#deepClone--) | Returnerar en ny instans med samma värden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### HighlightAnnotation() {#HighlightAnnotation--}
```
public HighlightAnnotation()
```


Initierar en ny instans av [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) klass.

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


Hämtar eller anger annoteringens bakgrundsfärg

**Returns:**
java.lang.Integer
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
```


Hämtar eller anger annoteringens bakgrundsfärg

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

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

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Hämtar eller anger annoteringsopacitet

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Hämtar eller anger annoteringsopacitet

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Double |  |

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

### equals(HighlightAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.HighlightAnnotation-}
```
public final boolean equals(HighlightAnnotation other)
```


Jämför Highlight Annotations med IEquatable Equals-metoden

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| other | [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) | HighlightAnnotation-objektet att jämföra med det aktuella objektet |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Jämför Highlight Annotations med standardobjektets Equals-metod

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | java.lang.Object | Objektet att jämföra med det aktuella objektet |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Returnerar hashkod för Highlight Annotation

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
