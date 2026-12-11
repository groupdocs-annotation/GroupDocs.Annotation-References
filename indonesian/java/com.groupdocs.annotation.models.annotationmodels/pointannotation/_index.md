---
title: "PointAnnotation"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Mewakili properti anotasi Titik"
type: docs
weight: 18
url: /id/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

Mewakili properti anotasi Titik
## Constructors

| Constructor | Deskripsi |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | Menginisialisasi instance baru dari kelas [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation). |
## Methods

| Method | Deskripsi |
| --- | --- |
| [getBox()](#getBox--) | Mendapatkan atau mengatur posisi anotasi |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Mendapatkan atau mengatur posisi anotasi |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | Membandingkan Anotasi Point menggunakan metode IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | Membandingkan Anotasi Point menggunakan metode Equals objek standar |
| [hashCode()](#hashCode--) | Mengembalikan HashCode dari Anotasi Point |
| [deepClone()](#deepClone--) | Mengembalikan Instance baru dengan nilai yang sama |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


Menginisialisasi instance baru dari kelas [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation).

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

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


Membandingkan Anotasi Point menggunakan metode IEquatable Equals

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | Objek PointAnnotation untuk dibandingkan dengan objek saat ini |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Membandingkan Anotasi Point menggunakan metode Equals objek standar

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


Mengembalikan HashCode dari Anotasi Point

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
