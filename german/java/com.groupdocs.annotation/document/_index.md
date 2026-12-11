---
title: "Dokument"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt Dokumenteigenschaften dar"
type: docs
weight: 12
url: /de/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

Stellt Dokumenteigenschaften dar
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | Initialisiert eine neue Instanz der Klasse [Document](../../com.groupdocs.annotation/document). |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | Initialisiert eine neue Instanz der Klasse [Document](../../com.groupdocs.annotation/document). |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | Dokumentname |
| [setName(String value)](#setName-java.lang.String-) | Dokumentname |
| [getStreamSize()](#getStreamSize--) | Dokumentgröße |
| [createStream()](#createStream--) | Erstellt einen Dokument-Eingabestream |
| [getPassword()](#getPassword--) | Dokumentpasswort |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | Dokumentrotation |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Dokumentrotation |
| [getProcessPages()](#getProcessPages--) | Dokumentseiten |
| [setProcessPages(int value)](#setProcessPages-int-) | Dokumentseiten |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | Erstellt eine Vorschau der Dokumentseiten. |
| [getDocumentInfo()](#getDocumentInfo--) | Ruft Informationen über das Dokument ab - Dokumenttyp und Größe, Seitenanzahl usw. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | Bildqualität ändern und Bild zum Dokument hinzufügen |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


Initialisiert eine neue Instanz der Klasse [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Datenstrom | java.io.InputStream | Der Dokumenten-Stream. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


Initialisiert eine neue Instanz der Klasse [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Datenstrom | java.io.InputStream | Der Dokumenten-Stream. |
| Passwort | java.lang.String | Das Dokumentenpasswort. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


Dokumentname

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Dokumentname

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


Dokumentgröße

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


Erstellt einen Dokument-Eingabestream

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


Dokumentpasswort

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Dokumentrotation

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Dokumentrotation

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Dokumentseiten

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Dokumentseiten

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


Erstellt eine Vorschau der Dokumentseiten.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | Die Optionen für die Dokumentvorschau |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


Ruft Informationen über das Dokument ab - Dokumenttyp und Größe, Seitenanzahl usw.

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


Bildqualität ändern und Bild zum Dokument hinzufügen

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| dataDir | java.lang.String | Geben Sie den Pfad zur Eingabe-PDF-Datei an |
| jpgFileName | java.lang.String | Der Pfad zur JPG-Datei |
| pageNumber | int | Seite, auf der das Bild eingefügt wird |
| imageQuality | int | Setzen Sie die Bildqualität von 1 bis 100, "1" - ist die kleinste Auflösung, "100" - ist die größte |

