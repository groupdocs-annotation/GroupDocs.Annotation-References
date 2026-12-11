---
title: "CheckBoxComponent"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa las propiedades del CheckBox"
type: docs
weight: 11
url: /es/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.ICheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent)
```
public class CheckBoxComponent extends AnnotationBase implements ICheckBoxComponent
```

Representa las propiedades del CheckBox

--------------------

 **Learn more** 

 *  
 *  
## Constructores

| Constructor | Descripción |
| --- | --- |
| [CheckBoxComponent()](#CheckBoxComponent--) | Inicializa una nueva instancia de la clase [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Métodos

| Método | Descripción |
| --- | --- |
| [getChecked()](#getChecked--) | Obtiene o establece si el componente está marcado |
| [setChecked(boolean value)](#setChecked-boolean-) | Obtiene o establece si el componente está marcado |
| [getBox()](#getBox--) | Obtiene o establece la posición del componente |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Obtiene o establece la posición del componente |
| [getPenColor()](#getPenColor--) | Obtiene o establece el color del componente |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Obtiene o establece el color del componente |
| [getStyle()](#getStyle--) | Obtiene o establece el estilo del cuadro |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | Obtiene o establece el estilo del cuadro |
| [equals(CheckBoxComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-) | Compara los componentes CheckBox usando el método Equals de IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Compara los componentes CheckBox usando el método Equals estándar del objeto |
| [hashCode()](#hashCode--) | Devuelve el HashCode del componente CheckBox |
| [deepClone()](#deepClone--) | Devuelve una nueva instancia con los mismos valores |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### CheckBoxComponent() {#CheckBoxComponent--}
```
public CheckBoxComponent()
```


Inicializa una nueva instancia de la clase [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getChecked() {#getChecked--}
```
public final boolean getChecked()
```


Obtiene o establece si el componente está marcado

**Returns:**
booleano -
### setChecked(boolean value) {#setChecked-boolean-}
```
public final void setChecked(boolean value)
```


Obtiene o establece si el componente está marcado

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | boolean |  |

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Obtiene o establece la posición del componente

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Obtiene o establece la posición del componente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Obtiene o establece el color del componente

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Obtiene o establece el color del componente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


Obtiene o establece el estilo del cuadro

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


Obtiene o establece el estilo del cuadro

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Byte |  |

### equals(CheckBoxComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-}
```
public final boolean equals(CheckBoxComponent other)
```


Compara los componentes CheckBox usando el método Equals de IEquatable

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| other | [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) | El objeto CheckBoxComponent para comparar con el objeto actual |

**Returns:**
booleano -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Compara los componentes CheckBox usando el método Equals estándar del objeto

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


Devuelve el HashCode del componente CheckBox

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
