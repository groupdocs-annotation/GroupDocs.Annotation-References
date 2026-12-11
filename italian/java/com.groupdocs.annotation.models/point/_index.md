---
title: "Point"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta un punto."
type: docs
weight: 12
url: /it/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

Rappresenta un punto.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | Inizializza una nuova istanza della struct [Point](../../com.groupdocs.annotation.models/point). |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | Inizializza una nuova istanza della classe [Point](../../com.groupdocs.annotation.models/point). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Confronta due oggetti Point. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Confronta due oggetti Point. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | Ottiene o imposta x. |
| [setX(float value)](#setX-float-) | Ottiene o imposta x. |
| [getY()](#getY--) | Ottiene o imposta y. |
| [setY(float value)](#setY-float-) | Ottiene o imposta y. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determina se il punto specificato è uguale al punto corrente. |
| [hashCode()](#hashCode--) | Funziona come funzione hash predefinita. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


Inizializza una nuova istanza della struct [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| x | float | L'x. |
| y | float | L'y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


Inizializza una nuova istanza della classe [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | La sorgente del punto. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


Confronta due oggetti Point. Il risultato specifica se i valori delle proprietà Point.X e Point.Y dei due oggetti Point sono uguali.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Un Point da confrontare. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Un Point da confrontare. |

**Returns:**
boolean - true se i valori Point.X e Point.Y di sinistra e destra sono uguali; altrimenti, false.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


Confronta due oggetti Point. Il risultato specifica se i valori delle proprietà Point.X e Point.Y dei due oggetti Point non sono uguali.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Un Point da confrontare. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Un Point da confrontare. |

**Returns:**
boolean - true se i valori Point.X e Point.Y di sinistra e destra non sono uguali; altrimenti, false.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


Ottiene o imposta x.

Valore: L'x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


Ottiene o imposta x.

Valore: L'x.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | float |  |

### getY() {#getY--}
```
public final float getY()
```


Ottiene o imposta y.

Valore: L'y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


Ottiene o imposta y.

Valore: L'y.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Determina se il punto specificato è uguale al punto corrente.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| obj | java.lang.Object | Il punto da confrontare con il punto corrente. |

**Returns:**
boolean -   se il punto specificato è uguale al punto corrente; altrimenti,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Funziona come funzione hash predefinita.

**Returns:**
int - Un codice hash per il punto corrente.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
