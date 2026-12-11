---
title: "ImageAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta le proprietà dell'annotazione immagine"
type: docs
weight: 16
url: /it/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

Rappresenta le proprietà dell'annotazione immagine

--------------------

 **Learn more** 

 *  
 *  
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | Inizializza una nuova istanza della classe [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getBox()](#getBox--) | Ottiene o imposta la posizione dell'annotazione |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Ottiene o imposta la posizione dell'annotazione |
| [getImagePath()](#getImagePath--) | Ottiene o imposta il percorso dell'immagine |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | Ottiene o imposta il percorso dell'immagine |
| [getImageData()](#getImageData--) | Ottiene o imposta i dati dell'immagine |
| [setImageData(String value)](#setImageData-java.lang.String-) | Ottiene o imposta i dati dell'immagine |
| [getImageExtension()](#getImageExtension--) | Ottiene o imposta i dati dell'immagine |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | Ottiene o imposta l'opacità dell'annotazione |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Ottiene o imposta l'opacità dell'annotazione |
| [getAngle()](#getAngle--) | Ottiene o imposta l'angolo di rotazione dell'annotazione |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Ottiene o imposta l'angolo di rotazione dell'annotazione |
| [getZIndex()](#getZIndex--) | Ottiene o imposta lo z-index. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | Ottiene o imposta il colore della penna dell'annotazione |
| [getImage()](#getImage--) | Ottiene l'oggetto immagine |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | Confronta le Image Annotations usando il metodo IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | Confronta le Image Annotations usando il metodo standard object Equals |
| [hashCode()](#hashCode--) | Restituisce l'HashCode di Image Annotation |
| [deepClone()](#deepClone--) | Restituisce una nuova istanza con gli stessi valori |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


Inizializza una nuova istanza della classe [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Ottiene o imposta la posizione dell'annotazione

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Ottiene o imposta la posizione dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


Ottiene o imposta il percorso dell'immagine

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


Ottiene o imposta il percorso dell'immagine

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


Ottiene o imposta i dati dell'immagine

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


Ottiene o imposta i dati dell'immagine

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


Ottiene o imposta i dati dell'immagine

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Ottiene o imposta l'opacità dell'annotazione

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Ottiene o imposta l'opacità dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Double |  |

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


Ottiene o imposta l'angolo di rotazione dell'annotazione

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Ottiene o imposta l'angolo di rotazione dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


Ottiene o imposta lo z-index. Il valore predefinito è 0

La proprietà **z-index** specifica l'ordine di sovrapposizione di un elemento.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


Ottiene o imposta il colore della penna dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


Ottiene l'oggetto immagine

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


Confronta le Image Annotations usando il metodo IEquatable Equals

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | L'oggetto ImageAnnotation da confrontare con l'oggetto corrente |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Confronta le Image Annotations usando il metodo standard object Equals

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| o | java.lang.Object | L'oggetto da confrontare con l'oggetto corrente |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Restituisce l'HashCode di Image Annotation

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Restituisce una nuova istanza con gli stessi valori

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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
