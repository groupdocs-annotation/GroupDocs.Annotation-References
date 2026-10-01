---
title: "Rectangle"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar en rektangel."
type: docs
weight: 13
url: /sv/java/com.groupdocs.annotation.models/rectangle/
---
**Inheritance:**
java.lang.Object
```
public class Rectangle
```

Representerar en rektangel.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [Rectangle()](#Rectangle--) |  |
| [Rectangle(float x, float y, float width, float height)](#Rectangle-float-float-float-float-) | Initierar en ny instans av klassen [Rectangle](../../com.groupdocs.annotation.models/rectangle). |
| [Rectangle(Rectangle rectangle)](#Rectangle-com.groupdocs.annotation.models.Rectangle-) | Initierar en ny instans av [Rectangle](../../com.groupdocs.annotation.models/rectangle) klass. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [opEquality(Rectangle left, Rectangle right)](#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | Jämför två Rectangle-objekt. |
| [opInequality(Rectangle left, Rectangle right)](#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | Jämför två Rectangle-objekt. |
| [equals(Rectangle obj1, Rectangle obj2)](#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) |  |
| [getX()](#getX--) | Hämtar eller anger x. |
| [setX(float value)](#setX-float-) | Hämtar eller anger x. |
| [getY()](#getY--) | Hämtar eller anger y. |
| [setY(float value)](#setY-float-) | Hämtar eller anger y. |
| [getWidth()](#getWidth--) | Hämtar eller anger bredden. |
| [setWidth(float value)](#setWidth-float-) | Hämtar eller anger bredden. |
| [getHeight()](#getHeight--) | Hämtar eller anger höjden. |
| [setHeight(float value)](#setHeight-float-) | Hämtar eller anger höjden. |
| [equals(Object obj)](#equals-java.lang.Object-) | Bestämmer om den angivna rektangeln är lika med den aktuella rektangeln. |
| [hashCode()](#hashCode--) | Fungerar som standardhashfunktion. |
| [toString()](#toString--) |  |
### Rectangle() {#Rectangle--}
```
public Rectangle()
```


### Rectangle(float x, float y, float width, float height) {#Rectangle-float-float-float-float-}
```
public Rectangle(float x, float y, float width, float height)
```


Initierar en ny instans av klassen [Rectangle](../../com.groupdocs.annotation.models/rectangle).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | float | x‑värdet. |
| y | float | y‑värdet. |
| bredd | float | bredden. |
| höjd | float | höjden. |

### Rectangle(Rectangle rectangle) {#Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public Rectangle(Rectangle rectangle)
```


Initierar en ny instans av [Rectangle](../../com.groupdocs.annotation.models/rectangle) klass.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rectangle | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | rektangeln. |

### opEquality(Rectangle left, Rectangle right) {#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opEquality(Rectangle left, Rectangle right)
```


Jämför två Rectangle‑objekt. Resultatet anger om värdena för egenskaperna Rectangle.X, Rectangle.Y, Rectangle.Width och Rectangle.Height i de två Rectangle‑objekten är lika.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Ett Rectangle‑objekt att jämföra. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Ett Rectangle‑objekt att jämföra. |

**Returns:**
boolean - true om Rectangle.X, Rectangle.Y, Rectangle.Width och Rectangle.Height‑värdena för vänster och höger är lika; annars false.
### opInequality(Rectangle left, Rectangle right) {#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opInequality(Rectangle left, Rectangle right)
```


Jämför två Rectangle‑objekt. Resultatet anger om värdena för egenskaperna Rectangle.X, Rectangle.Y, Rectangle.Width och Rectangle.Height i de två Rectangle‑objekten inte är lika.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Ett Rectangle‑objekt att jämföra. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Ett Rectangle‑objekt att jämföra. |

**Returns:**
boolean - true om Rectangle.X, Rectangle.Y, Rectangle.Width och Rectangle.Height‑värdena för vänster och höger inte är lika; annars false.
### equals(Rectangle obj1, Rectangle obj2) {#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean equals(Rectangle obj1, Rectangle obj2)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj1 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |
| obj2 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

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

### getWidth() {#getWidth--}
```
public final float getWidth()
```


Hämtar eller anger bredden.

Värde: bredden.

**Returns:**
float -
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


Hämtar eller anger bredden.

Värde: bredden.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | float |  |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


Hämtar eller anger höjden.

Värde: höjden.

**Returns:**
float -
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


Hämtar eller anger höjden.

Värde: höjden.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Bestämmer om den angivna rektangeln är lika med den aktuella rektangeln.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | java.lang.Object | Rektangeln att jämföra med den aktuella rektangeln. |

**Returns:**
boolean -   om den angivna rektangeln är lika med den aktuella rektangeln; annars.
### hashCode() {#hashCode--}
```
public int hashCode()
```


Fungerar som standardhashfunktion.

**Returns:**
int - En hash‑kod för den aktuella rektangeln.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
