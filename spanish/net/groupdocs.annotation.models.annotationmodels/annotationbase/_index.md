---
title: "Clase AnnotationBase"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Clase GroupDocs.Annotation.Models.AnnotationModels.AnnotationBase. Clase base para todos los tipos de anotación. Contiene información básica de la anotación"
type: docs
weight: 200
url: /es/net/groupdocs.annotation.models.annotationmodels/annotationbase/
---
## AnnotationBase class

Clase base para todos los tipos de anotación. Contiene información básica de anotación.

```csharp
public abstract class AnnotationBase : ICloneable, IEquatable<AnnotationBase>
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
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
| virtual [Clone](../../groupdocs.annotation.models.annotationmodels/annotationbase/clone/)() | Devuelve una nueva instancia con los mismos valores |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals)(AnnotationBase) | Compara anotaciones base usando el método Equals de IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals_1)(object) | Compara las anotaciones base usando el método estándar Equals del objeto |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/annotationbase/gethashcode/)() | Devuelve el HashCode de las propiedades Message, PageNumber y Type de AnnotationBase |

### Ver también

* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


