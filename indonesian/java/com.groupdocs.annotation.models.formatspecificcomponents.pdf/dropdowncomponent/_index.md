---
title: "DropdownComponent"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Mewakili properti komponen dropdown"
type: docs
weight: 12
url: /id/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

Mewakili properti komponen dropdown

--------------------

 **Learn more** 

 *  
 *  
## Constructors

| Constructor | Deskripsi |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | Menginisialisasi instance baru dari kelas [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Methods

| Method | Deskripsi |
| --- | --- |
| [getOptions()](#getOptions--) | Daftar opsi (item dropdown) yang akan ditampilkan ketika komponen diklik |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | Daftar opsi (item dropdown) yang akan ditampilkan ketika komponen diklik |
| [getSelectedOption()](#getSelectedOption--) | Jumlah opsi yang dipilih secara default |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | Jumlah opsi yang dipilih secara default |
| [getPlaceholder()](#getPlaceholder--) | Teks yang ditampilkan ketika belum ada opsi yang dipilih |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | Teks yang ditampilkan ketika belum ada opsi yang dipilih |
| [getBox()](#getBox--) | Mendapatkan atau mengatur posisi komponen |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Mendapatkan atau mengatur posisi komponen |
| [getPenColor()](#getPenColor--) | Mendapatkan atau mengatur warna pena komponen |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Mendapatkan atau mengatur warna pena komponen |
| [getPenStyle()](#getPenStyle--) | Mendapatkan atau mengatur gaya pena komponen |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | Mendapatkan atau mengatur gaya pena komponen |
| [getPenWidth()](#getPenWidth--) | Mendapatkan atau mengatur lebar pena komponen |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | Mendapatkan atau mengatur lebar pena komponen |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | Membandingkan komponen Dropdown menggunakan metode IEquatable Equals |
| [equals(Object obj)](#equals-java.lang.Object-) | Membandingkan Komponen Dropdown menggunakan metode standar object Equals |
| [hashCode()](#hashCode--) | Mengembalikan HashCode dari Komponen Dropdown |
| [deepClone()](#deepClone--) | Mengembalikan Instance baru dengan nilai yang sama |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


Menginisialisasi instance baru dari kelas [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


Daftar opsi (item dropdown) yang akan ditampilkan ketika komponen diklik

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


Daftar opsi (item dropdown) yang akan ditampilkan ketika komponen diklik

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


Jumlah opsi yang dipilih secara default

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


Jumlah opsi yang dipilih secara default

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


Teks yang ditampilkan ketika belum ada opsi yang dipilih

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


Teks yang ditampilkan ketika belum ada opsi yang dipilih

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.String |  |

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Mendapatkan atau mengatur posisi komponen

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Mendapatkan atau mengatur posisi komponen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Mendapatkan atau mengatur warna pena komponen

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Mendapatkan atau mengatur warna pena komponen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


Mendapatkan atau mengatur gaya pena komponen

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


Mendapatkan atau mengatur gaya pena komponen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


Mendapatkan atau mengatur lebar pena komponen

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


Mendapatkan atau mengatur lebar pena komponen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


Membandingkan komponen Dropdown menggunakan metode IEquatable Equals

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | Objek DropdownComponent untuk dibandingkan dengan objek saat ini |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Membandingkan Komponen Dropdown menggunakan metode standar object Equals

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| obj | java.lang.Object | Objek untuk dibandingkan dengan objek saat ini |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Mengembalikan HashCode dari Komponen Dropdown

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
