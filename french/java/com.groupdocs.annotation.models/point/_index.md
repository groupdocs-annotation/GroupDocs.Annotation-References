---
title: "Point"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente un point."
type: docs
weight: 12
url: /fr/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

Représente un point.
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | Initialise une nouvelle instance de la structure [Point](../../com.groupdocs.annotation.models/point). |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | Initialise une nouvelle instance de la classe [Point](../../com.groupdocs.annotation.models/point). |
## Méthodes

| Méthode | Description |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Compare deux objets Point. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Compare deux objets Point. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | Obtient ou définit x. |
| [setX(float value)](#setX-float-) | Obtient ou définit x. |
| [getY()](#getY--) | Obtient ou définit y. |
| [setY(float value)](#setY-float-) | Obtient ou définit y. |
| [equals(Object obj)](#equals-java.lang.Object-) | Détermine si le point spécifié est égal au point actuel. |
| [hashCode()](#hashCode--) | Servir de fonction de hachage par défaut. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


Initialise une nouvelle instance de la structure [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| x | float | Le x. |
| y | float | Le y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


Initialise une nouvelle instance de la classe [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | La source du point. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


Compare deux objets Point. Le résultat indique si les valeurs des propriétés Point.X et Point.Y des deux objets Point sont égales.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Un Point à comparer. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Un Point à comparer. |

**Returns:**
booléen - vrai si les valeurs Point.X et Point.Y de gauche et droite sont égales ; sinon, faux.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


Compare deux objets Point. Le résultat indique si les valeurs des propriétés Point.X et Point.Y des deux objets Point ne sont pas égales.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Un Point à comparer. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Un Point à comparer. |

**Returns:**
booléen - vrai si les valeurs Point.X et Point.Y de gauche et droite ne sont pas égales ; sinon, faux.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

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

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Détermine si le point spécifié est égal au point actuel.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | Le point à comparer avec le point actuel. |

**Returns:**
boolean -   si le point spécifié est égal au point actuel ; sinon,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Servir de fonction de hachage par défaut.

**Returns:**
int - Un code de hachage pour le point actuel.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
