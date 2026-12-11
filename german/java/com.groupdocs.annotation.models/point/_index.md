---
title: "Point"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt einen Punkt dar."
type: docs
weight: 12
url: /de/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

Stellt einen Punkt dar.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | Initialisiert eine neue Instanz der [Point](../../com.groupdocs.annotation.models/point) Struktur. |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | Initialisiert eine neue Instanz der [Point](../../com.groupdocs.annotation.models/point) Klasse. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Vergleicht zwei Point-Objekte. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Vergleicht zwei Point-Objekte. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | Liest oder setzt das x. |
| [setX(float value)](#setX-float-) | Liest oder setzt das x. |
| [getY()](#getY--) | Liest oder setzt das y. |
| [setY(float value)](#setY-float-) | Liest oder setzt das y. |
| [equals(Object obj)](#equals-java.lang.Object-) | Bestimmt, ob der angegebene Punkt dem aktuellen Punkt gleich ist. |
| [hashCode()](#hashCode--) | Dient als Standard-Hashfunktion. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


Initialisiert eine neue Instanz der [Point](../../com.groupdocs.annotation.models/point) Struktur.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| x | float | Das x. |
| y | float | Das y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


Initialisiert eine neue Instanz der [Point](../../com.groupdocs.annotation.models/point) Klasse.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | Die Punktquelle. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


Vergleicht zwei Point-Objekte. Das Ergebnis gibt an, ob die Werte der Eigenschaften Point.X und Point.Y der beiden Point-Objekte gleich sind.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Ein Point zum Vergleichen. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Ein Point zum Vergleichen. |

**Returns:**
boolean - true, wenn die Werte von Point.X und Point.Y von links und rechts gleich sind; andernfalls false.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


Vergleicht zwei Point-Objekte. Das Ergebnis gibt an, ob die Werte der Eigenschaften Point.X und Point.Y der beiden Point-Objekte ungleich sind.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Ein Point zum Vergleichen. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Ein Point zum Vergleichen. |

**Returns:**
boolean - true, wenn die Werte von Point.X und Point.Y von links und rechts ungleich sind; andernfalls false.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


Liest oder setzt das x.

Wert: Das x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


Liest oder setzt das x.

Wert: Das x.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | float |  |

### getY() {#getY--}
```
public final float getY()
```


Liest oder setzt das y.

Wert: Das y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


Liest oder setzt das y.

Wert: Das y.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Bestimmt, ob der angegebene Punkt dem aktuellen Punkt gleich ist.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | java.lang.Object | Der Punkt, der mit dem aktuellen Punkt verglichen werden soll. |

**Returns:**
boolean -   wenn der angegebene Punkt gleich dem aktuellen Punkt ist; andernfalls,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Dient als Standard-Hashfunktion.

**Returns:**
int - Ein Hashcode für den aktuellen Punkt.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
