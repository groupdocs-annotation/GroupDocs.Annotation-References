---
title: "PreviewOptions"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt Dokumentvorschau-Optionen dar."
type: docs
weight: 11
url: /de/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

Stellt Dokumentvorschau-Optionen dar.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Initialisiert eine neue Instanz der Klasse [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Initialisiert eine neue Instanz der Klasse [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | Delegat, der die Methode zum Erstellen des Ausgabeseitenvorschau-Streams definiert. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Delegat, der die Methode zum Erstellen des Ausgabeseitenvorschau-Streams definiert. |
| [getReleasePageStream()](#getReleasePageStream--) | Delegat, der die Methode zum Entfernen des Ausgabeseitenvorschau-Streams definiert. |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Delegat, der die Methode zum Entfernen des Ausgabeseitenvorschau-Streams definiert. |
| [getWidth()](#getWidth--) | Breite der Seitenvorschau. |
| [setWidth(int value)](#setWidth-int-) | Breite der Seitenvorschau. |
| [getHeight()](#getHeight--) | Höhe der Seitenvorschau. |
| [setHeight(int value)](#setHeight-int-) | Höhe der Seitenvorschau. |
| [getPageNumbers()](#getPageNumbers--) | Seitennummern, die in der Vorschau angezeigt werden. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | Seitennummern, die in der Vorschau angezeigt werden. |
| [getPreviewFormat()](#getPreviewFormat--) | Bildformat der Vorschau. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | Bildformat der Vorschau. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | Die Eigenschaft, die steuert, ob Kommentare in der Vorschau erzeugt werden. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | Die Eigenschaft, die steuert, ob Kommentare in der Vorschau erzeugt werden. |
| [getRenderAnnotations()](#getRenderAnnotations--) | Die Eigenschaft, die steuert, ob Anmerkungen in der Vorschau erzeugt werden. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | Die Eigenschaft, die steuert, ob Anmerkungen in der Vorschau erzeugt werden. |
| [getWorksheetColumns()](#getWorksheetColumns--) | Arbeitsblattspalten, die generiert werden sollen. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | Arbeitsblattspalten, die generiert werden sollen. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


Initialisiert eine neue Instanz der Klasse [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegat, der die Methode zum Erstellen des Ausgabeseitenvorschau-Streams definiert. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


Initialisiert eine neue Instanz der Klasse [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegat, der die Methode zum Erstellen des Ausgabeseitenvorschau-Streams definiert. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | Delegat, der die Methode zum Freigeben des Ausgabeseitenvorschau-Streams definiert. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


Delegat, der die Methode zum Erstellen des Ausgabeseitenvorschau-Streams definiert.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


Delegat, der die Methode zum Erstellen des Ausgabeseitenvorschau-Streams definiert.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


Delegat, der die Methode zum Entfernen des Ausgabeseitenvorschau-Streams definiert.

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


Delegat, der die Methode zum Entfernen des Ausgabeseitenvorschau-Streams definiert.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Breite der Seitenvorschau.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Breite der Seitenvorschau.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Höhe der Seitenvorschau.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Höhe der Seitenvorschau.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


Seitennummern, die in der Vorschau angezeigt werden.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


Seitennummern, die in der Vorschau angezeigt werden.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


Bildformat der Vorschau.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


Bildformat der Vorschau.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


Die Eigenschaft, die steuert, ob Kommentare in der Vorschau erzeugt werden. Standardwert - true. Jetzt nur in MS Word-Dokumenten unterstützt.

**Returns:**
boolean -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


Die Eigenschaft, die steuert, ob Kommentare in der Vorschau erzeugt werden. Standardwert - true. Jetzt nur in MS Word-Dokumenten unterstützt.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


Die Eigenschaft, die steuert, ob Anmerkungen in der Vorschau erzeugt werden. Standardwert - true.

**Returns:**
boolean -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


Die Eigenschaft, die steuert, ob Anmerkungen in der Vorschau erzeugt werden. Standardwert - true.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


Arbeitsblattspalten, die generiert werden sollen. Die Generierung erfolgt in der angegebenen Reihenfolge.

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


Arbeitsblattspalten, die generiert werden sollen. Die Generierung erfolgt in der angegebenen Reihenfolge.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

