---
title: "Point"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar en punkt."
type: docs
weight: 12
url: /sv/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

Representerar en punkt.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | Initierar en ny instans av strukturen [Point](../../com.groupdocs.annotation.models/point). |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | Initierar en ny instans av klassen [Point](../../com.groupdocs.annotation.models/point). |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Jämför två Point-objekt. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Jämför två Point-objekt. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | Hämtar eller anger x. |
| [setX(float value)](#setX-float-) | Hämtar eller anger x. |
| [getY()](#getY--) | Hämtar eller anger y. |
| [setY(float value)](#setY-float-) | Hämtar eller anger y. |
| [equals(Object obj)](#equals-java.lang.Object-) | Bestämmer om den angivna punkten är lika med den aktuella punkten. |
| [hashCode()](#hashCode--) | Fungerar som standardhashfunktion. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


Initierar en ny instans av strukturen [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | float | x‑värdet. |
| y | float | y‑värdet. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


Initierar en ny instans av klassen [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | Punktkällan. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


Jämför två Point-objekt. Resultatet anger om värdena för egenskaperna Point.X och Point.Y i de två Point-objekten är lika.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | En Point att jämföra. |
| right | [Point](../../com.groupdocs.annotation.models/point) | En Point att jämföra. |

**Returns:**
boolean - sant om värdena för Point.X och Point.Y för vänster och höger är lika; annars falskt.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


Jämför två Point-objekt. Resultatet anger om värdena för egenskaperna Point.X och Point.Y i de två Point-objekten inte är lika.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | En Point att jämföra. |
| right | [Point](../../com.groupdocs.annotation.models/point) | En Point att jämföra. |

**Returns:**
boolean - sant om värdena för Point.X och Point.Y för vänster och höger inte är lika; annars falskt.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


Hämtar eller anger x.

Värde: x‑värdet.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


Hämtar eller anger x.

Värde: x‑värdet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | float |  |

### getY() {#getY--}
```
public final float getY()
```


Hämtar eller anger y.

Värde: y‑värdet.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


Hämtar eller anger y.

Värde: y‑värdet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Bestämmer om den angivna punkten är lika med den aktuella punkten.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | java.lang.Object | Punkten att jämföra med den aktuella punkten. |

**Returns:**
boolean -   om den angivna punkten är lika med den aktuella punkten; annars,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Fungerar som standardhashfunktion.

**Returns:**
int - En hashkod för den aktuella punkten.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
