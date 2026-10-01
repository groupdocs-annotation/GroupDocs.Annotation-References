---
title: "LinkAnnotation"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar egenskaper för länkanotering"
type: docs
weight: 17
url: /sv/java/com.groupdocs.annotation.models.annotationmodels/linkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ILinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation)
```
public class LinkAnnotation extends AnnotationBase implements ILinkAnnotation
```

Representerar egenskaper för länkanotering
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [LinkAnnotation()](#LinkAnnotation--) | Initierar en ny instans av klassen [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation). |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getFontColor()](#getFontColor--) | Hämtar eller anger färg för annoteringens textfont |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Hämtar eller anger färg för annoteringens textfont |
| [getBackgroundColor()](#getBackgroundColor--) | Hämtar eller anger färg för annoteringens textfont |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | Hämtar eller anger färg för annoteringens textfont |
| [getOpacity()](#getOpacity--) | Hämtar eller anger annoteringsopacitet |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Hämtar eller anger annoteringsopacitet |
| [getPoints()](#getPoints--) | Koordinater |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Koordinater |
| [getUrl()](#getUrl--) | Hämtar eller anger annoteringslänkens URL |
| [setUrl(String value)](#setUrl-java.lang.String-) | Hämtar eller anger annoteringslänkens URL |
| [equals(LinkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-) | Jämför länkannotationer med IEquatable Equals‑metoden |
| [equals(Object o)](#equals-java.lang.Object-) | Jämför länkannotationer med standardobjektets Equals‑metod |
| [hashCode()](#hashCode--) | Returnerar HashCode för länkannotation |
| [deepClone()](#deepClone--) | Returnerar en ny instans med samma värden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### LinkAnnotation() {#LinkAnnotation--}
```
public LinkAnnotation()
```


Initierar en ny instans av klassen [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation).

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

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


Hämtar eller anger färg för annoteringens textfont

**Returns:**
java.lang.Integer -
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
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


Koordinater

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Koordinater

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.util.List<com.groupdocs.annotation.models.Point> |  |

### getUrl() {#getUrl--}
```
public final String getUrl()
```


Hämtar eller anger annoteringslänkens URL

**Returns:**
java.lang.String -
### setUrl(String value) {#setUrl-java.lang.String-}
```
public final void setUrl(String value)
```


Hämtar eller anger annoteringslänkens URL

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### equals(LinkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-}
```
public final boolean equals(LinkAnnotation other)
```


Jämför länkannotationer med IEquatable Equals‑metoden

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| other | [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation) | LinkAnnotation‑objektet att jämföra med det aktuella objektet |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Jämför länkannotationer med standardobjektets Equals‑metod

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


Returnerar HashCode för länkannotation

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
