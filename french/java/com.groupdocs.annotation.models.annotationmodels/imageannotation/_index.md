---
title: "ImageAnnotation"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente les propriétés d'annotation d'image"
type: docs
weight: 16
url: /fr/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

Représente les propriétés d'annotation d'image

--------------------

 **Learn more** 

 *  
 *  
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | Initialise une nouvelle instance de [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) classe. |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getBox()](#getBox--) | Obtient ou définit la position de l'annotation |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Obtient ou définit la position de l'annotation |
| [getImagePath()](#getImagePath--) | Obtient ou définit le chemin de l'image |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | Obtient ou définit le chemin de l'image |
| [getImageData()](#getImageData--) | Obtient ou définit les données de l'image |
| [setImageData(String value)](#setImageData-java.lang.String-) | Obtient ou définit les données de l'image |
| [getImageExtension()](#getImageExtension--) | Obtient ou définit les données de l'image |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | Obtient ou définit l'opacité de l'annotation |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Obtient ou définit l'opacité de l'annotation |
| [getAngle()](#getAngle--) | Obtient ou définit l'angle de rotation de l'annotation |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Obtient ou définit l'angle de rotation de l'annotation |
| [getZIndex()](#getZIndex--) | Obtient ou définit le z-index. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | Obtient ou définit la couleur du stylo de l'annotation |
| [getImage()](#getImage--) | Obtient l'objet image |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | Compare les annotations d'image en utilisant la méthode Equals de IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Compare les annotations d'image en utilisant la méthode Equals de l'objet standard |
| [hashCode()](#hashCode--) | Renvoie le code de hachage de l'annotation d'image |
| [deepClone()](#deepClone--) | Renvoie une nouvelle instance avec les mêmes valeurs |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


Initialise une nouvelle instance de [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) classe.

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Obtient ou définit la position de l'annotation

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Obtient ou définit la position de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


Obtient ou définit le chemin de l'image

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


Obtient ou définit le chemin de l'image

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


Obtient ou définit les données de l'image

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


Obtient ou définit les données de l'image

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


Obtient ou définit les données de l'image

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Obtient ou définit l'opacité de l'annotation

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Obtient ou définit l'opacité de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Double |  |

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


Obtient ou définit l'angle de rotation de l'annotation

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Obtient ou définit l'angle de rotation de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


Obtient ou définit le z-index. La valeur par défaut est 0

La propriété **z-index** spécifie l'ordre d'empilement d'un élément.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


Obtient ou définit la couleur du stylo de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


Obtient l'objet image

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


Compare les annotations d'image en utilisant la méthode Equals de IEquatable

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | L'objet ImageAnnotation à comparer avec l'objet actuel |

**Returns:**
booléen -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Compare les annotations d'image en utilisant la méthode Equals de l'objet standard

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| o | java.lang.Object | L'objet à comparer avec l'objet actuel |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Renvoie le code de hachage de l'annotation d'image

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Renvoie une nouvelle instance avec les mêmes valeurs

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
| Paramètre | Type | Description |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
