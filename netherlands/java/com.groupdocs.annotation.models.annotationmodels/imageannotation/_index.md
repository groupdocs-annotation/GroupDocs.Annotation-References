---
title: "ImageAnnotation"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Geeft eigenschappen van afbeeldingannotatie weer"
type: docs
weight: 16
url: /nl/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

Geeft eigenschappen van afbeeldingannotatie weer

--------------------

 **Learn more** 

 *  
 *  
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | Initialiseert een nieuw exemplaar van [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) klasse. |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [getBox()](#getBox--) | Haalt de annotatiepositie op of stelt deze in |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Haalt de annotatiepositie op of stelt deze in |
| [getImagePath()](#getImagePath--) | Haalt op of stelt het afbeeldingspad in |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | Haalt op of stelt het afbeeldingspad in |
| [getImageData()](#getImageData--) | Haalt op of stelt de afbeeldingsgegevens in |
| [setImageData(String value)](#setImageData-java.lang.String-) | Haalt op of stelt de afbeeldingsgegevens in |
| [getImageExtension()](#getImageExtension--) | Haalt op of stelt de afbeeldingsgegevens in |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | Haalt de doorzichtigheid van de annotatie op of stelt deze in |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Haalt de doorzichtigheid van de annotatie op of stelt deze in |
| [getAngle()](#getAngle--) | Haalt op of stelt de rotatiehoek van de annotatie in |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Haalt op of stelt de rotatiehoek van de annotatie in |
| [getZIndex()](#getZIndex--) | Haalt op of stelt de z-index in. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | Haalt de penkleur van de annotatie op of stelt deze in |
| [getImage()](#getImage--) | Haalt het afbeeldingobject op |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | Vergelijkt Image Annotations met behulp van de IEquatable Equals-methode |
| [equals(Object o)](#equals-java.lang.Object-) | Vergelijkt Image Annotations met behulp van de standaard object Equals-methode |
| [hashCode()](#hashCode--) | Retourneert de HashCode van Image Annotation |
| [deepClone()](#deepClone--) | Retourneert een nieuw exemplaar met dezelfde waarden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


Initialiseert een nieuw exemplaar van [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) klasse.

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

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


Haalt op of stelt het afbeeldingspad in

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


Haalt op of stelt het afbeeldingspad in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


Haalt op of stelt de afbeeldingsgegevens in

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


Haalt op of stelt de afbeeldingsgegevens in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


Haalt op of stelt de afbeeldingsgegevens in

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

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

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


Haalt op of stelt de rotatiehoek van de annotatie in

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Haalt op of stelt de rotatiehoek van de annotatie in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


Haalt op of stelt de z-index in. Standaardwaarde is 0

De **z-index** eigenschap specificeert de stapelvolgorde van een element.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


Haalt de penkleur van de annotatie op of stelt deze in

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


Haalt het afbeeldingobject op

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


Vergelijkt Image Annotations met behulp van de IEquatable Equals-methode

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | Het ImageAnnotation-object om te vergelijken met het huidige object |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Vergelijkt Image Annotations met behulp van de standaard object Equals-methode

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


Retourneert de HashCode van Image Annotation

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
