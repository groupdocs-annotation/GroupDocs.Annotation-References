---
title: "Annotator"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Mewakili kelas utama yang mengontrol proses anotasi dokumen."
type: docs
weight: 10
url: /id/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

Mewakili kelas utama yang mengontrol proses anotasi dokumen.
## Constructors

| Constructor | Deskripsi |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | Inisialisasi kelas annotator yang menerima jalur dokumen |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | Inisialisasi kelas annotator yang menerima jalur dokumen |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | Inisialisasi kelas annotator yang menerima jalur dokumen |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Inisialisasi kelas annotator yang menerima jalur dokumen |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | Inisialisasi kelas annotator yang menerima aliran dokumen |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | Inisialisasi kelas annotator yang menerima aliran dokumen |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | Inisialisasi kelas annotator yang menerima aliran dokumen |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Inisialisasi kelas annotator yang menerima aliran inputStream |
## Methods

| Method | Deskripsi |
| --- | --- |
| [getDocument()](#getDocument--) | Document |
| [getRotation()](#getRotation--) | Rotasi Document |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Rotasi Document |
| [getProcessPages()](#getProcessPages--) | Halaman Document |
| [setProcessPages(int value)](#setProcessPages-int-) | Halaman Document |
| [save()](#save--) | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [save(String filePath)](#save-java.lang.String-) | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | Menyimpan outputStream setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [dispose()](#dispose--) | Buang |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Menambahkan anotasi ke dokumen |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Menambahkan kumpulan anotasi ke dokumen. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Memperbarui anotasi dokumen. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Memperbarui kumpulan anotasi dokumen. |
| [remove(int annotationId)](#remove-int-) | Menghapus anotasi dari dokumen berdasarkan Id. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Menghapus anotasi dari dokumen. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | Menghapus kumpulan anotasi dari dokumen berdasarkan id anotasi yang diberikan. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | Menghapus kumpulan anotasi dari dokumen berdasarkan id anotasi yang diberikan. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Menghapus kumpulan anotasi dari dokumen. |
| [get()](#get--) | Mendapatkan kumpulan anotasi dokumen. |
| [getVersionsList()](#getVersionsList--) | Dapatkan versi. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | Dapatkan anotasi dari versi. |
| [get(int type)](#get-int-) | Mendapatkan kumpulan anotasi dokumen berdasarkan tipe anotasi. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | Impor anotasi dari dokumen ke file XML. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | Ekspor anotasi dari dokumen XML. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


Inisialisasi kelas annotator yang menerima jalur dokumen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | filePath | java.lang.String | Jalur file |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


Inisialisasi kelas annotator yang menerima jalur dokumen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| filePath | java.lang.String | Jalur file |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opsi pemuatan |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(String filePath, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, AnnotatorSettings settings)
```


Inisialisasi kelas annotator yang menerima jalur dokumen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| filePath | java.lang.String | Jalur file |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Pengaturan annotator |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


Inisialisasi kelas annotator yang menerima jalur dokumen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| filePath | java.lang.String | Jalur file |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opsi pemuatan |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Pengaturan annotator |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(InputStream inputStream) {#Annotator-java.io.InputStream-}
```
public Annotator(InputStream inputStream)
```


Inisialisasi kelas annotator yang menerima aliran dokumen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | Aliran dokumen |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


Inisialisasi kelas annotator yang menerima aliran dokumen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| inputStream | java.io.InputStream | Aliran dokumen |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opsi pemuatan |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(InputStream inputStream, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, AnnotatorSettings settings)
```


Inisialisasi kelas annotator yang menerima aliran dokumen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| inputStream | java.io.InputStream | Aliran dokumen |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Pengaturan annotator |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


Inisialisasi kelas annotator yang menerima aliran inputStream

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| inputStream | java.io.InputStream | Aliran dokumen |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opsi pemuatan |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Pengaturan annotator |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### getDocument() {#getDocument--}
```
public final Document getDocument()
```


Document

**Returns:**
[Document](../../com.groupdocs.annotation/document) - 
### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Rotasi Document

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Rotasi Document

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Halaman Document

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Halaman Document

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | int |  |

### save() {#save--}
```
public final void save()
```


Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Opsi penyimpanan. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | dokumen | java.io.OutputStream | Aliran keluaran. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | filePath | java.lang.String | Jalur file keluaran. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


Menyimpan outputStream setelah menambahkan, memperbarui, atau menghapus anotasi.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| outputStream | java.io.OutputStream | Aliran keluaran. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Opsi penyimpanan. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| filePath | java.lang.String | Jalur file keluaran. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Opsi penyimpanan. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


Buang

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


Menambahkan anotasi ke dokumen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Anotasi yang akan ditambahkan. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


Menambahkan kumpulan anotasi ke dokumen.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | anotasi | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Daftar anotasi untuk ditambahkan. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


Memperbarui anotasi dokumen.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Anotasi yang akan diperbarui (Id harus disediakan). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


Memperbarui kumpulan anotasi dokumen.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | anotasi | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Daftar anotasi yang akan diatur. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


Menghapus anotasi dari dokumen berdasarkan Id.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | annotationId | int | Id anotasi yang harus dihapus. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


Menghapus anotasi dari dokumen.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Anotasi yang harus dihapus. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


Menghapus kumpulan anotasi dari dokumen berdasarkan id anotasi yang diberikan.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Id anotasi yang harus dihapus. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


Menghapus kumpulan anotasi dari dokumen berdasarkan id anotasi yang diberikan.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | Id anotasi yang harus dihapus. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


Menghapus kumpulan anotasi dari dokumen.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Anotasi yang harus dihapus. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


Mendapatkan kumpulan anotasi dokumen.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Daftar anotasi.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


Dapatkan versi.

**Returns:**
java.util.List<java.lang.Object> - Daftar versi.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


Dapatkan anotasi dari versi.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| versi | java.lang.Object | Kunci versi dari versi yang ingin Anda kembalikan |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Daftar anotasi dari versi tertentu. Jika null akan mengembalikan yang terakhir.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


Mendapatkan kumpulan anotasi dokumen berdasarkan tipe anotasi.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | type | int | Tipe anotasi yang harus dikembalikan. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Daftar anotasi berdasarkan tipe.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


Impor anotasi dari dokumen ke file XML.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | outputPath | java.lang.String | Jalur file keluaran. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


Ekspor anotasi dari dokumen XML.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
|  | filePath | java.lang.String | Jalur file input. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




