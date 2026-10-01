---
title: "Classe PolylineAnnotation"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.PolylineAnnotation. Représente les propriétés de l'annotation de polyligne"
type: docs
weight: 670
url: /fr/net/groupdocs.annotation.models.annotationmodels/polylineannotation/
---
## PolylineAnnotation class

Représente les propriétés d'annotation de polyligne

```csharp
public class PolylineAnnotation : AnnotationBase, IEquatable<PolylineAnnotation>, 
    IPolylineAnnotation
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [PolylineAnnotation](polylineannotation/)() | Initialise une nouvelle instance de la classe [`AreaAnnotation`](../areaannotation/). |

## Propriétés

| Nom | Description |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/polylineannotation/box/) { get; set; } | Obtient ou définit la position de l'annotation de polyligne |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Obtient ou définit la date de création de l'annotation |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Obtient ou définit l'identifiant unique de l'annotation. Ce champ est auto-incrémenté. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Obtient ou définit le message de l'annotation |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/polylineannotation/opacity/) { get; set; } | Obtient ou définit l'opacité de l'annotation de polyligne |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numéro de page où l'annotation doit être située |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/polylineannotation/pencolor/) { get; set; } | Obtient ou définit la couleur du crayon de l'annotation de polyligne |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/polylineannotation/penstyle/) { get; set; } | Obtient ou définit le style du crayon de l'annotation de polyligne |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/polylineannotation/penwidth/) { get; set; } | Obtient ou définit l'épaisseur du crayon de l'annotation de polyligne |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | La liste des réponses (commentaires) attachées à l'annotation |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Stocke l'état précédent du texte. État qui était avant l'annotation |
| [SvgPath](../../groupdocs.annotation.models.annotationmodels/polylineannotation/svgpath/) { get; set; } | Obtient ou définit le chemin SVG de l'annotation de polyligne |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Obtient ou définit le type d'annotation |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Obtient ou définit l'auteur de l'annotation |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/polylineannotation/clone/)() | Renvoie une nouvelle instance avec les mêmes valeurs |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Compare les annotations de base en utilisant la méthode Equals de IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/polylineannotation/equals/#equals_2)(object) | Compare l'annotation de polyligne en utilisant la méthode standard Equals de l'objet |
| [Equals](../../groupdocs.annotation.models.annotationmodels/polylineannotation/equals/#equals_1)(PolylineAnnotation) | Compare l'annotation de polyligne en utilisant la méthode Equals de IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/polylineannotation/gethashcode/)() | Renvoie le code de hachage de l'annotation de polyligne |

## Remarques

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding polyline annotations to documents of various types: [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)

### Voir aussi

* class [AnnotationBase](../annotationbase/)
* interface [IPolylineAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipolylineannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


