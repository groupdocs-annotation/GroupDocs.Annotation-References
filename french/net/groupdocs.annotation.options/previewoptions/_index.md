---
title: "Classe PreviewOptions"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Classe GroupDocs.Annotation.Options.PreviewOptions. Représente les options d'aperçu du document"
type: docs
weight: 1030
url: /fr/net/groupdocs.annotation.options/previewoptions/
---
## PreviewOptions class

Représente les options d'aperçu du document.

```csharp
public class PreviewOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [PreviewOptions](previewoptions/#constructor)(CreatePageStream) | Initialise une nouvelle instance de la classe `PreviewOptions`. |
| [PreviewOptions](previewoptions/#constructor_1)(CreatePageStream, ReleasePageStream) | Initialise une nouvelle instance de la classe `PreviewOptions`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [CreatePageStream](../../groupdocs.annotation.options/previewoptions/createpagestream/) { get; set; } | Délégué qui définit la méthode pour créer le flux d'aperçu de la page de sortie. |
| [Height](../../groupdocs.annotation.options/previewoptions/height/) { get; set; } | Hauteur de l'aperçu de la page. |
| [PageNumbers](../../groupdocs.annotation.options/previewoptions/pagenumbers/) { get; set; } | Numéros de page qui seront prévisualisés. |
| [PreviewFormat](../../groupdocs.annotation.options/previewoptions/previewformat/) { get; set; } | Format de l'image d'aperçu. |
| [ReleasePageStream](../../groupdocs.annotation.options/previewoptions/releasepagestream/) { get; set; } | Délégué qui définit la méthode pour supprimer le flux d'aperçu de la page de sortie |
| [RenderAnnotations](../../groupdocs.annotation.options/previewoptions/renderannotations/) { get; set; } | La propriété qui contrôle si les annotations seront générées dans l'aperçu. État par défaut - true. |
| [RenderComments](../../groupdocs.annotation.options/previewoptions/rendercomments/) { get; set; } | La propriété qui contrôle si les commentaires seront générés dans l'aperçu. État par défaut - true. Maintenant pris en charge uniquement dans les documents MS Word |
| [Resolution](../../groupdocs.annotation.options/previewoptions/resolution/) { get; set; } | Obtient ou définit la résolution des images générées, en points par pouce. |
| [Width](../../groupdocs.annotation.options/previewoptions/width/) { get; set; } | Largeur de l'aperçu de la page. |
| [WorksheetColumns](../../groupdocs.annotation.options/previewoptions/worksheetcolumns/) { get; set; } | Colonnes de la feuille de calcul à générer. La génération se déroule dans l'ordre spécifié. |

### Voir aussi

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


