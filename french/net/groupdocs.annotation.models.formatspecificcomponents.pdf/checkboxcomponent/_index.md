---
title: "Classe CheckBoxComponent"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Classe GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.CheckBoxComponent. Représente les propriétés du CheckBox"
type: docs
weight: 810
url: /fr/net/groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
## CheckBoxComponent class

Représente les propriétés de la case à cocher

```csharp
public class CheckBoxComponent : AnnotationBase, ICheckBoxComponent, IEquatable<CheckBoxComponent>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [CheckBoxComponent](checkboxcomponent/)() | Initialise une nouvelle instance de la classe `CheckBoxComponent`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/box/) { get; set; } | Obtient ou définit la position du composant |
| [Checked](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/checked/) { get; set; } | Obtient ou définit l'état coché du composant |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Obtient ou définit la date de création de l'annotation |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Obtient ou définit l'identifiant unique de l'annotation. Ce champ est auto-incrémenté. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Obtient ou définit le message de l'annotation |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numéro de page où l'annotation doit être située |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/pencolor/) { get; set; } | Obtient ou définit la couleur du composant |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | La liste des réponses (commentaires) attachées à l'annotation |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Stocke l'état précédent du texte. État qui était avant l'annotation |
| [Style](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/style/) { get; set; } | Obtient ou définit la boîte de style |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Obtient ou définit le type d'annotation |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Obtient ou définit l'auteur de l'annotation |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/clone/)() | Renvoie une nouvelle Instance avec les mêmes valeurs |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Compare les annotations de base en utilisant la méthode Equals de IEquatable |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/equals/#equals_1)(CheckBoxComponent) | Compare les composants CheckBox en utilisant la méthode Equals de IEquatable |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/equals/#equals_2)(object) | Compare les composants CheckBox en utilisant la méthode Equals standard de l'objet |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/gethashcode/)() | Renvoie le code de hachage du composant CheckBox |

## Remarques

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding checkBox component to PDF: [How to add checkBox component in C#](https://docs.groupdocs.com/display/annotationnet/Add+dropdown+component)

### Voir aussi

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [ICheckBoxComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


