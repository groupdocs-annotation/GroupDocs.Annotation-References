---
title: "LinkAnnotation"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет свойства аннотации ссылки"
type: docs
weight: 17
url: /ru/java/com.groupdocs.annotation.models.annotationmodels/linkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ILinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation)
```
public class LinkAnnotation extends AnnotationBase implements ILinkAnnotation
```

Представляет свойства аннотации ссылки
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [LinkAnnotation()](#LinkAnnotation--) | Инициализирует новый экземпляр класса [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation). |
## Методы

| Метод | Описание |
| --- | --- |
| [getFontColor()](#getFontColor--) | Получает или задает цвет шрифта текста аннотации |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Получает или задает цвет шрифта текста аннотации |
| [getBackgroundColor()](#getBackgroundColor--) | Получает или задает цвет шрифта текста аннотации |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | Получает или задает цвет шрифта текста аннотации |
| [getOpacity()](#getOpacity--) | Получает или задает непрозрачность аннотации |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Получает или задает непрозрачность аннотации |
| [getPoints()](#getPoints--) | Координаты |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Координаты |
| [getUrl()](#getUrl--) | Получает или задает URL ссылки аннотации |
| [setUrl(String value)](#setUrl-java.lang.String-) | Получает или задает URL ссылки аннотации |
| [equals(LinkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-) | Сравнивает аннотации Link, используя метод IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | Сравнивает аннотации Link, используя стандартный метод object Equals |
| [hashCode()](#hashCode--) | Возвращает HashCode аннотации Link |
| [deepClone()](#deepClone--) | Возвращает новый экземпляр с теми же значениями |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### LinkAnnotation() {#LinkAnnotation--}
```
public LinkAnnotation()
```


Инициализирует новый экземпляр класса [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation).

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

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


Получает или задает цвет шрифта текста аннотации

**Returns:**
java.lang.Integer -
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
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


Координаты

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Координаты

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.util.List<com.groupdocs.annotation.models.Point> |  |

### getUrl() {#getUrl--}
```
public final String getUrl()
```


Получает или задает URL ссылки аннотации

**Returns:**
java.lang.String -
### setUrl(String value) {#setUrl-java.lang.String-}
```
public final void setUrl(String value)
```


Получает или задает URL ссылки аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### equals(LinkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-}
```
public final boolean equals(LinkAnnotation other)
```


Сравнивает аннотации Link, используя метод IEquatable Equals

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| other | [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation) | Объект LinkAnnotation для сравнения с текущим объектом |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Сравнивает аннотации Link, используя стандартный метод object Equals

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


Возвращает HashCode аннотации Link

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
