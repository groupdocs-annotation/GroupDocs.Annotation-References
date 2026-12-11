---
title: "Document"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente les propriétés du document"
type: docs
weight: 12
url: /fr/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

Représente les propriétés du document
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | Initialise une nouvelle instance de la classe [Document](../../com.groupdocs.annotation/document). |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | Initialise une nouvelle instance de la classe [Document](../../com.groupdocs.annotation/document). |
## Méthodes

| Méthode | Description |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | Nom du document |
| [setName(String value)](#setName-java.lang.String-) | Nom du document |
| [getStreamSize()](#getStreamSize--) | Taille du document |
| [createStream()](#createStream--) | Crée le flux d'entrée du Document |
| [getPassword()](#getPassword--) | Mot de passe du Document |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | Rotation du Document |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Rotation du Document |
| [getProcessPages()](#getProcessPages--) | Pages du Document |
| [setProcessPages(int value)](#setProcessPages-int-) | Pages du Document |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | Génère un aperçu des pages du document. |
| [getDocumentInfo()](#getDocumentInfo--) | Obtient des informations sur le document - type de document et taille, nombre de pages, etc. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | Modifiez la qualité de l'image et ajoutez l'image au document |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


Initialise une nouvelle instance de la classe [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| flux | java.io.InputStream | Le flux du document. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


Initialise une nouvelle instance de la classe [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| flux | java.io.InputStream | Le flux du document. |
| mot de passe | java.lang.String | Le mot de passe du document. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


Nom du document

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Nom du document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


Taille du document

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


Crée le flux d'entrée du Document

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


Mot de passe du Document

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Rotation du Document

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Rotation du Document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Pages du Document

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Pages du Document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | int |  |

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


Génère un aperçu des pages du document.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | Les options d'aperçu du document |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


Obtient des informations sur le document - type de document et taille, nombre de pages, etc.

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


Modifiez la qualité de l'image et ajoutez l'image au document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| dataDir | java.lang.String | Spécifiez le chemin du fichier PDF d'entrée |
| jpgFileName | java.lang.String | Le chemin du fichier JPG |
| pageNumber | int | Page où l'image sera insérée |
| imageQuality | int | Définissez la qualité de l'image de 1 à 100, "1" - est la résolution la plus petite "100" - est la plus grande |

