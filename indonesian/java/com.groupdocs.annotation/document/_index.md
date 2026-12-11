---
title: "Document"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Mewakili properti dokumen"
type: docs
weight: 12
url: /id/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

Mewakili properti dokumen
## Constructors

| Constructor | Deskripsi |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | Menginisialisasi instance baru dari kelas [Document](../../com.groupdocs.annotation/document). |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | Menginisialisasi instance baru dari kelas [Document](../../com.groupdocs.annotation/document). |
## Methods

| Method | Deskripsi |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | Nama dokumen |
| [setName(String value)](#setName-java.lang.String-) | Nama dokumen |
| [getStreamSize()](#getStreamSize--) | Ukuran dokumen |
| [createStream()](#createStream--) | Membuat aliran input Document |
| [getPassword()](#getPassword--) | Kata sandi Document |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | Rotasi Document |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Rotasi Document |
| [getProcessPages()](#getProcessPages--) | Halaman Document |
| [setProcessPages(int value)](#setProcessPages-int-) | Halaman Document |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | Menghasilkan pratinjau halaman dokumen. |
| [getDocumentInfo()](#getDocumentInfo--) | Mendapatkan informasi tentang dokumen - tipe dokumen dan ukuran, jumlah halaman, dll. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | Ubah kualitas gambar dan tambahkan gambar ke dokumen |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


Menginisialisasi instance baru dari kelas [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| stream | java.io.InputStream | Aliran dokumen. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


Menginisialisasi instance baru dari kelas [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| stream | java.io.InputStream | Aliran dokumen. |
| kata sandi | java.lang.String | Kata sandi dokumen. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


Nama dokumen

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Nama dokumen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


Ukuran dokumen

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


Membuat aliran input Document

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


Kata sandi Document

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| value | java.lang.String |  |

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

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


Menghasilkan pratinjau halaman dokumen.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | Opsi pratinjau dokumen |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


Mendapatkan informasi tentang dokumen - tipe dokumen dan ukuran, jumlah halaman, dll.

**Returns:**
[IDocumentInfo](../../com.groupdocs.annotation/idocumentinfo) - 
### close() {#close--}
```
public void close()
```




### addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality) {#addImageToDocument-java.lang.String-java.lang.String-int-int-}
```
public void addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)
```


Ubah kualitas gambar dan tambahkan gambar ke dokumen

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| dataDir | java.lang.String | Tentukan jalur ke file PDF input |
| jpgFileName | java.lang.String | Jalur ke file JPG |
| pageNumber | int | Halaman tempat gambar akan disisipkan |
| imageQuality | int | Atur kualitas gambar dari 1 hingga 100, "1" - adalah resolusi terkecil "100" - adalah resolusi terbesar |

