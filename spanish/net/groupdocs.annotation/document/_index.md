---
title: "Clase Document"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "GroupDocs.Annotation.Document class. Representa varias propiedades del documento"
type: docs
weight: 50
url: /es/net/groupdocs.annotation/document/
---
## Document class

Representa varias propiedades del documento

```csharp
public class Document
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Document](document/#constructor)(Stream) | Inicializa una nueva instancia de la clase `Document`. |
| [Document](document/#constructor_1)(Stream, string) | Inicializa una nueva instancia de la clase `Document`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Name](../../groupdocs.annotation/document/name/) { get; set; } | Nombre del documento |
| [Password](../../groupdocs.annotation/document/password/) { get; } | Contraseña del documento |
| [Stream](../../groupdocs.annotation/document/stream/) { get; } | Secuencia del documento |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [AddImageToDocument](../../groupdocs.annotation/document/addimagetodocument/)(string, string, int, int) | Cambiar la calidad de la imagen y agregar la imagen al documento |
| [GeneratePreview](../../groupdocs.annotation/document/generatepreview/)(PreviewOptions) | Genera una vista previa de las páginas del documento (capturas de pantalla de cada página). |
| [GetDocumentInfo](../../groupdocs.annotation/document/getdocumentinfo/)() | Obtiene información sobre el documento: tipo y tamaño del documento, número de páginas e información detallada de cada página. |

### Ver también

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


