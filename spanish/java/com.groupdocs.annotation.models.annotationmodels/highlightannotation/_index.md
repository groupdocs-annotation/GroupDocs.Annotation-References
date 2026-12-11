---
title: "HighlightAnnotation"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa las propiedades de anotación de resaltado"
type: docs
weight: 15
url: /es/java/com.groupdocs.annotation.models.annotationmodels/highlightannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IHighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ihighlightannotation)
```
public class HighlightAnnotation extends AnnotationBase implements IHighlightAnnotation
```

Representa las propiedades de anotación de resaltado
## Constructores

| Constructor | Descripción |
| --- | --- |
| [HighlightAnnotation()](#HighlightAnnotation--) | Inicializa una nueva instancia de la clase [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation). |
## Métodos

| Método | Descripción |
| --- | --- |
| [getBackgroundColor()](#getBackgroundColor--) | Obtiene o establece el color de fondo de la anotación |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | Obtiene o establece el color de fondo de la anotación |
| [getFontColor()](#getFontColor--) | Obtiene o establece el color de fuente del texto de la anotación |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Obtiene o establece el color de fuente del texto de la anotación |
| [getOpacity()](#getOpacity--) | Obtiene o establece la opacidad de la anotación |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Obtiene o establece la opacidad de la anotación |
| [getPoints()](#getPoints--) | Obtiene o establece la colección de puntos que describen rectángulos con texto |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Obtiene o establece la colección de puntos que describen rectángulos con texto |
| [equals(HighlightAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.HighlightAnnotation-) | Compara anotaciones de resaltado usando el método Equals de IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Compara anotaciones de resaltado usando el método Equals estándar del objeto |
| [hashCode()](#hashCode--) | Devuelve el HashCode de la anotación resaltada |
| [deepClone()](#deepClone--) | Devuelve una nueva instancia con los mismos valores |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### HighlightAnnotation() {#HighlightAnnotation--}
```
public HighlightAnnotation()
```


Inicializa una nueva instancia de la clase [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation).

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


Obtiene o establece el color de fondo de la anotación

**Returns:**
java.lang.Integer
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
```


Obtiene o establece el color de fondo de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


Obtiene o establece el color de fuente del texto de la anotación

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


Obtiene o establece el color de fuente del texto de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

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

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


Obtiene o establece la colección de puntos que describen rectángulos con texto

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Obtiene o establece la colección de puntos que describen rectángulos con texto

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.util.List<com.groupdocs.annotation.models.Point> |  |

### equals(HighlightAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.HighlightAnnotation-}
```
public final boolean equals(HighlightAnnotation other)
```


Compara anotaciones de resaltado usando el método Equals de IEquatable

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| other | [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) | El objeto HighlightAnnotation para comparar con el objeto actual |

**Returns:**
booleano -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Compara anotaciones de resaltado usando el método Equals estándar del objeto

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj | java.lang.Object | El objeto para comparar con el objeto actual |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Devuelve el HashCode de la anotación resaltada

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
