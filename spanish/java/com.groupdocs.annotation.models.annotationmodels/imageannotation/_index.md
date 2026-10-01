---
title: "ImageAnnotation"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa las propiedades de anotación de imagen"
type: docs
weight: 16
url: /es/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

Representa las propiedades de anotación de imagen

--------------------

 **Learn more** 

 *  
 *  
## Constructores

| Constructor | Descripción |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | Inicializa una nueva instancia de la clase [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation). |
## Métodos

| Método | Descripción |
| --- | --- |
| [getBox()](#getBox--) | Obtiene o establece la posición de la anotación |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Obtiene o establece la posición de la anotación |
| [getImagePath()](#getImagePath--) | Obtiene o establece la ruta de la imagen |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | Obtiene o establece la ruta de la imagen |
| [getImageData()](#getImageData--) | Obtiene o establece los datos de la imagen |
| [setImageData(String value)](#setImageData-java.lang.String-) | Obtiene o establece los datos de la imagen |
| [getImageExtension()](#getImageExtension--) | Obtiene o establece los datos de la imagen |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | Obtiene o establece la opacidad de la anotación |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Obtiene o establece la opacidad de la anotación |
| [getAngle()](#getAngle--) | Obtiene o establece el ángulo de rotación de la anotación |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Obtiene o establece el ángulo de rotación de la anotación |
| [getZIndex()](#getZIndex--) | Obtiene o establece el z-index. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | Obtiene o establece el color del lápiz de la anotación |
| [getImage()](#getImage--) | Obtiene el objeto de imagen |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | Compara anotaciones de imagen usando el método Equals de IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Compara anotaciones de imagen usando el método Equals estándar del objeto |
| [hashCode()](#hashCode--) | Devuelve el HashCode de la anotación de imagen |
| [deepClone()](#deepClone--) | Devuelve una nueva instancia con los mismos valores |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


Inicializa una nueva instancia de la clase [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Obtiene o establece la posición de la anotación

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Obtiene o establece la posición de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


Obtiene o establece la ruta de la imagen

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


Obtiene o establece la ruta de la imagen

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


Obtiene o establece los datos de la imagen

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


Obtiene o establece los datos de la imagen

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


Obtiene o establece los datos de la imagen

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Obtiene o establece la opacidad de la anotación

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Obtiene o establece la opacidad de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Double |  |

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


Obtiene o establece el ángulo de rotación de la anotación

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Obtiene o establece el ángulo de rotación de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


Obtiene o establece el z-index. El valor predeterminado es 0

La propiedad **z-index** especifica el orden de apilamiento de un elemento.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


Obtiene o establece el color del lápiz de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


Obtiene el objeto de imagen

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


Compara anotaciones de imagen usando el método Equals de IEquatable

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | El objeto ImageAnnotation para comparar con el objeto actual |

**Returns:**
booleano -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Compara anotaciones de imagen usando el método Equals estándar del objeto

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| o | java.lang.Object | El objeto para comparar con el objeto actual |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Devuelve el HashCode de la anotación de imagen

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Devuelve una nueva instancia con los mismos valores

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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
