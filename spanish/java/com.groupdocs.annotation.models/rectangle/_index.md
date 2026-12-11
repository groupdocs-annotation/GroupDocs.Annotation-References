---
title: "Rectangle"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa una respuesta de anotación."
type: docs
weight: 13
url: /es/java/com.groupdocs.annotation.models/rectangle/
---
**Inheritance:**
java.lang.Object
```
public class Rectangle
```

Representa una respuesta de anotación.
## Constructores

| Constructor | Descripción |
| --- | --- |
| [Rectangle()](#Rectangle--) |  |
| [Rectangle(float x, float y, float width, float height)](#Rectangle-float-float-float-float-) | Inicializa una nueva instancia de la clase [Rectangle](../../com.groupdocs.annotation.models/rectangle). |
| [Rectangle(Rectangle rectangle)](#Rectangle-com.groupdocs.annotation.models.Rectangle-) | Inicializa una nueva instancia de la clase [Rectangle](../../com.groupdocs.annotation.models/rectangle). |
## Métodos

| Método | Descripción |
| --- | --- |
| [opEquality(Rectangle left, Rectangle right)](#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | Compara dos objetos Rectangle. |
| [opInequality(Rectangle left, Rectangle right)](#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | Compara dos objetos Rectangle. |
| [equals(Rectangle obj1, Rectangle obj2)](#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) |  |
| [getX()](#getX--) | Obtiene o establece la x. |
| [setX(float value)](#setX-float-) | Obtiene o establece la x. |
| [getY()](#getY--) | Obtiene o establece la y. |
| [setY(float value)](#setY-float-) | Obtiene o establece la y. |
| [getWidth()](#getWidth--) | Obtiene o establece el ancho. |
| [setWidth(float value)](#setWidth-float-) | Obtiene o establece el ancho. |
| [getHeight()](#getHeight--) | Obtiene o establece la altura. |
| [setHeight(float value)](#setHeight-float-) | Obtiene o establece la altura. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determina si el rectángulo especificado es igual al rectángulo actual. |
| [hashCode()](#hashCode--) | Sirve como la función hash predeterminada. |
| [toString()](#toString--) |  |
### Rectangle() {#Rectangle--}
```
public Rectangle()
```


### Rectangle(float x, float y, float width, float height) {#Rectangle-float-float-float-float-}
```
public Rectangle(float x, float y, float width, float height)
```


Inicializa una nueva instancia de la clase [Rectangle](../../com.groupdocs.annotation.models/rectangle).

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| x | float | El x. |
| y | float | El y. |
| ancho | float | El ancho. |
| altura | float | La altura. |

### Rectangle(Rectangle rectangle) {#Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public Rectangle(Rectangle rectangle)
```


Inicializa una nueva instancia de la clase [Rectangle](../../com.groupdocs.annotation.models/rectangle).

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| rectangle | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | El rectángulo. |

### opEquality(Rectangle left, Rectangle right) {#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opEquality(Rectangle left, Rectangle right)
```


Compara dos objetos Rectangle. El resultado indica si los valores de las propiedades Rectangle.X, Rectangle.Y, Rectangle.Width y Rectangle.Height de los dos objetos Rectangle son iguales.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle para comparar. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle para comparar. |

**Returns:**
boolean - verdadero si los valores Rectangle.X, Rectangle.Y, Rectangle.Width y Rectangle.Height de left y right son iguales; de lo contrario, falso.
### opInequality(Rectangle left, Rectangle right) {#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opInequality(Rectangle left, Rectangle right)
```


Compara dos objetos Rectangle. El resultado indica si los valores de las propiedades Rectangle.X, Rectangle.Y, Rectangle.Width y Rectangle.Height de los dos objetos Rectangle no son iguales.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle para comparar. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle para comparar. |

**Returns:**
boolean - verdadero si los valores Rectangle.X, Rectangle.Y, Rectangle.Width y Rectangle.Height de left y right no son iguales; de lo contrario, falso.
### equals(Rectangle obj1, Rectangle obj2) {#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean equals(Rectangle obj1, Rectangle obj2)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj1 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |
| obj2 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


Obtiene o establece la x.

Valor: El x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


Obtiene o establece la x.

Valor: El x.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | float |  |

### getY() {#getY--}
```
public final float getY()
```


Obtiene o establece la y.

Valor: El y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


Obtiene o establece la y.

Valor: El y.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | float |  |

### getWidth() {#getWidth--}
```
public final float getWidth()
```


Obtiene o establece el ancho.

Valor: El ancho.

**Returns:**
float -
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


Obtiene o establece el ancho.

Valor: El ancho.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | float |  |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


Obtiene o establece la altura.

Valor: La altura.

**Returns:**
float -
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


Obtiene o establece la altura.

Valor: La altura.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Determina si el rectángulo especificado es igual al rectángulo actual.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj | java.lang.Object | El rectángulo para comparar con el rectángulo actual. |

**Returns:**
boolean -   si el rectángulo especificado es igual al rectángulo actual; de lo contrario,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Sirve como la función hash predeterminada.

**Returns:**
int - Un código hash para el rectángulo actual.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
