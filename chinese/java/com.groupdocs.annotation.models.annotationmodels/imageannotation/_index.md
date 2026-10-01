---
title: "ImageAnnotation"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示图像注释属性"
type: docs
weight: 16
url: /zh/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

表示图像注释属性

--------------------

 **Learn more** 

 *  
 *  
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | 初始化 [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getBox()](#getBox--) | 获取或设置注释位置 |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | 获取或设置注释位置 |
| [getImagePath()](#getImagePath--) | 获取或设置图像路径 |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | 获取或设置图像路径 |
| [getImageData()](#getImageData--) | 获取或设置图像数据 |
| [setImageData(String value)](#setImageData-java.lang.String-) | 获取或设置图像数据 |
| [getImageExtension()](#getImageExtension--) | 获取或设置图像数据 |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | 获取或设置注释不透明度 |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | 获取或设置注释不透明度 |
| [getAngle()](#getAngle--) | 获取或设置注释旋转角度 |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | 获取或设置注释旋转角度 |
| [getZIndex()](#getZIndex--) | 获取或设置 z-index。 |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | 获取或设置注释笔颜色 |
| [getImage()](#getImage--) | 获取图像对象 |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | 使用 IEquatable Equals 方法比较 Image Annotations |
| [equals(Object o)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较 Image Annotations |
| [hashCode()](#hashCode--) | 返回 Image Annotation 的 HashCode |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


初始化 [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) 类的新实例。

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


获取或设置注释位置

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


获取或设置注释位置

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


获取或设置图像路径

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


获取或设置图像路径

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


获取或设置图像数据

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


获取或设置图像数据

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


获取或设置图像数据

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


获取或设置注释不透明度

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


获取或设置注释不透明度

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Double |  |

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


获取或设置注释旋转角度

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


获取或设置注释旋转角度

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


获取或设置 z-index。默认值为 0

**z-index** 属性指定元素的堆叠顺序。

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


获取或设置注释笔颜色

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


获取图像对象

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


使用 IEquatable Equals 方法比较 Image Annotations

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | 用于与当前对象比较的 ImageAnnotation 对象 |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


使用标准对象 Equals 方法比较 Image Annotations

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| o | java.lang.Object | 用于与当前对象比较的对象 |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


返回 Image Annotation 的 HashCode

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


返回具有相同值的新实例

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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
