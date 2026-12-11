---
title: "Point"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αντιπροσωπεύει σημείο."
type: docs
weight: 12
url: /el/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

Αντιπροσωπεύει σημείο.
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | Αρχικοποιεί μια νέα παρουσία της [Point](../../com.groupdocs.annotation.models/point) struct. |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | Αρχικοποιεί μια νέα παρουσία της [Point](../../com.groupdocs.annotation.models/point) class. |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Συγκρίνει δύο αντικείμενα Point. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Συγκρίνει δύο αντικείμενα Point. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | Ανακτά ή ορίζει το x. |
| [setX(float value)](#setX-float-) | Ανακτά ή ορίζει το x. |
| [getY()](#getY--) | Ανακτά ή ορίζει το y. |
| [setY(float value)](#setY-float-) | Ανακτά ή ορίζει το y. |
| [equals(Object obj)](#equals-java.lang.Object-) | Καθορίζει εάν το καθορισμένο σημείο είναι ίσο με το τρέχον σημείο. |
| [hashCode()](#hashCode--) | Λειτουργεί ως η προεπιλεγμένη συνάρτηση κατακερματισμού. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


Αρχικοποιεί μια νέα παρουσία της [Point](../../com.groupdocs.annotation.models/point) struct.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| x | float | Το x. |
| y | float | Το y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


Αρχικοποιεί μια νέα παρουσία της [Point](../../com.groupdocs.annotation.models/point) class.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | Η πηγή σημείου. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


Συγκρίνει δύο αντικείμενα Point. Το αποτέλεσμα καθορίζει εάν οι τιμές των ιδιοτήτων Point.X και Point.Y των δύο αντικειμένων Point είναι ίσες.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Ένα Point για σύγκριση. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Ένα Point για σύγκριση. |

**Returns:**
boolean - true εάν οι τιμές Point.X και Point.Y του αριστερού και του δεξιού είναι ίσες· διαφορετικά, false.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


Συγκρίνει δύο αντικείμενα Point. Το αποτέλεσμα καθορίζει εάν οι τιμές των ιδιοτήτων Point.X και Point.Y των δύο αντικειμένων Point δεν είναι ίσες.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Ένα Point για σύγκριση. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Ένα Point για σύγκριση. |

**Returns:**
boolean - true εάν οι τιμές Point.X και Point.Y του αριστερού και του δεξιού δεν είναι ίσες· διαφορετικά, false.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


Ανακτά ή ορίζει το x.

Τιμή: Το x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


Ανακτά ή ορίζει το x.

Τιμή: Το x.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | float |  |

### getY() {#getY--}
```
public final float getY()
```


Ανακτά ή ορίζει το y.

Τιμή: Το y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


Ανακτά ή ορίζει το y.

Τιμή: Το y.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Καθορίζει εάν το καθορισμένο σημείο είναι ίσο με το τρέχον σημείο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| obj | java.lang.Object | Το σημείο για σύγκριση με το τρέχον σημείο. |

**Returns:**
boolean -   εάν το καθορισμένο σημείο είναι ίσο με το τρέχον σημείο; διαφορετικά,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Λειτουργεί ως η προεπιλεγμένη συνάρτηση κατακερματισμού.

**Returns:**
int - Ένας κωδικός κατακερματισμού για το τρέχον σημείο.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
