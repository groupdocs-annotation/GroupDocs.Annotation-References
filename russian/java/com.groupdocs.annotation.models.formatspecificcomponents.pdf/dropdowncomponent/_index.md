---
title: "DropdownComponent"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет свойства выпадающего компонента"
type: docs
weight: 12
url: /ru/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

Представляет свойства выпадающего компонента

--------------------

 **Learn more** 

 *  
 *  
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | Инициализирует новый экземпляр класса [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Методы

| Метод | Описание |
| --- | --- |
| [getOptions()](#getOptions--) | Список вариантов (элементов выпадающего списка), отображаемых при щелчке по компоненту |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | Список вариантов (элементов выпадающего списка), отображаемых при щелчке по компоненту |
| [getSelectedOption()](#getSelectedOption--) | Номер опции, выбранной по умолчанию |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | Номер опции, выбранной по умолчанию |
| [getPlaceholder()](#getPlaceholder--) | Текст, отображаемый, когда ни один вариант ещё не выбран |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | Текст, отображаемый, когда ни один вариант ещё не выбран |
| [getBox()](#getBox--) | Получает или задает позицию компонента |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Получает или задает позицию компонента |
| [getPenColor()](#getPenColor--) | Получает или задает цвет пера компонента |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Получает или задает цвет пера компонента |
| [getPenStyle()](#getPenStyle--) | Получает или задает стиль пера компонента |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | Получает или задает стиль пера компонента |
| [getPenWidth()](#getPenWidth--) | Получает или задает ширину пера компонента |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | Получает или задает ширину пера компонента |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | Сравнивает компонент Dropdown, используя метод Equals из IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Сравнивает компоненты Dropdown, используя стандартный метод Equals объекта |
| [hashCode()](#hashCode--) | Возвращает HashCode компонента Dropdown |
| [deepClone()](#deepClone--) | Возвращает новый экземпляр с теми же значениями |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


Инициализирует новый экземпляр класса [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


Список вариантов (элементов выпадающего списка), отображаемых при щелчке по компоненту

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


Список вариантов (элементов выпадающего списка), отображаемых при щелчке по компоненту

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


Номер опции, выбранной по умолчанию

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


Номер опции, выбранной по умолчанию

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


Текст, отображаемый, когда ни один вариант ещё не выбран

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


Текст, отображаемый, когда ни один вариант ещё не выбран

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Получает или задает позицию компонента

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Получает или задает позицию компонента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Получает или задает цвет пера компонента

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Получает или задает цвет пера компонента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


Получает или задает стиль пера компонента

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


Получает или задает стиль пера компонента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


Получает или задает ширину пера компонента

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


Получает или задает ширину пера компонента

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


Сравнивает компонент Dropdown, используя метод Equals из IEquatable

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | Объект DropdownComponent для сравнения с текущим объектом |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Сравнивает компоненты Dropdown, используя стандартный метод Equals объекта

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


Возвращает HashCode компонента Dropdown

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
