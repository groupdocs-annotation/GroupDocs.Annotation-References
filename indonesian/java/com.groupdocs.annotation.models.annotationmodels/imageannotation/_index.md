---
title: "ImageAnnotation"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Mewakili properti anotasi gambar"
type: docs
weight: 16
url: /id/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

Mewakili properti anotasi gambar

--------------------

 **Learn more** 

 *  
 *  
## Constructors

| Constructor | Deskripsi |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | Menginisialisasi instance baru dari kelas [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation). |
## Methods

| Method | Deskripsi |
| --- | --- |
| [getBox()](#getBox--) | Mendapatkan atau mengatur posisi anotasi |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Mendapatkan atau mengatur posisi anotasi |
| [getImagePath()](#getImagePath--) | Mendapatkan atau mengatur jalur gambar |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | Mendapatkan atau mengatur jalur gambar |
| [getImageData()](#getImageData--) | Mendapatkan atau mengatur data gambar |
| [setImageData(String value)](#setImageData-java.lang.String-) | Mendapatkan atau mengatur data gambar |
| [getImageExtension()](#getImageExtension--) | Mendapatkan atau mengatur data gambar |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | Mendapatkan atau mengatur opasitas anotasi |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Mendapatkan atau mengatur opasitas anotasi |
| [getAngle()](#getAngle--) | Mendapatkan atau mengatur sudut rotasi anotasi |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Mendapatkan atau mengatur sudut rotasi anotasi |
| [getZIndex()](#getZIndex--) | Mendapatkan atau mengatur z-index. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | Mendapatkan atau mengatur warna pena anotasi |
| [getImage()](#getImage--) | Mendapatkan objek gambar |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | Membandingkan Anotasi Gambar menggunakan metode IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | Membandingkan Anotasi Gambar menggunakan metode standar object Equals |
| [hashCode()](#hashCode--) | Mengembalikan HashCode dari Anotasi Gambar |
| [deepClone()](#deepClone--) | Mengembalikan Instance baru dengan nilai yang sama |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


Menginisialisasi instance baru dari kelas [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Mendapatkan atau mengatur posisi anotasi

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Mendapatkan atau mengatur posisi anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


Mendapatkan atau mengatur jalur gambar

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


Mendapatkan atau mengatur jalur gambar

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


Mendapatkan atau mengatur data gambar

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


Mendapatkan atau mengatur data gambar

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


Mendapatkan atau mengatur data gambar

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.String |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Mendapatkan atau mengatur opasitas anotasi

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Mendapatkan atau mengatur opasitas anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.Double |  |

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


Mendapatkan atau mengatur sudut rotasi anotasi

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Mendapatkan atau mengatur sudut rotasi anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


Mendapatkan atau mengatur z-index. Nilai default adalah 0

Properti **z-index** menentukan urutan tumpukan sebuah elemen.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


Mendapatkan atau mengatur warna pena anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


Mendapatkan objek gambar

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


Membandingkan Anotasi Gambar menggunakan metode IEquatable Equals

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | Objek ImageAnnotation untuk dibandingkan dengan objek saat ini. |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Membandingkan Anotasi Gambar menggunakan metode standar object Equals

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| o | java.lang.Object | Objek untuk dibandingkan dengan objek saat ini |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Mengembalikan HashCode dari Anotasi Gambar

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Mengembalikan Instance baru dengan nilai yang sama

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
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
