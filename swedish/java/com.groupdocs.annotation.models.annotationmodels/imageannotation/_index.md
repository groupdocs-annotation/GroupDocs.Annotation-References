---
title: "ImageAnnotation"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar egenskaper för bildannotering"
type: docs
weight: 16
url: /sv/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

Representerar egenskaper för bildannotering

--------------------

 **Learn more** 

 *  
 *  
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | Initierar en ny instans av [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) klass. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getBox()](#getBox--) | Hämtar eller anger annoteringsposition |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Hämtar eller anger annoteringsposition |
| [getImagePath()](#getImagePath--) | Hämtar eller anger bildsökväg |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | Hämtar eller anger bildsökväg |
| [getImageData()](#getImageData--) | Hämtar eller anger bilddata |
| [setImageData(String value)](#setImageData-java.lang.String-) | Hämtar eller anger bilddata |
| [getImageExtension()](#getImageExtension--) | Hämtar eller anger bilddata |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | Hämtar eller anger annoteringsopacitet |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Hämtar eller anger annoteringsopacitet |
| [getAngle()](#getAngle--) | Hämtar eller anger rotationsvinkel för annotationen |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Hämtar eller anger rotationsvinkel för annotationen |
| [getZIndex()](#getZIndex--) | Hämtar eller anger z-index. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | Hämtar eller anger färg på annoteringspenna |
| [getImage()](#getImage--) | Hämtar bildobjekt |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | Jämför Image Annotations med IEquatable Equals-metoden |
| [equals(Object o)](#equals-java.lang.Object-) | Jämför Image Annotations med standardobjektets Equals-metod |
| [hashCode()](#hashCode--) | Returnerar HashCode för Image Annotation |
| [deepClone()](#deepClone--) | Returnerar en ny instans med samma värden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


Initierar en ny instans av [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) klass.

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

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


Hämtar eller anger bildsökväg

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


Hämtar eller anger bildsökväg

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


Hämtar eller anger bilddata

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


Hämtar eller anger bilddata

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


Hämtar eller anger bilddata

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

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

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


Hämtar eller anger rotationsvinkel för annotationen

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Hämtar eller anger rotationsvinkel för annotationen

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


Hämtar eller anger z-index. Standardvärdet är 0

Egenskapen **z-index** anger staplingsordningen för ett element.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


Hämtar eller anger färg på annoteringspenna

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


Hämtar bildobjekt

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


Jämför Image Annotations med IEquatable Equals-metoden

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | ImageAnnotation-objektet att jämföra med det aktuella objektet |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Jämför Image Annotations med standardobjektets Equals-metod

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


Returnerar HashCode för Image Annotation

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
