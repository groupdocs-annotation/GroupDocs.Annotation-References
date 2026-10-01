---
title: "Énumération AnnotationType"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Énumération GroupDocs.Annotation.Options.AnnotationType. Énumération qui décrit les types d'annotation pris en charge par GroupDocs.Annotation pour .NET"
type: docs
weight: 990
url: /fr/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

Énumération qui décrit les types d'annotation pris en charge par GroupDocs.Annotation pour .NET

```csharp
[Flags]
public enum AnnotationType
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| None | `0` | Valeur par défaut |
| Area | `2` | Le type d'annotation de zone qui met en évidence une zone rectangulaire dans la page du document |
| Arrow | `4` | Le type d'annotation qui dessine une flèche sur la page du document |
| Distance | `8` | Le type d'annotation qui mesure la distance entre les éléments d'une page de document |
| Ellipse | `10` | L'annotation de forme elliptique qui marque des parties du contenu du document |
| Link | `20` | Le type d'annotation qui représente un hyperlien vers une ressource distante |
| Point | `40` | Le type d'annotation point qui attache un commentaire à n'importe quel endroit d'une page de document |
| Polyline | `80` | Le type d'annotation polyligne qui permet d'ajouter des formes de dessin et des lignes à main levée à une page de document |
| ResourcesRedaction | `100` | Le type d'annotation qui masque le contenu textuel derrière un rectangle noir |
| TextField | `200` | Le type d'annotation champ de texte représente un commentaire textuel à l'intérieur d'un cadre coloré |
| TextHighlight | `400` | Le type d'annotation qui met en évidence et commente le texte sélectionné |
| TextRedaction | `800` | Le type d'annotation qui remplit une partie du texte sélectionné avec un rectangle noir. |
| TextReplacement | `1000` | Le type d'annotation qui remplace le texte original par un autre fragment de texte fourni |
| TextStrikeout | `2000` | Le type d'annotation qui marque le fragment de texte avec un style barré |
| TextUnderline | `4000` | Le type d'annotation qui marque le texte avec un style souligné |
| Watermark | `8000` | Le type d'annotation qui ajoute un filigrane textuel sur la page du document |
| Image | `10000` | Le type d'annotation qui ajoute une superposition d'image sur le contenu de la page du document |
| Dropdown | `20000` | Le type de composant qui ajoute un composant déroulant pour le document pdf **uniquement** |
| Checkbox | `21000` | Le type d'annotation qui ajoute une case à cocher pour le document pdf |
| Button | `22000` | Le type d'annotation qui ajoute un bouton pour le document pdf |
| TextSquiggly | `2500` | Le type d'annotation qui ajoute un soulignement ondulé et commente le texte sélectionné |
| SearchText | `2700` | Le type d'annotation qui recherche un fragment de texte dans le document |
| All | `7FFFFFFF` | Tous |

## Remarques

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### Voir aussi

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


