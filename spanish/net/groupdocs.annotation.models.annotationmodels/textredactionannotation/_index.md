---
title: "Clase TextRedactionAnnotation"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Clase GroupDocs.Annotation.Models.AnnotationModels.TextRedactionAnnotation. Representa las propiedades de la anotación de redacción de texto"
type: docs
weight: 740
url: /es/net/groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
## TextRedactionAnnotation class

Representa las propiedades de anotación de redacción de texto

```csharp
public class TextRedactionAnnotation : AnnotationBase, IEquatable<TextRedactionAnnotation>, 
    ITextRedactionAnnotation
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [TextRedactionAnnotation](textredactionannotation/)() | Inicializa una nueva instancia de la clase `TextRedactionAnnotation`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Obtiene o establece la fecha de creación de la anotación |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/fontcolor/) { get; set; } | Obtiene o establece el color de fuente del texto de la anotación de redacción de texto |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Obtiene o establece el identificador único de la anotación. Este campo se incrementa automáticamente. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Obtiene o establece el mensaje de la anotación |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Número de página donde debe ubicarse la anotación |
| [Points](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/points/) { get; set; } | Obtiene o establece la colección de puntos que describen rectángulos con texto |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | La lista de respuestas (comentarios) adjuntas a la anotación |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Almacena el estado previo del texto. Estado que existía antes de anotar |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Obtiene o establece el tipo de anotación |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Obtiene o establece el autor de la anotación |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/clone/)() | Devuelve una nueva instancia con los mismos valores |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Compara anotaciones base usando el método Equals de IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_2)(object) | Compara la anotación de redacción de texto usando el método estándar del objeto Equals |
| [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_1)(TextRedactionAnnotation) | Compara la anotación de redacción de texto usando el método IEquatable Equals |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/gethashcode/)() | Devuelve el HashCode de la anotación de redacción de texto |

## Observaciones

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding text redaction annotations to documents of various types: [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)

### Ver también

* class [AnnotationBase](../annotationbase/)
* interface [ITextRedactionAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


