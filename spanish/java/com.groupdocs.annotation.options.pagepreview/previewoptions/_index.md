---
title: "PreviewOptions"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa las opciones de vista previa del documento."
type: docs
weight: 11
url: /es/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

Representa las opciones de vista previa del documento.
## Constructores

| Constructor | Descripción |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Inicializa una nueva instancia de la clase [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Inicializa una nueva instancia de la clase [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
## Métodos

| Método | Descripción |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | Delegado que define el método para crear el flujo de vista previa de página de salida. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Delegado que define el método para crear el flujo de vista previa de página de salida. |
| [getReleasePageStream()](#getReleasePageStream--) | Delegado que define el método para eliminar el flujo de vista previa de página de salida. |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Delegado que define el método para eliminar el flujo de vista previa de página de salida. |
| [getWidth()](#getWidth--) | Ancho de la vista previa de página. |
| [setWidth(int value)](#setWidth-int-) | Ancho de la vista previa de página. |
| [getHeight()](#getHeight--) | Altura de la vista previa de página. |
| [setHeight(int value)](#setHeight-int-) | Altura de la vista previa de página. |
| [getPageNumbers()](#getPageNumbers--) | Números de página que se previsualizarán. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | Números de página que se previsualizarán. |
| [getPreviewFormat()](#getPreviewFormat--) | Formato de imagen de vista previa. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | Formato de imagen de vista previa. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | La propiedad que controla si los comentarios se generarán en la vista previa. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | La propiedad que controla si los comentarios se generarán en la vista previa. |
| [getRenderAnnotations()](#getRenderAnnotations--) | La propiedad que controla si las anotaciones se generarán en la vista previa. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | La propiedad que controla si las anotaciones se generarán en la vista previa. |
| [getWorksheetColumns()](#getWorksheetColumns--) | Columnas de hoja de cálculo a generar. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | Columnas de hoja de cálculo a generar. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


Inicializa una nueva instancia de la clase [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegado que define el método para crear el flujo de vista previa de página de salida. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


Inicializa una nueva instancia de la clase [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegado que define el método para crear el flujo de vista previa de página de salida. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | Delegado que define el método para liberar el flujo de vista previa de página de salida. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


Delegado que define el método para crear el flujo de vista previa de página de salida.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


Delegado que define el método para crear el flujo de vista previa de página de salida.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


Delegado que define el método para eliminar el flujo de vista previa de página de salida.

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


Delegado que define el método para eliminar el flujo de vista previa de página de salida.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Ancho de la vista previa de página.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Ancho de la vista previa de página.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Altura de la vista previa de página.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Altura de la vista previa de página.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


Números de página que se previsualizarán.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


Números de página que se previsualizarán.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


Formato de imagen de vista previa.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


Formato de imagen de vista previa.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int |  |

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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


La propiedad que controla si los comentarios se generarán en la vista previa. Estado predeterminado - true. Ahora compatible solo con documentos MS Word.

**Returns:**
booleano -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


La propiedad que controla si los comentarios se generarán en la vista previa. Estado predeterminado - true. Ahora compatible solo con documentos MS Word.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


La propiedad que controla si las anotaciones se generarán en la vista previa. Estado predeterminado - true.

**Returns:**
booleano -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


La propiedad que controla si las anotaciones se generarán en la vista previa. Estado predeterminado - true.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


Columnas de hoja de cálculo a generar. La generación procede en el orden especificado.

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


Columnas de hoja de cálculo a generar. La generación procede en el orden especificado.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

