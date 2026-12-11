---
title: "Point"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Mewakili titik."
type: docs
weight: 12
url: /id/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

Mewakili titik.
## Constructors

| Constructor | Deskripsi |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | Menginisialisasi instance baru dari struct [Point](../../com.groupdocs.annotation.models/point). |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | Menginisialisasi instance baru dari kelas [Point](../../com.groupdocs.annotation.models/point). |
## Methods

| Method | Deskripsi |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Membandingkan dua objek Point. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Membandingkan dua objek Point. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | Mendapatkan atau mengatur x. |
| [setX(float value)](#setX-float-) | Mendapatkan atau mengatur x. |
| [getY()](#getY--) | Mendapatkan atau mengatur y. |
| [setY(float value)](#setY-float-) | Mendapatkan atau mengatur y. |
| [equals(Object obj)](#equals-java.lang.Object-) | Menentukan apakah titik yang ditentukan sama dengan titik saat ini. |
| [hashCode()](#hashCode--) | Berfungsi sebagai fungsi hash default. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


Menginisialisasi instance baru dari struct [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| x | float | x. |
| y | float | y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


Menginisialisasi instance baru dari kelas [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | Sumber titik. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


Membandingkan dua objek Point. Hasilnya menentukan apakah nilai properti Point.X dan Point.Y dari kedua objek Point tersebut sama.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Sebuah Point untuk dibandingkan. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Sebuah Point untuk dibandingkan. |

**Returns:**
boolean - true jika nilai Point.X dan Point.Y dari kiri dan kanan sama; sebaliknya, false.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


Membandingkan dua objek Point. Hasilnya menentukan apakah nilai properti Point.X dan Point.Y dari kedua objek Point tersebut tidak sama.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Sebuah Point untuk dibandingkan. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Sebuah Point untuk dibandingkan. |

**Returns:**
boolean - true jika nilai Point.X dan Point.Y dari kiri dan kanan tidak sama; sebaliknya, false.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


Mendapatkan atau mengatur x.

Nilai: x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


Mendapatkan atau mengatur x.

Nilai: x.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | float |  |

### getY() {#getY--}
```
public final float getY()
```


Mendapatkan atau mengatur y.

Nilai: y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


Mendapatkan atau mengatur y.

Nilai: y.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Menentukan apakah titik yang ditentukan sama dengan titik saat ini.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| obj | java.lang.Object | Titik untuk dibandingkan dengan titik saat ini. |

**Returns:**
boolean -   jika titik yang ditentukan sama dengan titik saat ini; jika tidak,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Berfungsi sebagai fungsi hash default.

**Returns:**
int - Kode hash untuk titik saat ini.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
