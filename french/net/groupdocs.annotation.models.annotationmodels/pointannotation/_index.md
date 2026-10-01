---
title: "Classe PointAnnotation"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.PointAnnotation. Représente les propriétés de l'annotation point"
type: docs
weight: 660
url: /fr/net/groupdocs.annotation.models.annotationmodels/pointannotation/
---
## PointAnnotation class

Représente les propriétés d'annotation de point

```csharp
public class PointAnnotation : AnnotationBase, IEquatable<PointAnnotation>, IPointAnnotation
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [PointAnnotation](pointannotation/)() | Initialise une nouvelle instance de la classe `PointAnnotation`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/pointannotation/box/) { get; set; } | Obtient ou définit la position de l'annotation point |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Obtient ou définit la date de création de l'annotation |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Obtient ou définit l'identifiant unique de l'annotation. Ce champ est auto-incrémenté. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Obtient ou définit le message de l'annotation |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numéro de page où l'annotation doit être située |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | La liste des réponses (commentaires) attachées à l'annotation |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Stocke l'état précédent du texte. État qui était avant l'annotation |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Obtient ou définit le type d'annotation |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Obtient ou définit l'auteur de l'annotation |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/pointannotation/clone/)() | Renvoie une nouvelle instance avec les mêmes valeurs |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Compare les annotations de base en utilisant la méthode Equals de IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/pointannotation/equals/#equals_2)(object) | Compare l'annotation point en utilisant la méthode standard Equals de l'objet |
| [Equals](../../groupdocs.annotation.models.annotationmodels/pointannotation/equals/#equals_1)(PointAnnotation) | Compare l'annotation point en utilisant la méthode Equals de IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/pointannotation/gethashcode/)() | Renvoie le code de hachage de l'annotation de point |

## Remarques

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding point annotations to documents of various types: [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)

### Voir aussi

* class [AnnotationBase](../annotationbase/)
* interface [IPointAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


