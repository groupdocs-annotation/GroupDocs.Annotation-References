---
title: "ImageAnnotation"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt Eigenschaften der Bildannotation dar"
type: docs
weight: 16
url: /de/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

Stellt Eigenschaften der Bildannotation dar

--------------------

 **Learn more** 

 *  
 *  
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | Initialisiert eine neue Instanz der Klasse [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation). |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getBox()](#getBox--) | Liest oder setzt die Position der Anmerkung |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Liest oder setzt die Position der Anmerkung |
| [getImagePath()](#getImagePath--) | Liest oder setzt den Bildpfad |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | Liest oder setzt den Bildpfad |
| [getImageData()](#getImageData--) | Liest oder setzt die Bilddaten |
| [setImageData(String value)](#setImageData-java.lang.String-) | Liest oder setzt die Bilddaten |
| [getImageExtension()](#getImageExtension--) | Liest oder setzt die Bilddaten |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | Liest oder setzt die Deckkraft der Anmerkung |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Liest oder setzt die Deckkraft der Anmerkung |
| [getAngle()](#getAngle--) | Liest oder setzt den Rotationswinkel der Anmerkung |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Liest oder setzt den Rotationswinkel der Anmerkung |
| [getZIndex()](#getZIndex--) | Liest oder setzt den z-index. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | Liest oder setzt die Stiftfarbe der Anmerkung |
| [getImage()](#getImage--) | Liest das Bildobjekt |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | Vergleicht Bildanmerkungen mit der IEquatable Equals‑Methode |
| [equals(Object o)](#equals-java.lang.Object-) | Vergleicht Bildanmerkungen mit der standardmäßigen Object‑Equals‑Methode |
| [hashCode()](#hashCode--) | Gibt den HashCode der Bildanmerkung zurück |
| [deepClone()](#deepClone--) | Gibt eine neue Instanz mit denselben Werten zurück |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


Initialisiert eine neue Instanz der Klasse [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation).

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

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


Liest oder setzt den Bildpfad

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


Liest oder setzt den Bildpfad

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


Liest oder setzt die Bilddaten

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


Liest oder setzt die Bilddaten

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


Liest oder setzt die Bilddaten

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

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

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


Liest oder setzt den Rotationswinkel der Anmerkung

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Liest oder setzt den Rotationswinkel der Anmerkung

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


Liest oder setzt den z-index. Standardwert ist 0

Die **z-index**‑Eigenschaft gibt die Stapelreihenfolge eines Elements an.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


Liest oder setzt die Stiftfarbe der Anmerkung

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


Liest das Bildobjekt

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


Vergleicht Bildanmerkungen mit der IEquatable Equals‑Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | Das ImageAnnotation-Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Vergleicht Bildanmerkungen mit der standardmäßigen Object‑Equals‑Methode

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


Gibt den HashCode der Bildanmerkung zurück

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
