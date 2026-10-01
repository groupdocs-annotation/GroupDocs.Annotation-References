---
title: "ArrowAnnotation"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa las propiedades de anotación de flecha"
type: docs
weight: 12
url: /es/java/com.groupdocs.annotation.models.annotationmodels/arrowannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IArrowAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iarrowannotation)
```
public class ArrowAnnotation extends AnnotationBase implements IArrowAnnotation
```

Representa las propiedades de anotación de flecha
## Constructores

| Constructor | Descripción |
| --- | --- |
| [ArrowAnnotation()](#ArrowAnnotation--) | Inicializa una nueva instancia de la clase [ArrowAnnotation](../../com.groupdocs.annotation.models.annotationmodels/arrowannotation). |
## Métodos

| Método | Descripción |
| --- | --- |
| [getBox()](#getBox--) | Obtiene o establece la posición de la anotación |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Obtiene o establece la posición de la anotación |
| [getOpacity()](#getOpacity--) | Obtiene o establece la opacidad de la anotación |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Obtiene o establece la opacidad de la anotación |
| [getPenColor()](#getPenColor--) | Obtiene o establece el color del lápiz de la anotación |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Obtiene o establece el color del lápiz de la anotación |
| [getPenStyle()](#getPenStyle--) | Obtiene o establece el estilo del lápiz de la anotación |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | Obtiene o establece el estilo del lápiz de la anotación |
| [getPenWidth()](#getPenWidth--) | Obtiene o establece el ancho del lápiz de la anotación |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | Obtiene o establece el ancho del lápiz de la anotación |
| [equals(ArrowAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ArrowAnnotation-) | Compara anotaciones de área usando el método Equals de IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Compara anotaciones de flecha usando el método Equals estándar del objeto |
| [hashCode()](#hashCode--) | Devuelve el código hash de la anotación de flecha |
| [deepClone()](#deepClone--) | Devuelve una nueva instancia con los mismos valores |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ArrowAnnotation() {#ArrowAnnotation--}
```
public ArrowAnnotation()
```


Inicializa una nueva instancia de la clase [ArrowAnnotation](../../com.groupdocs.annotation.models.annotationmodels/arrowannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Obtiene o establece la posición de la anotación

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle) - 
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Obtiene o establece la posición de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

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

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Obtiene o establece el color del lápiz de la anotación

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Obtiene o establece el color del lápiz de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


Obtiene o establece el estilo del lápiz de la anotación

**Returns:**
java.lang.Byte -
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


Obtiene o establece el estilo del lápiz de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


Obtiene o establece el ancho del lápiz de la anotación

**Returns:**
java.lang.Byte -
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


Obtiene o establece el ancho del lápiz de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Byte |  |

### equals(ArrowAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ArrowAnnotation-}
```
public final boolean equals(ArrowAnnotation other)
```


Compara anotaciones de área usando el método Equals de IEquatable

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| other | [ArrowAnnotation](../../com.groupdocs.annotation.models.annotationmodels/arrowannotation) | El objeto ArrowAnnotation para comparar con el objeto actual |

**Returns:**
booleano -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Compara anotaciones de flecha usando el método Equals estándar del objeto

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


Devuelve el código hash de la anotación de flecha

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
