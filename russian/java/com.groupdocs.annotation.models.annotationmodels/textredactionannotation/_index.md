---
title: "TextRedactionAnnotation"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет свойства аннотации редактирования текста"
type: docs
weight: 26
url: /ru/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

Представляет свойства аннотации редактирования текста
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | Инициализирует новый экземпляр класса [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation). |
## Методы

| Метод | Описание |
| --- | --- |
| [getFontColor()](#getFontColor--) | Получает или задает цвет шрифта текста аннотации |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Получает или задает цвет шрифта текста аннотации |
| [getPoints()](#getPoints--) | Получает или задает коллекцию точек, описывающих прямоугольники с текстом |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Получает или задает коллекцию точек, описывающих прямоугольники с текстом |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | Сравнивает аннотации редактирования текста, используя метод IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | Сравнивает аннотации редактирования текста, используя стандартный метод Equals объекта |
| [hashCode()](#hashCode--) | Возвращает HashCode аннотации редактирования текста |
| [deepClone()](#deepClone--) | Возвращает новый экземпляр с теми же значениями |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


Инициализирует новый экземпляр класса [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation).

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

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


Сравнивает аннотации редактирования текста, используя метод IEquatable Equals

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | Объект TextRedactionAnnotation для сравнения с текущим объектом |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Сравнивает аннотации редактирования текста, используя стандартный метод Equals объекта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| o | java.lang.Object | Объект для сравнения с текущим объектом |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Возвращает HashCode аннотации редактирования текста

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
