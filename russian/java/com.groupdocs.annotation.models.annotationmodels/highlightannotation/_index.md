---
title: "HighlightAnnotation"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет свойства аннотации выделения"
type: docs
weight: 15
url: /ru/java/com.groupdocs.annotation.models.annotationmodels/highlightannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IHighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ihighlightannotation)
```
public class HighlightAnnotation extends AnnotationBase implements IHighlightAnnotation
```

Представляет свойства аннотации выделения
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [HighlightAnnotation()](#HighlightAnnotation--) | Инициализирует новый экземпляр [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) класса. |
## Методы

| Метод | Описание |
| --- | --- |
| [getBackgroundColor()](#getBackgroundColor--) | Получает или задает цвет фона аннотации |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | Получает или задает цвет фона аннотации |
| [getFontColor()](#getFontColor--) | Получает или задает цвет шрифта текста аннотации |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Получает или задает цвет шрифта текста аннотации |
| [getOpacity()](#getOpacity--) | Получает или задает непрозрачность аннотации |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Получает или задает непрозрачность аннотации |
| [getPoints()](#getPoints--) | Получает или задает коллекцию точек, описывающих прямоугольники с текстом |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Получает или задает коллекцию точек, описывающих прямоугольники с текстом |
| [equals(HighlightAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.HighlightAnnotation-) | Сравнивает аннотации выделения, используя метод IEquatable Equals |
| [equals(Object obj)](#equals-java.lang.Object-) | Сравнивает аннотации выделения, используя стандартный метод object Equals |
| [hashCode()](#hashCode--) | Возвращает HashCode выделенной аннотации |
| [deepClone()](#deepClone--) | Возвращает новый экземпляр с теми же значениями |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### HighlightAnnotation() {#HighlightAnnotation--}
```
public HighlightAnnotation()
```


Инициализирует новый экземпляр [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) класса.

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


Получает или задает цвет фона аннотации

**Returns:**
java.lang.Integer
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
```


Получает или задает цвет фона аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Integer |  |

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


Получает или задает цвет шрифта текста аннотации

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


Получает или задает цвет шрифта текста аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Integer |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Получает или задает непрозрачность аннотации

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Получает или задает непрозрачность аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Double |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


Получает или задает коллекцию точек, описывающих прямоугольники с текстом

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Получает или задает коллекцию точек, описывающих прямоугольники с текстом

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.util.List<com.groupdocs.annotation.models.Point> |  |

### equals(HighlightAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.HighlightAnnotation-}
```
public final boolean equals(HighlightAnnotation other)
```


Сравнивает аннотации выделения, используя метод IEquatable Equals

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| other | [HighlightAnnotation](../../com.groupdocs.annotation.models.annotationmodels/highlightannotation) | Объект HighlightAnnotation для сравнения с текущим объектом |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Сравнивает аннотации выделения, используя стандартный метод object Equals

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object | Объект для сравнения с текущим объектом |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Возвращает HashCode выделенной аннотации

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Возвращает новый экземпляр с теми же значениями

**Returns:**
java.lang.Object -
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(ToStringStyle toStringStyle) {#toString-org.apache.commons.lang3.builder.ToStringStyle-}
```
public String toString(ToStringStyle toStringStyle)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
