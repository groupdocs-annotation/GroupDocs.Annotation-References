---
title: "Dokument"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar dokumentegenskaper"
type: docs
weight: 12
url: /sv/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

Representerar dokumentegenskaper
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | Initierar en ny instans av [Document](../../com.groupdocs.annotation/document)-klassen. |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | Initierar en ny instans av [Document](../../com.groupdocs.annotation/document)-klassen. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | Dokumentnamn |
| [setName(String value)](#setName-java.lang.String-) | Dokumentnamn |
| [getStreamSize()](#getStreamSize--) | Dokumentstorlek |
| [createStream()](#createStream--) | Skapar Document inmatningsström |
| [getPassword()](#getPassword--) | Document-lösenord |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | Document-rotation |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Document-rotation |
| [getProcessPages()](#getProcessPages--) | Document-sidor |
| [setProcessPages(int value)](#setProcessPages-int-) | Document-sidor |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | Genererar förhandsgranskning av dokumentets sidor. |
| [getDocumentInfo()](#getDocumentInfo--) | Hämtar information om dokumentet - dokumenttyp och storlek, sidantal osv. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | Ändra bildkvalitet och lägg till bild i dokumentet |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


Initierar en ny instans av [Document](../../com.groupdocs.annotation/document)-klassen.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | java.io.InputStream | Dokumentströmmen. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


Initierar en ny instans av [Document](../../com.groupdocs.annotation/document)-klassen.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| stream | java.io.InputStream | Dokumentströmmen. |
| lösenord | java.lang.String | Dokumentets lösenord. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


Dokumentnamn

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Dokumentnamn

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


Dokumentstorlek

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


Skapar Document inmatningsström

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


Document-lösenord

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Document-rotation

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Document-rotation

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Document-sidor

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Document-sidor

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


Genererar förhandsgranskning av dokumentets sidor.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | Alternativ för dokumentförhandsgranskning |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


Hämtar information om dokumentet - dokumenttyp och storlek, sidantal osv.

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


Ändra bildkvalitet och lägg till bild i dokumentet

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| dataDir | java.lang.String | Ange sökvägen till inmatnings-PDF-filen |
| jpgFileName | java.lang.String | Sökvägen till JPG-filen |
| pageNumber | int | Sida där bilden kommer att infogas |
| imageQuality | int | Ställ in bildkvalitet från 1 till 100, "1" - är den lägsta upplösningen "100" - är den högsta |

