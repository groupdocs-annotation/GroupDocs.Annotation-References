---
title: "LinkAnnotation"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Geeft eigenschappen van linkannotatie weer"
type: docs
weight: 17
url: /nl/java/com.groupdocs.annotation.models.annotationmodels/linkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ILinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation)
```
public class LinkAnnotation extends AnnotationBase implements ILinkAnnotation
```

Geeft eigenschappen van linkannotatie weer
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [LinkAnnotation()](#LinkAnnotation--) | Initialiseert een nieuw exemplaar van de klasse [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation). |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [getFontColor()](#getFontColor--) | Haalt op of stelt de letterkleur van de annotatietekst in |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Haalt op of stelt de letterkleur van de annotatietekst in |
| [getBackgroundColor()](#getBackgroundColor--) | Haalt op of stelt de letterkleur van de annotatietekst in |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | Haalt op of stelt de letterkleur van de annotatietekst in |
| [getOpacity()](#getOpacity--) | Haalt de doorzichtigheid van de annotatie op of stelt deze in |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Haalt de doorzichtigheid van de annotatie op of stelt deze in |
| [getPoints()](#getPoints--) | Coördinaten |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Coördinaten |
| [getUrl()](#getUrl--) | Haalt op of stelt de annotatielink url in |
| [setUrl(String value)](#setUrl-java.lang.String-) | Haalt op of stelt de annotatielink url in |
| [equals(LinkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-) | Vergelijkt Linkannotaties met behulp van de IEquatable Equals-methode |
| [equals(Object o)](#equals-java.lang.Object-) | Vergelijkt Linkannotaties met behulp van de standaard object Equals-methode |
| [hashCode()](#hashCode--) | Retourneert de hashcode van de Linkannotatie |
| [deepClone()](#deepClone--) | Retourneert een nieuw exemplaar met dezelfde waarden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### LinkAnnotation() {#LinkAnnotation--}
```
public LinkAnnotation()
```


Initialiseert een nieuw exemplaar van de klasse [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation).

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


Haalt op of stelt de letterkleur van de annotatietekst in

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


Haalt op of stelt de letterkleur van de annotatietekst in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.Integer |  |

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


Haalt op of stelt de letterkleur van de annotatietekst in

**Returns:**
java.lang.Integer -
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
```


Haalt op of stelt de letterkleur van de annotatietekst in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.Integer |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Haalt de doorzichtigheid van de annotatie op of stelt deze in

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Haalt de doorzichtigheid van de annotatie op of stelt deze in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.Double |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


Coördinaten

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Coördinaten

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.util.List<com.groupdocs.annotation.models.Point> |  |

### getUrl() {#getUrl--}
```
public final String getUrl()
```


Haalt op of stelt de annotatielink url in

**Returns:**
java.lang.String -
### setUrl(String value) {#setUrl-java.lang.String-}
```
public final void setUrl(String value)
```


Haalt op of stelt de annotatielink url in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### equals(LinkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-}
```
public final boolean equals(LinkAnnotation other)
```


Vergelijkt Linkannotaties met behulp van de IEquatable Equals-methode

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| other | [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation) | Het LinkAnnotation-object om te vergelijken met het huidige object |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Vergelijkt Linkannotaties met behulp van de standaard object Equals-methode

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


Retourneert de hashcode van de Linkannotatie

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
