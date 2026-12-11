---
title: "Point"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Stelt een punt voor."
type: docs
weight: 12
url: /nl/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

Stelt een punt voor.
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | Initialiseert een nieuw exemplaar van de [Point](../../com.groupdocs.annotation.models/point) struct. |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | Initialiseert een nieuw exemplaar van de [Point](../../com.groupdocs.annotation.models/point) class. |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Vergelijkt twee Point-objecten. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Vergelijkt twee Point-objecten. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | Haalt op of stelt de x in. |
| [setX(float value)](#setX-float-) | Haalt op of stelt de x in. |
| [getY()](#getY--) | Haalt op of stelt de y in. |
| [setY(float value)](#setY-float-) | Haalt op of stelt de y in. |
| [equals(Object obj)](#equals-java.lang.Object-) | Bepaalt of het opgegeven punt gelijk is aan het huidige punt. |
| [hashCode()](#hashCode--) | Dient als de standaard hash-functie. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


Initialiseert een nieuw exemplaar van de [Point](../../com.groupdocs.annotation.models/point) struct.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| x | float | De x. |
| y | float | De y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


Initialiseert een nieuw exemplaar van de [Point](../../com.groupdocs.annotation.models/point) class.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | De puntbron. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


Vergelijkt twee Point-objecten. Het resultaat geeft aan of de waarden van de Point.X- en Point.Y-eigenschappen van de twee Point-objecten gelijk zijn.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Een Point om te vergelijken. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Een Point om te vergelijken. |

**Returns:**
boolean - true als de Point.X- en Point.Y-waarden van links en rechts gelijk zijn; anders false.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


Vergelijkt twee Point-objecten. Het resultaat geeft aan of de waarden van de Point.X- en Point.Y-eigenschappen van de twee Point-objecten niet gelijk zijn.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Een Point om te vergelijken. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Een Point om te vergelijken. |

**Returns:**
boolean - true als de Point.X- en Point.Y-waarden van links en rechts niet gelijk zijn; anders false.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


Haalt op of stelt de x in.

Waarde: De x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


Haalt op of stelt de x in.

Waarde: De x.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | float |  |

### getY() {#getY--}
```
public final float getY()
```


Haalt op of stelt de y in.

Waarde: De y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


Haalt op of stelt de y in.

Waarde: De y.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Bepaalt of het opgegeven punt gelijk is aan het huidige punt.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| obj | java.lang.Object | Het punt om te vergelijken met het huidige punt. |

**Returns:**
boolean -   als het opgegeven punt gelijk is aan het huidige punt; anders,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Dient als de standaard hash-functie.

**Returns:**
int - Een hashcode voor het huidige punt.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
