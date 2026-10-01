---
title: "Documento"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa las propiedades del documento"
type: docs
weight: 12
url: /es/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

Representa las propiedades del documento
## Constructores

| Constructor | Descripción |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | Inicializa una nueva instancia de la clase [Document](../../com.groupdocs.annotation/document). |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | Inicializa una nueva instancia de la clase [Document](../../com.groupdocs.annotation/document). |
## Métodos

| Método | Descripción |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | Nombre del documento |
| [setName(String value)](#setName-java.lang.String-) | Nombre del documento |
| [getStreamSize()](#getStreamSize--) | Tamaño del documento |
| [createStream()](#createStream--) | Crea el flujo de entrada del Documento |
| [getPassword()](#getPassword--) | Contraseña del documento |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | Rotación del documento |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Rotación del documento |
| [getProcessPages()](#getProcessPages--) | Páginas del documento |
| [setProcessPages(int value)](#setProcessPages-int-) | Páginas del documento |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | Genera una vista previa de las páginas del documento. |
| [getDocumentInfo()](#getDocumentInfo--) | Obtiene información sobre el documento - tipo de documento y tamaño, número de páginas, etc. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | Cambiar la calidad de la imagen y agregar la imagen al documento |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


Inicializa una nueva instancia de la clase [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| flujo | java.io.InputStream | El flujo del documento. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


Inicializa una nueva instancia de la clase [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| flujo | java.io.InputStream | El flujo del documento. |
| contraseña | java.lang.String | La contraseña del documento. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


Nombre del documento

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Nombre del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


Tamaño del documento

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


Crea el flujo de entrada del Documento

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


Contraseña del documento

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.String |  |

### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Rotación del documento

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Rotación del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Páginas del documento

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Páginas del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int |  |

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


Genera una vista previa de las páginas del documento.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | Las opciones de vista previa del documento |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


Obtiene información sobre el documento - tipo de documento y tamaño, número de páginas, etc.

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


Cambiar la calidad de la imagen y agregar la imagen al documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| dataDir | java.lang.String | Especifique la ruta al archivo PDF de entrada |
| jpgFileName | java.lang.String | La ruta al archivo JPG |
| pageNumber | int | Página donde se insertará la imagen |
| imageQuality | int | Establezca la calidad de la imagen de 1 a 100, \"1\" - es la resolución más baja \"100\" - es la más alta |

