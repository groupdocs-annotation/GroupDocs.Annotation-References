---
title: "PreviewOptions"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta le opzioni di anteprima del documento."
type: docs
weight: 11
url: /it/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

Rappresenta le opzioni di anteprima del documento.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Inizializza una nuova istanza della classe [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Inizializza una nuova istanza della classe [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | Delegato che definisce il metodo per creare lo stream di anteprima della pagina di output. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Delegato che definisce il metodo per creare lo stream di anteprima della pagina di output. |
| [getReleasePageStream()](#getReleasePageStream--) | Delegato che definisce il metodo per rimuovere lo stream di anteprima della pagina di output. |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Delegato che definisce il metodo per rimuovere lo stream di anteprima della pagina di output. |
| [getWidth()](#getWidth--) | Larghezza dell'anteprima della pagina. |
| [setWidth(int value)](#setWidth-int-) | Larghezza dell'anteprima della pagina. |
| [getHeight()](#getHeight--) | Altezza dell'anteprima della pagina. |
| [setHeight(int value)](#setHeight-int-) | Altezza dell'anteprima della pagina. |
| [getPageNumbers()](#getPageNumbers--) | Numeri di pagina che verranno visualizzati in anteprima. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | Numeri di pagina che verranno visualizzati in anteprima. |
| [getPreviewFormat()](#getPreviewFormat--) | Formato immagine dell'anteprima. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | Formato immagine dell'anteprima. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | La proprietà che controlla se i commenti verranno generati nell'anteprima. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | La proprietà che controlla se i commenti verranno generati nell'anteprima. |
| [getRenderAnnotations()](#getRenderAnnotations--) | La proprietà che controlla se le annotazioni verranno generate nell'anteprima. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | La proprietà che controlla se le annotazioni verranno generate nell'anteprima. |
| [getWorksheetColumns()](#getWorksheetColumns--) | Colonne del foglio di lavoro da generare. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | Colonne del foglio di lavoro da generare. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


Inizializza una nuova istanza della classe [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegato che definisce il metodo per creare lo stream di anteprima della pagina di output. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


Inizializza una nuova istanza della classe [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegato che definisce il metodo per creare lo stream di anteprima della pagina di output. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | Delegato che definisce il metodo per rilasciare lo stream di anteprima della pagina di output. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


Delegato che definisce il metodo per creare lo stream di anteprima della pagina di output.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


Delegato che definisce il metodo per creare lo stream di anteprima della pagina di output.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


Delegato che definisce il metodo per rimuovere lo stream di anteprima della pagina di output.

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


Delegato che definisce il metodo per rimuovere lo stream di anteprima della pagina di output.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Larghezza dell'anteprima della pagina.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Larghezza dell'anteprima della pagina.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Altezza dell'anteprima della pagina.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Altezza dell'anteprima della pagina.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


Numeri di pagina che verranno visualizzati in anteprima.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


Numeri di pagina che verranno visualizzati in anteprima.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


Formato immagine dell'anteprima.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


Formato immagine dell'anteprima.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


La proprietà che controlla se i commenti verranno generati nell'anteprima. Stato predefinito - true. Ora supportato solo nei documenti MS Word.

**Returns:**
boolean -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


La proprietà che controlla se i commenti verranno generati nell'anteprima. Stato predefinito - true. Ora supportato solo nei documenti MS Word.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


La proprietà che controlla se le annotazioni verranno generate nell'anteprima. Stato predefinito - true.

**Returns:**
boolean -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


La proprietà che controlla se le annotazioni verranno generate nell'anteprima. Stato predefinito - true.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


Colonne del foglio di lavoro da generare. La generazione procede nell'ordine specificato.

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


Colonne del foglio di lavoro da generare. La generazione procede nell'ordine specificato.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

