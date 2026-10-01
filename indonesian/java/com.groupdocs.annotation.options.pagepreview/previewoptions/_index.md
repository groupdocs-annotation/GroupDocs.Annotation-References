---
title: "PreviewOptions"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Mewakili opsi pratinjau dokumen."
type: docs
weight: 11
url: /id/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

Mewakili opsi pratinjau dokumen.
## Constructors

| Constructor | Deskripsi |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Menginisialisasi sebuah instance baru dari kelas [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Menginisialisasi sebuah instance baru dari kelas [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
## Methods

| Method | Deskripsi |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | Delegasi yang mendefinisikan metode untuk membuat aliran pratinjau halaman output. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Delegasi yang mendefinisikan metode untuk membuat aliran pratinjau halaman output. |
| [getReleasePageStream()](#getReleasePageStream--) | Delegasi yang mendefinisikan metode untuk menghapus aliran pratinjau halaman output. |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Delegasi yang mendefinisikan metode untuk menghapus aliran pratinjau halaman output. |
| [getWidth()](#getWidth--) | Lebar pratinjau halaman. |
| [setWidth(int value)](#setWidth-int-) | Lebar pratinjau halaman. |
| [getHeight()](#getHeight--) | Tinggi pratinjau halaman. |
| [setHeight(int value)](#setHeight-int-) | Tinggi pratinjau halaman. |
| [getPageNumbers()](#getPageNumbers--) | Nomor halaman yang akan dipratinjau. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | Nomor halaman yang akan dipratinjau. |
| [getPreviewFormat()](#getPreviewFormat--) | Format gambar pratinjau. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | Format gambar pratinjau. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | Properti yang mengontrol apakah komentar akan dihasilkan pada pratinjau. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | Properti yang mengontrol apakah komentar akan dihasilkan pada pratinjau. |
| [getRenderAnnotations()](#getRenderAnnotations--) | Properti yang mengontrol apakah anotasi akan dihasilkan pada pratinjau. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | Properti yang mengontrol apakah anotasi akan dihasilkan pada pratinjau. |
| [getWorksheetColumns()](#getWorksheetColumns--) | Kolom lembar kerja yang akan dihasilkan. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | Kolom lembar kerja yang akan dihasilkan. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


Menginisialisasi sebuah instance baru dari kelas [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegasi yang mendefinisikan metode untuk membuat aliran pratinjau halaman output. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


Menginisialisasi sebuah instance baru dari kelas [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegasi yang mendefinisikan metode untuk membuat aliran pratinjau halaman output. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | Delegasi yang mendefinisikan metode untuk melepaskan aliran pratinjau halaman output. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


Delegasi yang mendefinisikan metode untuk membuat aliran pratinjau halaman output.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


Delegasi yang mendefinisikan metode untuk membuat aliran pratinjau halaman output.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


Delegasi yang mendefinisikan metode untuk menghapus aliran pratinjau halaman output.

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


Delegasi yang mendefinisikan metode untuk menghapus aliran pratinjau halaman output.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Lebar pratinjau halaman.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Lebar pratinjau halaman.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Tinggi pratinjau halaman.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Tinggi pratinjau halaman.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


Nomor halaman yang akan dipratinjau.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


Nomor halaman yang akan dipratinjau.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


Format gambar pratinjau.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


Format gambar pratinjau.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | int |  |

### getResolution() {#getResolution--}
```
public int getResolution()
```




**Returns:**
int
### setResolution(int value) {#setResolution-int-}
```
public void setResolution(int value)
```




**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


Properti yang mengontrol apakah komentar akan dihasilkan pada pratinjau. Status Default - true. Sekarang hanya didukung dalam dokumen MS Word.

**Returns:**
boolean -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


Properti yang mengontrol apakah komentar akan dihasilkan pada pratinjau. Status Default - true. Sekarang hanya didukung dalam dokumen MS Word.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


Properti yang mengontrol apakah anotasi akan dihasilkan pada pratinjau. Status Default - true.

**Returns:**
boolean -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


Properti yang mengontrol apakah anotasi akan dihasilkan pada pratinjau. Status Default - true.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


Kolom lembar kerja yang akan dihasilkan. Generasi berlangsung dalam urutan yang ditentukan.

**Returns:**
java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> -
### getWorksheetColumnsInternal() {#getWorksheetColumnsInternal--}
```
public System.Collections.Generic.List<WorksheetColumnsRange> getWorksheetColumnsInternal()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange>
### setWorksheetColumns(List<WorksheetColumnsRange> value) {#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public final void setWorksheetColumns(List<WorksheetColumnsRange> value)
```


Kolom lembar kerja yang akan dihasilkan. Generasi berlangsung dalam urutan yang ditentukan.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

