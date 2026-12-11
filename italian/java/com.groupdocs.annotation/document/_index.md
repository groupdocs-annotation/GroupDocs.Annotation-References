---
title: "Documento"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta le proprietà del documento"
type: docs
weight: 12
url: /it/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

Rappresenta le proprietà del documento
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | Inizializza una nuova istanza della classe [Document](../../com.groupdocs.annotation/document). |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | Inizializza una nuova istanza della classe [Document](../../com.groupdocs.annotation/document). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | Nome del documento |
| [setName(String value)](#setName-java.lang.String-) | Nome del documento |
| [getStreamSize()](#getStreamSize--) | Dimensione del documento |
| [createStream()](#createStream--) | Crea lo stream di input Document |
| [getPassword()](#getPassword--) | Password del documento |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | Rotazione del documento |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Rotazione del documento |
| [getProcessPages()](#getProcessPages--) | Pagine del documento |
| [setProcessPages(int value)](#setProcessPages-int-) | Pagine del documento |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | Genera l'anteprima delle pagine del documento. |
| [getDocumentInfo()](#getDocumentInfo--) | Ottiene informazioni sul documento - tipo di documento e dimensione, conteggio pagine ecc. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | Modifica la qualità dell'immagine e aggiungi l'immagine al documento |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


Inizializza una nuova istanza della classe [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| flusso | java.io.InputStream | Il flusso del documento. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


Inizializza una nuova istanza della classe [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| flusso | java.io.InputStream | Il flusso del documento. |
| password | java.lang.String | La password del documento. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


Nome del documento

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Nome del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


Dimensione del documento

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


Crea lo stream di input Document

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


Password del documento

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Rotazione del documento

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Rotazione del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Pagine del documento

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Pagine del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


Genera l'anteprima delle pagine del documento.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | Le opzioni di anteprima del documento |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


Ottiene informazioni sul documento - tipo di documento e dimensione, conteggio pagine ecc.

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


Modifica la qualità dell'immagine e aggiungi l'immagine al documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| dataDir | java.lang.String | Specifica il percorso del file PDF di input |
| jpgFileName | java.lang.String | Il percorso del file JPG |
| pageNumber | int | Pagina in cui l'immagine verrà inserita |
| imageQuality | int | Imposta la qualità dell'immagine da 1 a 100, "1" - è la risoluzione più piccola "100" - è la più grande |

