---
title: "Clase ResourcesRedactionAnnotation"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Clase GroupDocs.Annotation.Models.AnnotationModels.ResourcesRedactionAnnotation. Representa las propiedades de la anotación de redacción de recursos"
type: docs
weight: 690
url: /es/net/groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/
---
## ResourcesRedactionAnnotation class

Representa las propiedades de anotación de redacción de recursos

```csharp
public class ResourcesRedactionAnnotation : AnnotationBase, 
    IEquatable<ResourcesRedactionAnnotation>, IResourcesRedactionAnnotation
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [ResourcesRedactionAnnotation](resourcesredactionannotation/)() | Inicializa una nueva instancia de la clase `ResourcesRedactionAnnotation`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/box/) { get; set; } | Obtiene o establece la posición de la anotación de redacción de recursos |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Obtiene o establece la fecha de creación de la anotación |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Obtiene o establece el identificador único de la anotación. Este campo se incrementa automáticamente. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Obtiene o establece el mensaje de la anotación |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Número de página donde debe ubicarse la anotación |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | La lista de respuestas (comentarios) adjuntas a la anotación |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Almacena el estado previo del texto. Estado que existía antes de anotar |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Obtiene o establece el tipo de anotación |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Obtiene o establece el autor de la anotación |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/clone/)() | Devuelve una nueva instancia con los mismos valores |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Compara anotaciones base usando el método Equals de IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/equals/#equals_2)(object) | Compara la anotación de redacción de recursos usando el método estándar Equals del objeto |
| [Equals](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/equals/#equals_1)(ResourcesRedactionAnnotation) | Compara la anotación de redacción de recursos usando el método Equals de IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/gethashcode/)() | Devuelve el HashCode de la anotación de redacción de recursos |

## Observaciones

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding resource redaction annotations to documents of various types: [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)

### Ver también

* class [AnnotationBase](../annotationbase/)
* interface [IResourcesRedactionAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iresourcesredactionannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


