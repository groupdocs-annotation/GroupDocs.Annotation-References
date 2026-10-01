---
title: "Clase PreviewOptions"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Clase GroupDocs.Annotation.Options.PreviewOptions. Representa opciones de vista previa del documento"
type: docs
weight: 1030
url: /es/net/groupdocs.annotation.options/previewoptions/
---
## PreviewOptions class

Representa opciones de vista previa del documento.

```csharp
public class PreviewOptions
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [PreviewOptions](previewoptions/#constructor)(CreatePageStream) | Inicializa una nueva instancia de la clase `PreviewOptions`. |
| [PreviewOptions](previewoptions/#constructor_1)(CreatePageStream, ReleasePageStream) | Inicializa una nueva instancia de la clase `PreviewOptions`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [CreatePageStream](../../groupdocs.annotation.options/previewoptions/createpagestream/) { get; set; } | Delegado que define el método para crear el flujo de vista previa de la página de salida. |
| [Height](../../groupdocs.annotation.options/previewoptions/height/) { get; set; } | Altura de la vista previa de la página. |
| [PageNumbers](../../groupdocs.annotation.options/previewoptions/pagenumbers/) { get; set; } | Números de página que se previsualizarán. |
| [PreviewFormat](../../groupdocs.annotation.options/previewoptions/previewformat/) { get; set; } | Formato de imagen de vista previa. |
| [ReleasePageStream](../../groupdocs.annotation.options/previewoptions/releasepagestream/) { get; set; } | Delegado que define el método para eliminar el flujo de vista previa de la página de salida |
| [RenderAnnotations](../../groupdocs.annotation.options/previewoptions/renderannotations/) { get; set; } | La propiedad que controla si se generarán anotaciones en la vista previa. Estado predeterminado - true. |
| [RenderComments](../../groupdocs.annotation.options/previewoptions/rendercomments/) { get; set; } | La propiedad que controla si se generarán comentarios en la vista previa. Estado predeterminado - true. Ahora compatible solo con documentos MS Word |
| [Resolution](../../groupdocs.annotation.options/previewoptions/resolution/) { get; set; } | Obtiene o establece la resolución para las imágenes generadas, en puntos por pulgada. |
| [Width](../../groupdocs.annotation.options/previewoptions/width/) { get; set; } | Ancho de la vista previa de la página. |
| [WorksheetColumns](../../groupdocs.annotation.options/previewoptions/worksheetcolumns/) { get; set; } | Columnas de la hoja de cálculo a generar. La generación procede en el orden especificado. |

### Ver también

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


