---
title: "PreviewOptions"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar dokumentförhandsgranskningsalternativ."
type: docs
weight: 11
url: /sv/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

Representerar dokumentförhandsgranskningsalternativ.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Initierar en ny instans av klassen [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Initierar en ny instans av klassen [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | Delegat som definierar metod för att skapa utdata sidförhandsgranskningsström. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Delegat som definierar metod för att skapa utdata sidförhandsgranskningsström. |
| [getReleasePageStream()](#getReleasePageStream--) | Delegat som definierar metod för att ta bort utdata sidförhandsgranskningsström. |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Delegat som definierar metod för att ta bort utdata sidförhandsgranskningsström. |
| [getWidth()](#getWidth--) | Sidförhandsgranskningsbredd. |
| [setWidth(int value)](#setWidth-int-) | Sidförhandsgranskningsbredd. |
| [getHeight()](#getHeight--) | Sidförhandsgranskningshöjd. |
| [setHeight(int value)](#setHeight-int-) | Sidförhandsgranskningshöjd. |
| [getPageNumbers()](#getPageNumbers--) | Sidnummer som kommer att förhandsgranskas. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | Sidnummer som kommer att förhandsgranskas. |
| [getPreviewFormat()](#getPreviewFormat--) | Förhandsgranskningsbildformat. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | Förhandsgranskningsbildformat. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | Egenskapen som styr om kommentarer ska genereras i förhandsgranskningen. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | Egenskapen som styr om kommentarer ska genereras i förhandsgranskningen. |
| [getRenderAnnotations()](#getRenderAnnotations--) | Egenskapen som styr om annotationer ska genereras i förhandsgranskningen. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | Egenskapen som styr om annotationer ska genereras i förhandsgranskningen. |
| [getWorksheetColumns()](#getWorksheetColumns--) | Arbetsblads kolumner att generera. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | Arbetsblads kolumner att generera. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


Initierar en ny instans av klassen [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegat som definierar metod för att skapa utdata sidförhandsgranskningsström. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


Initierar en ny instans av klassen [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegat som definierar metod för att skapa utdata sidförhandsgranskningsström. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | Delegat som definierar metod för att frigöra utdata sidförhandsgranskningsström. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


Delegat som definierar metod för att skapa utdata sidförhandsgranskningsström.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


Delegat som definierar metod för att skapa utdata sidförhandsgranskningsström.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


Delegat som definierar metod för att ta bort utdata sidförhandsgranskningsström.

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


Delegat som definierar metod för att ta bort utdata sidförhandsgranskningsström.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Sidförhandsgranskningsbredd.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Sidförhandsgranskningsbredd.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Sidförhandsgranskningshöjd.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Sidförhandsgranskningshöjd.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


Sidnummer som kommer att förhandsgranskas.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


Sidnummer som kommer att förhandsgranskas.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


Förhandsgranskningsbildformat.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


Förhandsgranskningsbildformat.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


Egenskapen som styr om kommentarer ska genereras i förhandsgranskningen. Standardläge - true. Stöds nu endast i MS Word-dokument.

**Returns:**
boolean -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


Egenskapen som styr om kommentarer ska genereras i förhandsgranskningen. Standardläge - true. Stöds nu endast i MS Word-dokument.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


Egenskapen som styr om annotationer ska genereras i förhandsgranskningen. Standardläge - true.

**Returns:**
boolean -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


Egenskapen som styr om annotationer ska genereras i förhandsgranskningen. Standardläge - true.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


Arbetsblads kolumner att generera. Genereringen sker i angiven ordning.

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


Arbetsblads kolumner att generera. Genereringen sker i angiven ordning.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

