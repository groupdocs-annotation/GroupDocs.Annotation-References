---
title: "LinkAnnotation"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt Eigenschaften der Linkannotation dar"
type: docs
weight: 17
url: /de/java/com.groupdocs.annotation.models.annotationmodels/linkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ILinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation)
```
public class LinkAnnotation extends AnnotationBase implements ILinkAnnotation
```

Stellt Eigenschaften der Linkannotation dar
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [LinkAnnotation()](#LinkAnnotation--) | Initialisiert eine neue Instanz der Klasse [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation). |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getFontColor()](#getFontColor--) | Liest oder setzt die Schriftfarbe des Anmerkungstextes |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Liest oder setzt die Schriftfarbe des Anmerkungstextes |
| [getBackgroundColor()](#getBackgroundColor--) | Liest oder setzt die Schriftfarbe des Anmerkungstextes |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | Liest oder setzt die Schriftfarbe des Anmerkungstextes |
| [getOpacity()](#getOpacity--) | Liest oder setzt die Deckkraft der Anmerkung |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Liest oder setzt die Deckkraft der Anmerkung |
| [getPoints()](#getPoints--) | Koordinaten |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Koordinaten |
| [getUrl()](#getUrl--) | Liest oder setzt die URL des Anmerkungslinks |
| [setUrl(String value)](#setUrl-java.lang.String-) | Liest oder setzt die URL des Anmerkungslinks |
| [equals(LinkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-) | Vergleicht Link-Annotationen mit der IEquatable Equals-Methode |
| [equals(Object o)](#equals-java.lang.Object-) | Vergleicht Link-Annotationen mit der standardmäßigen Objekt-Equals-Methode |
| [hashCode()](#hashCode--) | Gibt den HashCode der Link-Annotation zurück |
| [deepClone()](#deepClone--) | Gibt eine neue Instanz mit denselben Werten zurück |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### LinkAnnotation() {#LinkAnnotation--}
```
public LinkAnnotation()
```


Initialisiert eine neue Instanz der Klasse [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation).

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

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


Liest oder setzt die Schriftfarbe des Anmerkungstextes

**Returns:**
java.lang.Integer -
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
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


Koordinaten

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Koordinaten

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.util.List<com.groupdocs.annotation.models.Point> |  |

### getUrl() {#getUrl--}
```
public final String getUrl()
```


Liest oder setzt die URL des Anmerkungslinks

**Returns:**
java.lang.String -
### setUrl(String value) {#setUrl-java.lang.String-}
```
public final void setUrl(String value)
```


Liest oder setzt die URL des Anmerkungslinks

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### equals(LinkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-}
```
public final boolean equals(LinkAnnotation other)
```


Vergleicht Link-Annotationen mit der IEquatable Equals-Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| other | [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation) | Das LinkAnnotation-Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Vergleicht Link-Annotationen mit der standardmäßigen Objekt-Equals-Methode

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


Gibt den HashCode der Link-Annotation zurück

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
