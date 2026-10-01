---
title: "Rectangle"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt ein Rechteck dar."
type: docs
weight: 13
url: /de/java/com.groupdocs.annotation.models/rectangle/
---
**Inheritance:**
java.lang.Object
```
public class Rectangle
```

Stellt ein Rechteck dar.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [Rectangle()](#Rectangle--) |  |
| [Rectangle(float x, float y, float width, float height)](#Rectangle-float-float-float-float-) | Initialisiert eine neue Instanz der [Rectangle](../../com.groupdocs.annotation.models/rectangle) Klasse. |
| [Rectangle(Rectangle rectangle)](#Rectangle-com.groupdocs.annotation.models.Rectangle-) | Initialisiert eine neue Instanz von [Rectangle](../../com.groupdocs.annotation.models/rectangle) Klasse. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [opEquality(Rectangle left, Rectangle right)](#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | Vergleicht zwei Rectangle-Objekte. |
| [opInequality(Rectangle left, Rectangle right)](#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | Vergleicht zwei Rectangle-Objekte. |
| [equals(Rectangle obj1, Rectangle obj2)](#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) |  |
| [getX()](#getX--) | Liest oder setzt das x. |
| [setX(float value)](#setX-float-) | Liest oder setzt das x. |
| [getY()](#getY--) | Liest oder setzt das y. |
| [setY(float value)](#setY-float-) | Liest oder setzt das y. |
| [getWidth()](#getWidth--) | Liest oder setzt die Breite. |
| [setWidth(float value)](#setWidth-float-) | Liest oder setzt die Breite. |
| [getHeight()](#getHeight--) | Liest oder setzt die Höhe. |
| [setHeight(float value)](#setHeight-float-) | Liest oder setzt die Höhe. |
| [equals(Object obj)](#equals-java.lang.Object-) | Bestimmt, ob das angegebene Rechteck dem aktuellen Rechteck entspricht. |
| [hashCode()](#hashCode--) | Dient als Standard-Hashfunktion. |
| [toString()](#toString--) |  |
### Rectangle() {#Rectangle--}
```
public Rectangle()
```


### Rectangle(float x, float y, float width, float height) {#Rectangle-float-float-float-float-}
```
public Rectangle(float x, float y, float width, float height)
```


Initialisiert eine neue Instanz der [Rectangle](../../com.groupdocs.annotation.models/rectangle) Klasse.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| x | float | Das x. |
| y | float | Das y. |
| Breite | float | Die Breite. |
| Höhe | float | Die Höhe. |

### Rectangle(Rectangle rectangle) {#Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public Rectangle(Rectangle rectangle)
```


Initialisiert eine neue Instanz von [Rectangle](../../com.groupdocs.annotation.models/rectangle) Klasse.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| rectangle | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Das Rechteck. |

### opEquality(Rectangle left, Rectangle right) {#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opEquality(Rectangle left, Rectangle right)
```


Vergleicht zwei Rectangle-Objekte. Das Ergebnis gibt an, ob die Werte der Eigenschaften Rectangle.X, Rectangle.Y, Rectangle.Width und Rectangle.Height der beiden Rectangle-Objekte gleich sind.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Ein Rectangle zum Vergleichen. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Ein Rectangle zum Vergleichen. |

**Returns:**
boolean - true, wenn die Werte von Rectangle.X, Rectangle.Y, Rectangle.Width und Rectangle.Height von links und rechts gleich sind; andernfalls false.
### opInequality(Rectangle left, Rectangle right) {#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opInequality(Rectangle left, Rectangle right)
```


Vergleicht zwei Rectangle-Objekte. Das Ergebnis gibt an, ob die Werte der Eigenschaften Rectangle.X, Rectangle.Y, Rectangle.Width und Rectangle.Height der beiden Rectangle-Objekte nicht gleich sind.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Ein Rectangle zum Vergleichen. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Ein Rectangle zum Vergleichen. |

**Returns:**
boolean - true, wenn die Werte von Rectangle.X, Rectangle.Y, Rectangle.Width und Rectangle.Height von links und rechts nicht gleich sind; andernfalls false.
### equals(Rectangle obj1, Rectangle obj2) {#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean equals(Rectangle obj1, Rectangle obj2)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj1 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |
| obj2 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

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

### getWidth() {#getWidth--}
```
public final float getWidth()
```


Liest oder setzt die Breite.

Wert: Die Breite.

**Returns:**
float -
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


Liest oder setzt die Breite.

Wert: Die Breite.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | float |  |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


Liest oder setzt die Höhe.

Wert: Die Höhe.

**Returns:**
float -
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


Liest oder setzt die Höhe.

Wert: Die Höhe.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Bestimmt, ob das angegebene Rechteck dem aktuellen Rechteck entspricht.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | java.lang.Object | Das Rechteck zum Vergleich mit dem aktuellen Rechteck. |

**Returns:**
boolean -   wenn das angegebene Rechteck dem aktuellen Rechteck gleich ist; andernfalls,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Dient als Standard-Hashfunktion.

**Returns:**
int - Ein Hashcode für das aktuelle Rechteck.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
