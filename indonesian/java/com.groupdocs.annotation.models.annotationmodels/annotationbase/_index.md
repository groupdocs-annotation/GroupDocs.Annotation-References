---
title: "AnnotationBase"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Kelas dasar untuk semua tipe anotasi"
type: docs
weight: 10
url: /id/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

Kelas dasar untuk semua tipe anotasi
## Constructors

| Constructor | Deskripsi |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## Methods

| Method | Deskripsi |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | Mendapatkan atau mengatur pengidentifikasi unik anotasi |
| [setId(int value)](#setId-int-) | Mendapatkan atau mengatur pengidentifikasi unik anotasi |
| [getCreatedOn()](#getCreatedOn--) | Mendapatkan atau mengatur tanggal pembuatan anotasi |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | Mendapatkan atau mengatur tanggal pembuatan anotasi |
| [getMessage()](#getMessage--) | Mendapatkan atau mengatur pesan anotasi |
| [setMessage(String value)](#setMessage-java.lang.String-) | Mendapatkan atau mengatur pesan anotasi |
| [getPageNumber()](#getPageNumber--) | Mendapatkan atau mengatur nomor halaman yang akan dianotasi |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | Mendapatkan atau mengatur nomor halaman yang akan dianotasi |
| [getReplies()](#getReplies--) | Mewakili koleksi balasan anotasi |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | Mewakili koleksi balasan anotasi |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | Status teks sebelum anotasi |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | Status teks sebelum anotasi |
| [getType()](#getType--) | Mendapatkan atau mengatur tipe anotasi |
| [setType(int value)](#setType-int-) | Mendapatkan atau mengatur tipe anotasi |
| [getUser()](#getUser--) | Mendapatkan atau mengatur pembuat anotasi |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Mendapatkan atau mengatur pembuat anotasi |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Membandingkan Anotasi Dasar menggunakan metode IEquatable Equals |
| [equals(Object obj)](#equals-java.lang.Object-) | Membandingkan Base Annotations menggunakan metode Equals objek standar |
| [hashCode()](#hashCode--) | Mengembalikan HashCode dari Properti Message, PageNumber, dan Type pada AnnotationBase |
| [deepClone()](#deepClone--) | Mengembalikan Instance baru dengan nilai yang sama |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AnnotationBase() {#AnnotationBase--}
```
public AnnotationBase()
```


### getCounter() {#getCounter--}
```
public static int getCounter()
```




**Returns:**
int
### setCounter(int counter) {#setCounter-int-}
```
public static void setCounter(int counter)
```




**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| penghitung | int |  |

### getId() {#getId--}
```
public final int getId()
```


Mendapatkan atau mengatur pengidentifikasi unik anotasi

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Mendapatkan atau mengatur pengidentifikasi unik anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


Mendapatkan atau mengatur tanggal pembuatan anotasi

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


Mendapatkan atau mengatur tanggal pembuatan anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


Mendapatkan atau mengatur pesan anotasi

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


Mendapatkan atau mengatur pesan anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


Mendapatkan atau mengatur nomor halaman yang akan dianotasi

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


Mendapatkan atau mengatur nomor halaman yang akan dianotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


Mewakili koleksi balasan anotasi

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


Mewakili koleksi balasan anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


Status teks sebelum anotasi

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


Status teks sebelum anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


Mendapatkan atau mengatur tipe anotasi

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


Mendapatkan atau mengatur tipe anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Mendapatkan atau mengatur pembuat anotasi

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Mendapatkan atau mengatur pembuat anotasi

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


Membandingkan Anotasi Dasar menggunakan metode IEquatable Equals

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Objek AnnotationBase untuk dibandingkan dengan objek saat ini |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Membandingkan Base Annotations menggunakan metode Equals objek standar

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


Mengembalikan HashCode dari Properti Message, PageNumber, dan Type pada AnnotationBase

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
