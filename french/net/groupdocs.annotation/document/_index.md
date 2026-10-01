---
title: "Classe Document"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Classe GroupDocs.Annotation.Document. Représente diverses propriétés du document"
type: docs
weight: 50
url: /fr/net/groupdocs.annotation/document/
---
## Document class

Représente différentes propriétés de document

```csharp
public class Document
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Document](document/#constructor)(Stream) | Initialise une nouvelle instance de la classe `Document`. |
| [Document](document/#constructor_1)(Stream, string) | Initialise une nouvelle instance de la classe `Document`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Name](../../groupdocs.annotation/document/name/) { get; set; } | Nom du document |
| [Password](../../groupdocs.annotation/document/password/) { get; } | Mot de passe du document |
| [Stream](../../groupdocs.annotation/document/stream/) { get; } | Flux du document |

## Méthodes

| Nom | Description |
| --- | --- |
| [AddImageToDocument](../../groupdocs.annotation/document/addimagetodocument/)(string, string, int, int) | Modifier la qualité de l'image et ajouter l'image au document |
| [GeneratePreview](../../groupdocs.annotation/document/generatepreview/)(PreviewOptions) | Génère un aperçu des pages du document (captures d'écran de chaque page). |
| [GetDocumentInfo](../../groupdocs.annotation/document/getdocumentinfo/)() | Obtient des informations sur le document - type et taille du document, nombre de pages et informations détaillées sur chaque page. |

### Voir aussi

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


