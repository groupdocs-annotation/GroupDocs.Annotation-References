---
title: "Classe AreaAnnotation"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.AreaAnnotation. Représente les propriétés de l'annotation de zone"
type: docs
weight: 210
url: /fr/net/groupdocs.annotation.models.annotationmodels/areaannotation/
---
## AreaAnnotation class

Représente les propriétés d'annotation de zone

```csharp
public class AreaAnnotation : AnnotationBase, IAreaAnnotation, IEquatable<AreaAnnotation>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [AreaAnnotation](areaannotation/)() | Initialise une nouvelle instance de la classe `AreaAnnotation`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/areaannotation/backgroundcolor/) { get; set; } | Obtient ou définit la couleur d'arrière-plan de l'annotation de zone |
| [Box](../../groupdocs.annotation.models.annotationmodels/areaannotation/box/) { get; set; } | Obtient ou définit la position de l'annotation de zone |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Obtient ou définit la date de création de l'annotation |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Obtient ou définit l'identifiant unique de l'annotation. Ce champ est auto-incrémenté. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Obtient ou définit le message de l'annotation |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/areaannotation/opacity/) { get; set; } | Obtient ou définit l'opacité de l'annotation de zone |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numéro de page où l'annotation doit être située |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/areaannotation/pencolor/) { get; set; } | Obtient ou définit la couleur du stylo de l'annotation de zone |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/areaannotation/penstyle/) { get; set; } | Obtient ou définit le style du stylo de l'annotation de zone |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/areaannotation/penwidth/) { get; set; } | Obtient ou définit la largeur du stylo d'annotation de zone |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | La liste des réponses (commentaires) attachées à l'annotation |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Stocke l'état précédent du texte. État qui était avant l'annotation |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Obtient ou définit le type d'annotation |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Obtient ou définit l'auteur de l'annotation |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/areaannotation/clone/)() | Renvoie une nouvelle instance de l'annotation de zone avec les mêmes valeurs |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Compare les annotations de base en utilisant la méthode Equals de IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/areaannotation/equals/#equals_1)(AreaAnnotation) | Compare l'annotation de zone en utilisant la méthode IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/areaannotation/equals/#equals_2)(object) | Compare l'annotation de zone en utilisant la méthode standard Equals de l'objet |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/areaannotation/gethashcode/)() | Renvoie le HashCode de l'instance d'Annotation de zone |

## Remarques

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding area annotations to documents of various types: [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)

### Voir aussi

* class [AnnotationBase](../annotationbase/)
* interface [IAreaAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iareaannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


