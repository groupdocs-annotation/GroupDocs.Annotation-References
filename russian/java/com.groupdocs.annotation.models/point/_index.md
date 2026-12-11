---
title: "Point"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет точку."
type: docs
weight: 12
url: /ru/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

Представляет точку.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | Инициализирует новый экземпляр структуры [Point](../../com.groupdocs.annotation.models/point). |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | Инициализирует новый экземпляр класса [Point](../../com.groupdocs.annotation.models/point). |
## Методы

| Метод | Описание |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Сравнивает два объекта Point. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | Сравнивает два объекта Point. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | Получает или задает x. |
| [setX(float value)](#setX-float-) | Получает или задает x. |
| [getY()](#getY--) | Получает или задает y. |
| [setY(float value)](#setY-float-) | Получает или задает y. |
| [equals(Object obj)](#equals-java.lang.Object-) | Определяет, равна ли указанная точка текущей точке. |
| [hashCode()](#hashCode--) | Служит функцией хеширования по умолчанию. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


Инициализирует новый экземпляр структуры [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| x | float | Элемент x. |
| y | float | Элемент y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


Инициализирует новый экземпляр класса [Point](../../com.groupdocs.annotation.models/point).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | Источник точки. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


Сравнивает два объекта Point. Результат указывает, равны ли значения свойств Point.X и Point.Y у двух объектов Point.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Точка для сравнения. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Точка для сравнения. |

**Returns:**
boolean - true, если значения Point.X и Point.Y у left и right равны; иначе false.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


Сравнивает два объекта Point. Результат указывает, не равны ли значения свойств Point.X и Point.Y у двух объектов Point.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | Точка для сравнения. |
| right | [Point](../../com.groupdocs.annotation.models/point) | Точка для сравнения. |

**Returns:**
boolean - true, если значения Point.X и Point.Y у left и right не равны; иначе false.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


Получает или задает x.

Значение: Элемент x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


Получает или задает x.

Значение: Элемент x.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | float |  |

### getY() {#getY--}
```
public final float getY()
```


Получает или задает y.

Значение: Элемент y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


Получает или задает y.

Значение: Элемент y.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Определяет, равна ли указанная точка текущей точке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object | Точка для сравнения с текущей точкой. |

**Returns:**
boolean -   если указанная точка равна текущей точке; иначе,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


Служит функцией хеширования по умолчанию.

**Returns:**
int - Хеш-код для текущей точки.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
