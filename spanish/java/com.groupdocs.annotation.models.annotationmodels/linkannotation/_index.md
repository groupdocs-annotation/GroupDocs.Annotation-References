---
title: "LinkAnnotation"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa las propiedades de anotación de enlace"
type: docs
weight: 17
url: /es/java/com.groupdocs.annotation.models.annotationmodels/linkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ILinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation)
```
public class LinkAnnotation extends AnnotationBase implements ILinkAnnotation
```

Representa las propiedades de anotación de enlace
## Constructores

| Constructor | Descripción |
| --- | --- |
| [LinkAnnotation()](#LinkAnnotation--) | Inicializa una nueva instancia de la clase [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation). |
## Métodos

| Método | Descripción |
| --- | --- |
| [getFontColor()](#getFontColor--) | Obtiene o establece el color de fuente del texto de la anotación |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Obtiene o establece el color de fuente del texto de la anotación |
| [getBackgroundColor()](#getBackgroundColor--) | Obtiene o establece el color de fuente del texto de la anotación |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | Obtiene o establece el color de fuente del texto de la anotación |
| [getOpacity()](#getOpacity--) | Obtiene o establece la opacidad de la anotación |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Obtiene o establece la opacidad de la anotación |
| [getPoints()](#getPoints--) | Coordenadas |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Coordenadas |
| [getUrl()](#getUrl--) | Obtiene o establece la URL del enlace de la anotación |
| [setUrl(String value)](#setUrl-java.lang.String-) | Obtiene o establece la URL del enlace de la anotación |
| [equals(LinkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-) | Compara anotaciones de enlace usando el método IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | Compara anotaciones de enlace usando el método estándar object Equals |
| [hashCode()](#hashCode--) | Devuelve HashCode de Link Annotation |
| [deepClone()](#deepClone--) | Devuelve una nueva instancia con los mismos valores |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### LinkAnnotation() {#LinkAnnotation--}
```
public LinkAnnotation()
```


Inicializa una nueva instancia de la clase [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation).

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

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


Obtiene o establece el color de fuente del texto de la anotación

**Returns:**
java.lang.Integer -
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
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


Coordenadas

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Coordenadas

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.util.List<com.groupdocs.annotation.models.Point> |  |

### getUrl() {#getUrl--}
```
public final String getUrl()
```


Obtiene o establece la URL del enlace de la anotación

**Returns:**
java.lang.String -
### setUrl(String value) {#setUrl-java.lang.String-}
```
public final void setUrl(String value)
```


Obtiene o establece la URL del enlace de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### equals(LinkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-}
```
public final boolean equals(LinkAnnotation other)
```


Compara anotaciones de enlace usando el método IEquatable Equals

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| other | [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation) | El objeto LinkAnnotation para comparar con el objeto actual |

**Returns:**
booleano -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Compara anotaciones de enlace usando el método estándar object Equals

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


Devuelve HashCode de Link Annotation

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
