---
title: "Document"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Geeft documenteigenschappen weer"
type: docs
weight: 12
url: /nl/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

Geeft documenteigenschappen weer
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | Initialiseert een nieuw exemplaar van de [Document](../../com.groupdocs.annotation/document) klasse. |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | Initialiseert een nieuw exemplaar van de [Document](../../com.groupdocs.annotation/document) klasse. |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | Documentnaam |
| [setName(String value)](#setName-java.lang.String-) | Documentnaam |
| [getStreamSize()](#getStreamSize--) | Documentgrootte |
| [createStream()](#createStream--) | Maakt Document-invoerstroom |
| [getPassword()](#getPassword--) | Documentwachtwoord |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | Documentrotatie |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Documentrotatie |
| [getProcessPages()](#getProcessPages--) | Documentpagina's |
| [setProcessPages(int value)](#setProcessPages-int-) | Documentpagina's |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | Genereert voorbeeld van documentpagina's. |
| [getDocumentInfo()](#getDocumentInfo--) | Haalt informatie op over het document - documenttype en grootte, paginatelling enz. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | Wijzig de beeldkwaliteit en voeg afbeelding toe aan het document |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


Initialiseert een nieuw exemplaar van de [Document](../../com.groupdocs.annotation/document) klasse.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stroom | java.io.InputStream | De documentstroom. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


Initialiseert een nieuw exemplaar van de [Document](../../com.groupdocs.annotation/document) klasse.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stroom | java.io.InputStream | De documentstroom. |
| wachtwoord | java.lang.String | Het documentwachtwoord. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


Documentnaam

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Documentnaam

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


Documentgrootte

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


Maakt Document-invoerstroom

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


Documentwachtwoord

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.String |  |

### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Documentrotatie

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Documentrotatie

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Documentpagina's

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Documentpagina's

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


Genereert voorbeeld van documentpagina's.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | De voorbeeldopties voor het document |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


Haalt informatie op over het document - documenttype en grootte, paginatelling enz.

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


Wijzig de beeldkwaliteit en voeg afbeelding toe aan het document

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| dataDir | java.lang.String | Geef het pad op naar het invoer‑PDF‑bestand |
| jpgFileName | java.lang.String | Het pad naar het JPG‑bestand |
| pageNumber | int | Pagina waarop de afbeelding wordt ingevoegd |
| imageQuality | int | Stel de beeldkwaliteit in van 1 tot 100, "1" - is de laagste resolutie, "100" - is de hoogste |

