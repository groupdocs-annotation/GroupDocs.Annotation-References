---
title: "Rectangle"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta un rettangolo."
type: docs
weight: 13
url: /it/java/com.groupdocs.annotation.models/rectangle/
---
**Inheritance:**
java.lang.Object
```
public class Rectangle
```

Rappresenta un rettangolo.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [Rectangle()](#Rectangle--) |  |
| [Rectangle(float x, float y, float width, float height)](#Rectangle-float-float-float-float-) | Inizializza una nuova istanza della classe [Rectangle](../../com.groupdocs.annotation.models/rectangle). |
| [Rectangle(Rectangle rectangle)](#Rectangle-com.groupdocs.annotation.models.Rectangle-) | Inizializza una nuova istanza della classe [Rectangle](../../com.groupdocs.annotation.models/rectangle). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [opEquality(Rectangle left, Rectangle right)](#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | Confronta due oggetti Rectangle. |
| [opInequality(Rectangle left, Rectangle right)](#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | Confronta due oggetti Rectangle. |
| [equals(Rectangle obj1, Rectangle obj2)](#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) |  |
| [getX()](#getX--) | Ottiene o imposta x. |
| [setX(float value)](#setX-float-) | Ottiene o imposta x. |
| [getY()](#getY--) | Ottiene o imposta y. |
| [setY(float value)](#setY-float-) | Ottiene o imposta y. |
| [getWidth()](#getWidth--) | Ottiene o imposta la larghezza. |
| [setWidth(float value)](#setWidth-float-) | Ottiene o imposta la larghezza. |
| [getHeight()](#getHeight--) | Ottiene o imposta l'altezza. |
| [setHeight(float value)](#setHeight-float-) | Ottiene o imposta l'altezza. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determina se il rettangolo specificato è uguale al rettangolo corrente. |
| [hashCode()](#hashCode--) | Funziona come funzione hash predefinita. |
| [toString()](#toString--) |  |
### Rectangle() {#Rectangle--}
```
public Rectangle()
```


### Rectangle(float x, float y, float width, float height) {#Rectangle-float-float-float-float-}
```
public Rectangle(float x, float y, float width, float height)
```


Inizializza una nuova istanza della classe [Rectangle](../../com.groupdocs.annotation.models/rectangle).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| x | float | L'x. |
| y | float | L'y. |
| larghezza | float | La larghezza. |
| altezza | float | L'altezza. |

### Rectangle(Rectangle rectangle) {#Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public Rectangle(Rectangle rectangle)
```


Inizializza una nuova istanza della classe [Rectangle](../../com.groupdocs.annotation.models/rectangle).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| rectangle | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Il rettangolo. |

### opEquality(Rectangle left, Rectangle right) {#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opEquality(Rectangle left, Rectangle right)
```


Confronta due oggetti Rectangle. Il risultato specifica se i valori delle proprietà Rectangle.X, Rectangle.Y, Rectangle.Width e Rectangle.Height dei due oggetti Rectangle sono uguali.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle da confrontare. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle da confrontare. |

**Returns:**
boolean - vero se i valori Rectangle.X, Rectangle.Y, Rectangle.Width e Rectangle.Height di left e right sono uguali; altrimenti, false.
### opInequality(Rectangle left, Rectangle right) {#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opInequality(Rectangle left, Rectangle right)
```


Confronta due oggetti Rectangle. Il risultato specifica se i valori delle proprietà Rectangle.X, Rectangle.Y, Rectangle.Width e Rectangle.Height dei due oggetti Rectangle non sono uguali.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle da confrontare. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle da confrontare. |

**Returns:**
boolean - vero se i valori Rectangle.X, Rectangle.Y, Rectangle.Width e Rectangle.Height di left e right non sono uguali; altrimenti, false.
### equals(Rectangle obj1, Rectangle obj2) {#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean equals(Rectangle obj1, Rectangle obj2)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| obj1 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |
| obj2 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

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

### getWidth() {#getWidth--}
```
public final float getWidth()
```


Ottiene o imposta la larghezza.

Valore: La larghezza.

**Returns:**
float -
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


Ottiene o imposta la larghezza.

Valore: La larghezza.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | float |  |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


Ottiene o imposta l'altezza.

Valore: L'altezza.

**Returns:**
float -
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


Ottiene o imposta l'altezza.

Valore: L'altezza.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Determina se il rettangolo specificato è uguale al rettangolo corrente.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| obj | java.lang.Object | Il rettangolo da confrontare con il rettangolo corrente. |

**Returns:**
boolean -   se il rettangolo specificato è uguale al rettangolo corrente; altrimenti,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Funziona come funzione hash predefinita.

**Returns:**
int - Un codice hash per il rettangolo corrente.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
