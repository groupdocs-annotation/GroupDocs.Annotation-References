---
title: "PreviewOptions"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Vertegenwoordigt documentpreview‑opties."
type: docs
weight: 11
url: /nl/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

Vertegenwoordigt documentpreview‑opties.
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Initialiseert een nieuw exemplaar van de [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) klasse. |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Initialiseert een nieuw exemplaar van de [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) klasse. |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | Delegate die de methode definieert om een uitvoer-pagina-previewstream te creëren. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Delegate die de methode definieert om een uitvoer-pagina-previewstream te creëren. |
| [getReleasePageStream()](#getReleasePageStream--) | Delegate die de methode definieert om een uitvoer-pagina-previewstream te verwijderen. |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Delegate die de methode definieert om een uitvoer-pagina-previewstream te verwijderen. |
| [getWidth()](#getWidth--) | Breedte van de pagina-preview. |
| [setWidth(int value)](#setWidth-int-) | Breedte van de pagina-preview. |
| [getHeight()](#getHeight--) | Hoogte van de pagina-preview. |
| [setHeight(int value)](#setHeight-int-) | Hoogte van de pagina-preview. |
| [getPageNumbers()](#getPageNumbers--) | Paginanummers die worden gepreviewd. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | Paginanummers die worden gepreviewd. |
| [getPreviewFormat()](#getPreviewFormat--) | Preview-afbeeldingsformaat. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | Preview-afbeeldingsformaat. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | De eigenschap die bepaalt of opmerkingen worden gegenereerd in de preview. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | De eigenschap die bepaalt of opmerkingen worden gegenereerd in de preview. |
| [getRenderAnnotations()](#getRenderAnnotations--) | De eigenschap die bepaalt of annotaties worden gegenereerd in de preview. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | De eigenschap die bepaalt of annotaties worden gegenereerd in de preview. |
| [getWorksheetColumns()](#getWorksheetColumns--) | Werkbladkolommen om te genereren. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | Werkbladkolommen om te genereren. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


Initialiseert een nieuw exemplaar van de [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) klasse.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegate die de methode definieert om een uitvoer-pagina-previewstream te creëren. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


Initialiseert een nieuw exemplaar van de [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) klasse.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegate die de methode definieert om een uitvoer-pagina-previewstream te creëren. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | Delegate die de methode definieert om een uitvoer-pagina-previewstream vrij te geven. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


Delegate die de methode definieert om een uitvoer-pagina-previewstream te creëren.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


Delegate die de methode definieert om een uitvoer-pagina-previewstream te creëren.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


Delegate die de methode definieert om een uitvoer-pagina-previewstream te verwijderen.

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


Delegate die de methode definieert om een uitvoer-pagina-previewstream te verwijderen.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Breedte van de pagina-preview.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Breedte van de pagina-preview.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Hoogte van de pagina-preview.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Hoogte van de pagina-preview.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


Paginanummers die worden gepreviewd.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


Paginanummers die worden gepreviewd.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


Preview-afbeeldingsformaat.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


Preview-afbeeldingsformaat.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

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
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


De eigenschap die bepaalt of opmerkingen worden gegenereerd in de preview. Standaardstatus - true. Nu alleen ondersteund in MS Word-document.

**Returns:**
boolean -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


De eigenschap die bepaalt of opmerkingen worden gegenereerd in de preview. Standaardstatus - true. Nu alleen ondersteund in MS Word-document.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


De eigenschap die bepaalt of annotaties worden gegenereerd in de preview. Standaardstatus - true.

**Returns:**
boolean -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


De eigenschap die bepaalt of annotaties worden gegenereerd in de preview. Standaardstatus - true.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


Werkbladkolommen om te genereren. Generatie verloopt in de opgegeven volgorde.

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


Werkbladkolommen om te genereren. Generatie verloopt in de opgegeven volgorde.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

