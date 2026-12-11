---
title: "TextRedactionAnnotation"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa las propiedades de anotación de redacción de texto"
type: docs
weight: 26
url: /es/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

Representa las propiedades de anotación de redacción de texto
## Constructores

| Constructor | Descripción |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | Inicializa una nueva instancia de la clase [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation). |
## Métodos

| Método | Descripción |
| --- | --- |
| [getFontColor()](#getFontColor--) | Obtiene o establece el color de fuente del texto de la anotación |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Obtiene o establece el color de fuente del texto de la anotación |
| [getPoints()](#getPoints--) | Obtiene o establece la colección de puntos que describen rectángulos con texto |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Obtiene o establece la colección de puntos que describen rectángulos con texto |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | Compara anotaciones de redacción de texto usando el método Equals de IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Compara anotaciones de redacción de texto usando el método Equals estándar del objeto |
| [hashCode()](#hashCode--) | Devuelve el código hash de la anotación de redacción de texto |
| [deepClone()](#deepClone--) | Devuelve una nueva instancia con los mismos valores |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


Inicializa una nueva instancia de la clase [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation).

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

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


Compara anotaciones de redacción de texto usando el método Equals de IEquatable

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | El objeto TextRedactionAnnotation para comparar con el objeto actual |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Compara anotaciones de redacción de texto usando el método Equals estándar del objeto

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


Devuelve el código hash de la anotación de redacción de texto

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
