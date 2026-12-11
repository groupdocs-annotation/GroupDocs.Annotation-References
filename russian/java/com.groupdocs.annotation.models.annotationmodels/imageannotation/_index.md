---
title: "ImageAnnotation"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет свойства аннотации изображения"
type: docs
weight: 16
url: /ru/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

Представляет свойства аннотации изображения

--------------------

 **Learn more** 

 *  
 *  
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | Инициализирует новый экземпляр [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) класса. |
## Методы

| Метод | Описание |
| --- | --- |
| [getBox()](#getBox--) | Получает или задает позицию аннотации |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Получает или задает позицию аннотации |
| [getImagePath()](#getImagePath--) | Получает или задает путь к изображению |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | Получает или задает путь к изображению |
| [getImageData()](#getImageData--) | Получает или задает данные изображения |
| [setImageData(String value)](#setImageData-java.lang.String-) | Получает или задает данные изображения |
| [getImageExtension()](#getImageExtension--) | Получает или задает данные изображения |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | Получает или задает непрозрачность аннотации |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Получает или задает непрозрачность аннотации |
| [getAngle()](#getAngle--) | Получает или задает угол поворота аннотации |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Получает или задает угол поворота аннотации |
| [getZIndex()](#getZIndex--) | Получает или задает z-index. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | Получает или задает цвет пера аннотации |
| [getImage()](#getImage--) | Получает объект изображения |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | Сравнивает аннотации изображений, используя метод IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | Сравнивает аннотации изображений, используя стандартный метод object Equals |
| [hashCode()](#hashCode--) | Возвращает HashCode аннотации изображения |
| [deepClone()](#deepClone--) | Возвращает новый экземпляр с теми же значениями |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


Инициализирует новый экземпляр [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) класса.

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Получает или задает позицию аннотации

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Получает или задает позицию аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


Получает или задает путь к изображению

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


Получает или задает путь к изображению

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


Получает или задает данные изображения

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


Получает или задает данные изображения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


Получает или задает данные изображения

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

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

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


Получает или задает угол поворота аннотации

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Получает или задает угол поворота аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


Получает или задает z-index. Значение по умолчанию — 0

Свойство  **z-index**  определяет порядок наложения элемента.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


Получает или задает цвет пера аннотации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


Получает объект изображения

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


Сравнивает аннотации изображений, используя метод IEquatable Equals

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | Объект ImageAnnotation для сравнения с текущим объектом |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Сравнивает аннотации изображений, используя стандартный метод object Equals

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


Возвращает HashCode аннотации изображения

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
