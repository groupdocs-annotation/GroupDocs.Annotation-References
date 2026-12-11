---
title: "DropdownComponent"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa las propiedades del componente dropdown"
type: docs
weight: 12
url: /es/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

Representa las propiedades del componente dropdown

--------------------

 **Learn more** 

 *  
 *  
## Constructores

| Constructor | Descripción |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | Inicializa una nueva instancia de la clase [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Métodos

| Método | Descripción |
| --- | --- |
| [getOptions()](#getOptions--) | Lista de opciones (elementos desplegables) que se mostrarán cuando se haga clic en el componente |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | Lista de opciones (elementos desplegables) que se mostrarán cuando se haga clic en el componente |
| [getSelectedOption()](#getSelectedOption--) | Número de opción que se seleccionará por defecto |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | Número de opción que se seleccionará por defecto |
| [getPlaceholder()](#getPlaceholder--) | Texto que se muestra cuando aún no se ha seleccionado ninguna opción |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | Texto que se muestra cuando aún no se ha seleccionado ninguna opción |
| [getBox()](#getBox--) | Obtiene o establece la posición del componente |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Obtiene o establece la posición del componente |
| [getPenColor()](#getPenColor--) | Obtiene o establece el color del lápiz del componente |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Obtiene o establece el color del lápiz del componente |
| [getPenStyle()](#getPenStyle--) | Obtiene o establece el estilo del lápiz del componente |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | Obtiene o establece el estilo del lápiz del componente |
| [getPenWidth()](#getPenWidth--) | Obtiene o establece el ancho del lápiz del componente |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | Obtiene o establece el ancho del lápiz del componente |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | Compara el componente Dropdown usando el método Equals de IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Compara los componentes Dropdown usando el método Equals estándar del objeto |
| [hashCode()](#hashCode--) | Devuelve el código hash del componente Dropdown |
| [deepClone()](#deepClone--) | Devuelve una nueva instancia con los mismos valores |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


Inicializa una nueva instancia de la clase [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


Lista de opciones (elementos desplegables) que se mostrarán cuando se haga clic en el componente

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


Lista de opciones (elementos desplegables) que se mostrarán cuando se haga clic en el componente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


Número de opción que se seleccionará por defecto

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


Número de opción que se seleccionará por defecto

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


Texto que se muestra cuando aún no se ha seleccionado ninguna opción

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


Texto que se muestra cuando aún no se ha seleccionado ninguna opción

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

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


Obtiene o establece el color del lápiz del componente

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Obtiene o establece el color del lápiz del componente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


Obtiene o establece el estilo del lápiz del componente

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


Obtiene o establece el estilo del lápiz del componente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


Obtiene o establece el ancho del lápiz del componente

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


Obtiene o establece el ancho del lápiz del componente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


Compara el componente Dropdown usando el método Equals de IEquatable

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | El objeto DropdownComponent para comparar con el objeto actual |

**Returns:**
booleano -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Compara los componentes Dropdown usando el método Equals estándar del objeto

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


Devuelve el código hash del componente Dropdown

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
