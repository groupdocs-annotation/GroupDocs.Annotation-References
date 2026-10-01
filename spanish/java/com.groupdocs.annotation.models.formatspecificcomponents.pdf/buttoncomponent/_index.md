---
title: "ButtonComponent"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa las propiedades del botón"
type: docs
weight: 10
url: /es/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent)
```
public class ButtonComponent extends AnnotationBase implements IButtonComponent
```

Representa las propiedades del botón

--------------------

 **Learn more** 

 *  
 *  
## Constructores

| Constructor | Descripción |
| --- | --- |
| [ButtonComponent()](#ButtonComponent--) | Inicializa una nueva instancia de la clase [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent). |
## Métodos

| Método | Descripción |
| --- | --- |
| [getBox()](#getBox--) | Obtiene o establece la posición del componente |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Obtiene o establece la posición del componente |
| [getStyle()](#getStyle--) | Obtiene o establece el borde de la anotación |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | Obtiene o establece el borde de la anotación |
| [getBorderWidth()](#getBorderWidth--) | Obtiene o establece el ancho del borde de la anotación |
| [setBorderWidth(Integer value)](#setBorderWidth-java.lang.Integer-) | Obtiene o establece el ancho del borde de la anotación |
| [getBorderColor()](#getBorderColor--) | Obtiene o establece el color del borde de la anotación |
| [setBorderColor(Integer value)](#setBorderColor-java.lang.Integer-) | Obtiene o establece el color del borde de la anotación |
| [getAlternateName()](#getAlternateName--) | Obtiene o establece el nombre alternativo del componente. El nombre alternativo se usa como información sobre herramientas del campo en Adobe Acrobat. |
| [setAlternateName(String value)](#setAlternateName-java.lang.String-) | Obtiene o establece el nombre alternativo del componente. El nombre alternativo se usa como información sobre herramientas del campo en Adobe Acrobat. |
| [getPartialName()](#getPartialName--) | Obtiene o establece el nombre parcial del componente |
| [setPartialName(String value)](#setPartialName-java.lang.String-) | Obtiene o establece el nombre parcial del componente |
| [getNormalCaption()](#getNormalCaption--) | Obtiene o establece el título normal del componente |
| [setNormalCaption(String value)](#setNormalCaption-java.lang.String-) | Obtiene o establece el título normal del componente |
| [getRolloverCaption()](#getRolloverCaption--) | Obtiene o establece el título de desplazamiento del botón que se mostrará cuando el usuario mueva el cursor a su área activa sin presionar el botón del ratón. |
| [setRolloverCaption(String value)](#setRolloverCaption-java.lang.String-) | Obtiene o establece el título de desplazamiento del botón que se mostrará cuando el usuario mueva el cursor a su área activa sin presionar el botón del ratón. |
| [getPenColor()](#getPenColor--) | Obtiene o establece el color del lápiz del componente |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Obtiene o establece el color del lápiz del componente |
| [getButtonColor()](#getButtonColor--) | Obtiene o establece el color del componente |
| [setButtonColor(Integer value)](#setButtonColor-java.lang.Integer-) | Obtiene o establece el color del componente |
| [equals(ButtonComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-) | Compara los componentes Button usando el método Equals de IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Compara los componentes Button usando el método Equals estándar del objeto |
| [hashCode()](#hashCode--) | Devuelve el código hash del componente Button |
| [deepClone()](#deepClone--) | Devuelve una nueva instancia con los mismos valores |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ButtonComponent() {#ButtonComponent--}
```
public ButtonComponent()
```


Inicializa una nueva instancia de la clase [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent).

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

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


Obtiene o establece el borde de la anotación

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


Obtiene o establece el borde de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Byte |  |

### getBorderWidth() {#getBorderWidth--}
```
public final Integer getBorderWidth()
```


Obtiene o establece el ancho del borde de la anotación

**Returns:**
java.lang.Integer -
### setBorderWidth(Integer value) {#setBorderWidth-java.lang.Integer-}
```
public final void setBorderWidth(Integer value)
```


Obtiene o establece el ancho del borde de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### getBorderColor() {#getBorderColor--}
```
public final Integer getBorderColor()
```


Obtiene o establece el color del borde de la anotación

**Returns:**
java.lang.Integer -
### setBorderColor(Integer value) {#setBorderColor-java.lang.Integer-}
```
public final void setBorderColor(Integer value)
```


Obtiene o establece el color del borde de la anotación

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### getAlternateName() {#getAlternateName--}
```
public final String getAlternateName()
```


Obtiene o establece el nombre alternativo del componente. El nombre alternativo se usa como información sobre herramientas del campo en Adobe Acrobat.

**Returns:**
java.lang.String -
### setAlternateName(String value) {#setAlternateName-java.lang.String-}
```
public final void setAlternateName(String value)
```


Obtiene o establece el nombre alternativo del componente. El nombre alternativo se usa como información sobre herramientas del campo en Adobe Acrobat.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### getPartialName() {#getPartialName--}
```
public final String getPartialName()
```


Obtiene o establece el nombre parcial del componente

**Returns:**
java.lang.String -
### setPartialName(String value) {#setPartialName-java.lang.String-}
```
public final void setPartialName(String value)
```


Obtiene o establece el nombre parcial del componente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### getNormalCaption() {#getNormalCaption--}
```
public final String getNormalCaption()
```


Obtiene o establece el título normal del componente

**Returns:**
java.lang.String -
### setNormalCaption(String value) {#setNormalCaption-java.lang.String-}
```
public final void setNormalCaption(String value)
```


Obtiene o establece el título normal del componente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### getRolloverCaption() {#getRolloverCaption--}
```
public final String getRolloverCaption()
```


Obtiene o establece el título de desplazamiento del botón que se mostrará cuando el usuario mueva el cursor a su área activa sin presionar el botón del ratón.

**Returns:**
java.lang.String -
### setRolloverCaption(String value) {#setRolloverCaption-java.lang.String-}
```
public final void setRolloverCaption(String value)
```


Obtiene o establece el título de desplazamiento del botón que se mostrará cuando el usuario mueva el cursor a su área activa sin presionar el botón del ratón.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Obtiene o establece el color del lápiz del componente

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Obtiene o establece el color del lápiz del componente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### getButtonColor() {#getButtonColor--}
```
public final Integer getButtonColor()
```


Obtiene o establece el color del componente

**Returns:**
java.lang.Integer -
### setButtonColor(Integer value) {#setButtonColor-java.lang.Integer-}
```
public final void setButtonColor(Integer value)
```


Obtiene o establece el color del componente

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Integer |  |

### equals(ButtonComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-}
```
public final boolean equals(ButtonComponent other)
```


Compara los componentes Button usando el método Equals de IEquatable

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| other | [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) | El objeto ButtonComponent con el que comparar el objeto actual |

**Returns:**
booleano -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Compara los componentes Button usando el método Equals estándar del objeto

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


Devuelve el código hash del componente Button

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
