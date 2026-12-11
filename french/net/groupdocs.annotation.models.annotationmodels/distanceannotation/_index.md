---
title: "Classe DistanceAnnotation"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.DistanceAnnotation. Représente les propriétés de l'annotation de distance"
type: docs
weight: 230
url: /fr/net/groupdocs.annotation.models.annotationmodels/distanceannotation/
---
## DistanceAnnotation class

Représente les propriétés d'annotation de distance

```csharp
public class DistanceAnnotation : AnnotationBase, IDistanceAnnotation, 
    IEquatable<DistanceAnnotation>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [DistanceAnnotation](distanceannotation/)() | Initialise une nouvelle instance de la classe `DistanceAnnotation`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/distanceannotation/box/) { get; set; } | Obtient ou définit la position de l'annotation de distance |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Obtient ou définit la date de création de l'annotation |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Obtient ou définit l'identifiant unique de l'annotation. Ce champ est auto-incrémenté. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Obtient ou définit le message de l'annotation |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/distanceannotation/opacity/) { get; set; } | Obtient ou définit l'opacité de l'annotation de distance |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numéro de page où l'annotation doit être située |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/distanceannotation/pencolor/) { get; set; } | Obtient ou définit la couleur du stylo de l'annotation de distance |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/distanceannotation/penstyle/) { get; set; } | Obtient ou définit le style du stylo de l'annotation de distance |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/distanceannotation/penwidth/) { get; set; } | Obtient ou définit la largeur du stylo de l'annotation de distance |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | La liste des réponses (commentaires) attachées à l'annotation |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Stocke l'état précédent du texte. État qui était avant l'annotation |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Obtient ou définit le type d'annotation |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Obtient ou définit l'auteur de l'annotation |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/distanceannotation/clone/)() | Renvoie une nouvelle instance avec les mêmes valeurs |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Compare les annotations de base en utilisant la méthode Equals de IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/distanceannotation/equals/#equals_1)(DistanceAnnotation) | Compare l'annotation de distance en utilisant la méthode Equals de IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/distanceannotation/equals/#equals_2)(object) | Compare l'annotation de distance en utilisant la méthode standard Equals de l'objet |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/distanceannotation/gethashcode/)() | Renvoie le HashCode de l'annotation de distance |

## Remarques

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding distance annotations to documents of various types: [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)

### Voir aussi

* class [AnnotationBase](../annotationbase/)
* interface [IDistanceAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/idistanceannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


