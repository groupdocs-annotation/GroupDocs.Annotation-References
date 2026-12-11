---
title: "Point"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "점을 나타냅니다."
type: docs
weight: 12
url: /ko/java/com.groupdocs.annotation.models/point/
---
**Inheritance:**
java.lang.Object
```
public class Point
```

점을 나타냅니다.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [Point()](#Point--) |  |
| [Point(float x, float y)](#Point-float-float-) | 새로운 [Point](../../com.groupdocs.annotation.models/point) 구조체 인스턴스를 초기화합니다. |
| [Point(Point point)](#Point-com.groupdocs.annotation.models.Point-) | 새로운 [Point](../../com.groupdocs.annotation.models/point) 클래스 인스턴스를 초기화합니다. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [isPointCollectionsEqual(List<Point> points1, List<Point> points2)](#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--) |  |
| [opEquality(Point left, Point right)](#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | 두 Point 객체를 비교합니다. |
| [opInequality(Point left, Point right)](#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) | 두 Point 객체를 비교합니다. |
| [equals(Point obj1, Point obj2)](#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-) |  |
| [getX()](#getX--) | x를 가져오거나 설정합니다. |
| [setX(float value)](#setX-float-) | x를 가져오거나 설정합니다. |
| [getY()](#getY--) | y를 가져오거나 설정합니다. |
| [setY(float value)](#setY-float-) | y를 가져오거나 설정합니다. |
| [equals(Object obj)](#equals-java.lang.Object-) | 지정된 점이 현재 점과 같은지 여부를 결정합니다. |
| [hashCode()](#hashCode--) | 기본 해시 함수로 사용됩니다. |
| [toString()](#toString--) |  |
### Point() {#Point--}
```
public Point()
```


### Point(float x, float y) {#Point-float-float-}
```
public Point(float x, float y)
```


새로운 [Point](../../com.groupdocs.annotation.models/point) 구조체 인스턴스를 초기화합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| x | float | x. |
| y | float | y. |

### Point(Point point) {#Point-com.groupdocs.annotation.models.Point-}
```
public Point(Point point)
```


새로운 [Point](../../com.groupdocs.annotation.models/point) 클래스 인스턴스를 초기화합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| point | [Point](../../com.groupdocs.annotation.models/point) | 점 소스. |

### isPointCollectionsEqual(List<Point> points1, List<Point> points2) {#isPointCollectionsEqual-java.util.List-com.groupdocs.annotation.models.Point--java.util.List-com.groupdocs.annotation.models.Point--}
```
public static boolean isPointCollectionsEqual(List<Point> points1, List<Point> points2)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| points1 | java.util.List<com.groupdocs.annotation.models.Point> |  |
| points2 | java.util.List<com.groupdocs.annotation.models.Point> |  |

**Returns:**
boolean
### opEquality(Point left, Point right) {#opEquality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opEquality(Point left, Point right)
```


두 Point 객체를 비교합니다. 결과는 두 Point 객체의 Point.X 및 Point.Y 속성값이 같은지 여부를 지정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | 비교할 Point. |
| right | [Point](../../com.groupdocs.annotation.models/point) | 비교할 Point. |

**Returns:**
boolean - 왼쪽과 오른쪽의 Point.X 및 Point.Y 값이 같으면 true; 그렇지 않으면 false.
### opInequality(Point left, Point right) {#opInequality-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean opInequality(Point left, Point right)
```


두 Point 객체를 비교합니다. 결과는 두 Point 객체의 Point.X 및 Point.Y 속성값이 같지 않은지 여부를 지정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| left | [Point](../../com.groupdocs.annotation.models/point) | 비교할 Point. |
| right | [Point](../../com.groupdocs.annotation.models/point) | 비교할 Point. |

**Returns:**
boolean - 왼쪽과 오른쪽의 Point.X 및 Point.Y 값이 같지 않으면 true; 그렇지 않으면 false.
### equals(Point obj1, Point obj2) {#equals-com.groupdocs.annotation.models.Point-com.groupdocs.annotation.models.Point-}
```
public static boolean equals(Point obj1, Point obj2)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| obj1 | [Point](../../com.groupdocs.annotation.models/point) |  |
| obj2 | [Point](../../com.groupdocs.annotation.models/point) |  |

**Returns:**
boolean
### getX() {#getX--}
```
public final float getX()
```


x를 가져오거나 설정합니다.

값: x.

**Returns:**
float -
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


x를 가져오거나 설정합니다.

값: x.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | float |  |

### getY() {#getY--}
```
public final float getY()
```


y를 가져오거나 설정합니다.

값: y.

**Returns:**
float -
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


y를 가져오거나 설정합니다.

값: y.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | float |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


지정된 점이 현재 점과 같은지 여부를 결정합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| obj | java.lang.Object | 현재 점과 비교할 점. |

**Returns:**
boolean -   지정된 점이 현재 점과 같은 경우; 그렇지 않은 경우,  .
### hashCode() {#hashCode--}
```
public int hashCode()
```


기본 해시 함수로 사용됩니다.

**Returns:**
int - 현재 점에 대한 해시 코드.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
