---
title: "Clase HighlightAnnotation"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Clase GroupDocs.Annotation.Models.AnnotationModels.HighlightAnnotation. Representa las propiedades de la anotación de resaltado"
type: docs
weight: 250
url: /es/net/groupdocs.annotation.models.annotationmodels/highlightannotation/
---
## HighlightAnnotation class

Representa propiedades de anotación de resaltado

```csharp
public class HighlightAnnotation : AnnotationBase, IEquatable<HighlightAnnotation>, 
    IHighlightAnnotation
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [HighlightAnnotation](highlightannotation/)() | Inicializa una nueva instancia de la clase `HighlightAnnotation`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/highlightannotation/backgroundcolor/) { get; set; } | Obtiene o establece el color de fondo de la anotación de resaltado |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Obtiene o establece la fecha de creación de la anotación |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/highlightannotation/fontcolor/) { get; set; } | Obtiene o establece el color de fuente del texto de la anotación de resaltado |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Obtiene o establece el identificador único de la anotación. Este campo se incrementa automáticamente. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Obtiene o establece el mensaje de la anotación |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/highlightannotation/opacity/) { get; set; } | Obtiene o establece la opacidad de la anotación de resaltado |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Número de página donde debe ubicarse la anotación |
| [Points](../../groupdocs.annotation.models.annotationmodels/highlightannotation/points/) { get; set; } | Obtiene o establece la colección de puntos que describen rectángulos con texto |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | La lista de respuestas (comentarios) adjuntas a la anotación |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Almacena el estado previo del texto. Estado que existía antes de anotar |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Obtiene o establece el tipo de anotación |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Obtiene o establece el autor de la anotación |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/highlightannotation/clone/)() | Devuelve una nueva instancia con los mismos valores |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Compara anotaciones base usando el método Equals de IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/highlightannotation/equals/#equals_1)(HighlightAnnotation) | Compara la anotación resaltada usando el método Equals de IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/highlightannotation/equals/#equals_2)(object) | Compara anotaciones resaltadas usando el método estándar Equals de object |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/highlightannotation/gethashcode/)() | Devuelve el HashCode de la anotación resaltada |

## Observaciones

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding highlight annotations to documents of various types: [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)

### Ver también

* class [AnnotationBase](../annotationbase/)
* interface [IHighlightAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ihighlightannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


