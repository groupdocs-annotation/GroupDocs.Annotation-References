---
title: "Point"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa un rectángulo."
type: docs
weight: 12
url: /es/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

Representa un rectángulo.
## Constructores

| Constructor | Descripción |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | Inicializa una nueva instancia de la estructura [Point](../../com.groupdocs.annotation.models/point). |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | Inicializa una nueva instancia de la clase [Point](../../com.groupdocs.annotation.models/point). |
## Métodos

| Método | Descripción |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Compara dos objetos Point. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Compara dos objetos Point. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | Obtiene o establece la x. |
| [setX(float value)](#setX-float-) | Obtiene o establece la x. |
| [getY()](#getY--) | Obtiene o establece la y. |
| [setY(float value)](#setY-float-) | Obtiene o establece la y. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determina si el punto especificado es igual al punto actual. |
| [hashCode()](#hashCode--) | Sirve como la función hash predeterminada. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


Inicializa una nueva instancia de la estructura [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| x | float | El x. |
| y | float | El y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


Inicializa una nueva instancia de la clase [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | La fuente del punto. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


Compara dos objetos Point. El resultado indica si los valores de las propiedades Point.X y Point.Y de los dos objetos Point son iguales.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Un Point para comparar. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Un Point para comparar. |

**Returns:**
boolean - verdadero si los valores Point.X y Point.Y de izquierda y derecha son iguales; de lo contrario, falso.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


Compara dos objetos Point. El resultado indica si los valores de las propiedades Point.X y Point.Y de los dos objetos Point no son iguales.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Un Point para comparar. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Un Point para comparar. |

**Returns:**
boolean - verdadero si los valores Point.X y Point.Y de izquierda y derecha no son iguales; de lo contrario, falso.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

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

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Determina si el punto especificado es igual al punto actual.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj | java.lang.Object | El punto para comparar con el punto actual. |

**Returns:**
boolean -   si el punto especificado es igual al punto actual; de lo contrario,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Sirve como la función hash predeterminada.

**Returns:**
int - Un código hash para el punto actual.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
