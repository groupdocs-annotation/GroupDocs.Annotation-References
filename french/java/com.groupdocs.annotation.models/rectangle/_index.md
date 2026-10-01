---
title: "Rectangle"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente un rectangle."
type: docs
weight: 13
url: /fr/java/com.groupdocs.annotation.models/rectangle/
---
**Inheritance:**
java.lang.Object
```
public class Rectangle
```

Représente un rectangle.
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [Rectangle()](#Rectangle--) |  |
| [Rectangle(float x, float y, float width, float height)](#Rectangle-float-float-float-float-) | Initialise une nouvelle instance de la classe [Rectangle](../../com.groupdocs.annotation.models/rectangle). |
| [Rectangle(Rectangle rectangle)](#Rectangle-com.groupdocs.annotation.models.Rectangle-) | Initialise une nouvelle instance de la classe [Rectangle](../../com.groupdocs.annotation.models/rectangle). |
## Méthodes

| Méthode | Description |
| --- | --- |
| [opEquality(Rectangle left, Rectangle right)](#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | Compare deux objets Rectangle. |
| [opInequality(Rectangle left, Rectangle right)](#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) | Compare deux objets Rectangle. |
| [equals(Rectangle obj1, Rectangle obj2)](#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-) |  |
| [getX()](#getX--) | Obtient ou définit x. |
| [setX(float value)](#setX-float-) | Obtient ou définit x. |
| [getY()](#getY--) | Obtient ou définit y. |
| [setY(float value)](#setY-float-) | Obtient ou définit y. |
| [getWidth()](#getWidth--) | Obtient ou définit la largeur. |
| [setWidth(float value)](#setWidth-float-) | Obtient ou définit la largeur. |
| [getHeight()](#getHeight--) | Obtient ou définit la hauteur. |
| [setHeight(float value)](#setHeight-float-) | Obtient ou définit la hauteur. |
| [equals(Object obj)](#equals-java.lang.Object-) | Détermine si le rectangle spécifié est égal au rectangle actuel. |
| [hashCode()](#hashCode--) | Servir de fonction de hachage par défaut. |
| [toString()](#toString--) |  |
### Rectangle() {#Rectangle--}
```
public Rectangle()
```


### Rectangle(float x, float y, float width, float height) {#Rectangle-float-float-float-float-}
```
public Rectangle(float x, float y, float width, float height)
```


Initialise une nouvelle instance de la classe [Rectangle](../../com.groupdocs.annotation.models/rectangle).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| x | float | Le x. |
| y | float | Le y. |
| largeur | float | La largeur. |
| hauteur | float | La hauteur. |

### Rectangle(Rectangle rectangle) {#Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public Rectangle(Rectangle rectangle)
```


Initialise une nouvelle instance de la classe [Rectangle](../../com.groupdocs.annotation.models/rectangle).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| rectangle | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Le rectangle. |

### opEquality(Rectangle left, Rectangle right) {#opEquality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opEquality(Rectangle left, Rectangle right)
```


Compare deux objets Rectangle. Le résultat indique si les valeurs des propriétés Rectangle.X, Rectangle.Y, Rectangle.Width et Rectangle.Height des deux objets Rectangle sont égales.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle à comparer. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle à comparer. |

**Returns:**
boolean - true si les valeurs Rectangle.X, Rectangle.Y, Rectangle.Width et Rectangle.Height de left et right sont égales ; sinon, false.
### opInequality(Rectangle left, Rectangle right) {#opInequality-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean opInequality(Rectangle left, Rectangle right)
```


Compare deux objets Rectangle. Le résultat indique si les valeurs des propriétés Rectangle.X, Rectangle.Y, Rectangle.Width et Rectangle.Height des deux objets Rectangle ne sont pas égales.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| left | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle à comparer. |
| right | [Rectangle](../../com.groupdocs.annotation.models/rectangle) | Un Rectangle à comparer. |

**Returns:**
boolean - true si les valeurs Rectangle.X, Rectangle.Y, Rectangle.Width et Rectangle.Height de left et right ne sont pas égales ; sinon, false.
### equals(Rectangle obj1, Rectangle obj2) {#equals-com.groupdocs.annotation.models.Rectangle-com.groupdocs.annotation.models.Rectangle-}
```
public static boolean equals(Rectangle obj1, Rectangle obj2)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| obj1 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |
| obj2 | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


Obtient ou définit x.

Valeur : Le x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


Obtient ou définit x.

Valeur : Le x.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | float |  |

### getY() {#getY--}
```
public final float getY()
```


Obtient ou définit y.

Valeur : Le y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


Obtient ou définit y.

Valeur : Le y.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | float |  |

### getWidth() {#getWidth--}
```
public final float getWidth()
```


Obtient ou définit la largeur.

Valeur : La largeur.

**Returns:**
float -
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


Obtient ou définit la largeur.

Valeur : La largeur.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | float |  |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


Obtient ou définit la hauteur.

Valeur : La hauteur.

**Returns:**
float -
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


Obtient ou définit la hauteur.

Valeur : La hauteur.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Détermine si le rectangle spécifié est égal au rectangle actuel.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | Le rectangle à comparer avec le rectangle actuel. |

**Returns:**
boolean -   si le rectangle spécifié est égal au rectangle actuel ; sinon,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Servir de fonction de hachage par défaut.

**Returns:**
int - Un code de hachage pour le rectangle actuel.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
