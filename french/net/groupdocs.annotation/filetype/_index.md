---
title: "Classe FileType"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Classe GroupDocs.Annotation.FileType. Informations sur le fichier telles que le type, l'extension, etc."
type: docs
weight: 130
url: /fr/net/groupdocs.annotation/filetype/
---
## FileType class

Informations sur le fichier, telles que le type, l'extension, etc.

```csharp
public sealed class FileType : IEquatable<FileType>
```

## Propriétés

| Nom | Description |
| --- | --- |
| static [Bmp](../../groupdocs.annotation/filetype/bmp/) { get; } | Fichier image bitmap. |
| static [Doc](../../groupdocs.annotation/filetype/doc/) { get; } | Format Microsoft Word. |
| static [Docm](../../groupdocs.annotation/filetype/docm/) { get; } | Fichier macro Microsoft Word 2007. |
| static [Docx](../../groupdocs.annotation/filetype/docx/) { get; } | Format Microsoft Word Open XML. |
| static [Dot](../../groupdocs.annotation/filetype/dot/) { get; } | Modèle de document Microsoft Word. |
| static [Dotm](../../groupdocs.annotation/filetype/dotm/) { get; } | Modèle de document Microsoft Word avec macros activées. |
| static [Dotx](../../groupdocs.annotation/filetype/dotx/) { get; } | Modèle Microsoft Word. |
| static [Dwg](../../groupdocs.annotation/filetype/dwg/) { get; } | Fichier de base de données de dessin AutoCAD. |
| static [Dxf](../../groupdocs.annotation/filetype/dxf/) { get; } | Fichier de format d'échange de dessin. |
| static [Eml](../../groupdocs.annotation/filetype/eml/) { get; } | Fichier selon la norme MIME. |
| static [Emlx](../../groupdocs.annotation/filetype/emlx/) { get; } | Format de fichier du programme Mail.app d'Apple. |
| static [Htm](../../groupdocs.annotation/filetype/htm/) { get; } | Fichier Langage de balisage hypertexte. |
| static [Html](../../groupdocs.annotation/filetype/html/) { get; } | Fichier Langage de balisage hypertexte. |
| static [Jpeg](../../groupdocs.annotation/filetype/jpeg/) { get; } | Joint Photographic Experts Group. |
| static [Jpg](../../groupdocs.annotation/filetype/jpg/) { get; } | Joint Photographic Experts Group. |
| static [Odp](../../groupdocs.annotation/filetype/odp/) { get; } | Présentation Open Document. |
| static [Ods](../../groupdocs.annotation/filetype/ods/) { get; } | Format de document tableur OpenDocument |
| static [Odt](../../groupdocs.annotation/filetype/odt/) { get; } | Texte Open Document. |
| static [Pdf](../../groupdocs.annotation/filetype/pdf/) { get; } | Format de document portable Adobe. |
| static [Png](../../groupdocs.annotation/filetype/png/) { get; } | Fichier Portable Network Graphic. |
| static [Pps](../../groupdocs.annotation/filetype/pps/) { get; } | Diaporama Microsoft PowerPoint (Héritage). |
| static [Ppsx](../../groupdocs.annotation/filetype/ppsx/) { get; } | Diaporama Microsoft PowerPoint. |
| static [Ppt](../../groupdocs.annotation/filetype/ppt/) { get; } | Présentation Microsoft PowerPoint. |
| static [Pptx](../../groupdocs.annotation/filetype/pptx/) { get; } | Présentation Open XML Microsoft PowerPoint. |
| static [Rtf](../../groupdocs.annotation/filetype/rtf/) { get; } | Fichier Rich Text Format. |
| static [Tif](../../groupdocs.annotation/filetype/tif/) { get; } | Fichier Tagged Image. |
| static [Tiff](../../groupdocs.annotation/filetype/tiff/) { get; } | Format Tagged Image File |
| static [Unknown](../../groupdocs.annotation/filetype/unknown/) { get; } | Inconnu. |
| static [Vsd](../../groupdocs.annotation/filetype/vsd/) { get; } | Format binaire VSD Microsoft Visio. |
| static [Vsdm](../../groupdocs.annotation/filetype/vsdm/) { get; } | Dessins Microsoft Visio avec macro. |
| static [Vsdx](../../groupdocs.annotation/filetype/vsdx/) { get; } | Format de fichier VSDX Microsoft Visio 2013. |
| static [Vss](../../groupdocs.annotation/filetype/vss/) { get; } | Fichier gabarit Microsoft Visio. |
| static [Vssx](../../groupdocs.annotation/filetype/vssx/) { get; } | Fichier gabarit Microsoft Visio. |
| static [Vst](../../groupdocs.annotation/filetype/vst/) { get; } | Format de modèle binaire VST Microsoft Visio. |
| static [Vstm](../../groupdocs.annotation/filetype/vstm/) { get; } | Modèle de dessin Microsoft Visio avec macros activées. |
| static [Vsx](../../groupdocs.annotation/filetype/vsx/) { get; } | Fichier XML de pochoir Microsoft Visio. |
| static [Xls](../../groupdocs.annotation/filetype/xls/) { get; } | Format de feuille de calcul Microsoft Excel. |
| static [Xlsb](../../groupdocs.annotation/filetype/xlsb/) { get; } | Format de fichier binaire Excel |
| static [Xlsm](../../groupdocs.annotation/filetype/xlsm/) { get; } | Format de macros de feuille de calcul Microsoft Excel |
| static [Xlsx](../../groupdocs.annotation/filetype/xlsx/) { get; } | Feuille de calcul Open XML Microsoft Excel. |
| [Extension](../../groupdocs.annotation/filetype/extension/) { get; } | Extension de fichier |
| [FileFormat](../../groupdocs.annotation/filetype/fileformat/) { get; } | Format de fichier |

## Méthodes

| Nom | Description |
| --- | --- |
| static [FromFileNameOrExtension](../../groupdocs.annotation/filetype/fromfilenameorextension/)(string) | Renvoie le type de fichier basé sur le nom du fichier ou son extension. |
| [Equals](../../groupdocs.annotation/filetype/equals/#equals)(FileType) | Vérification d'équivalence du type de fichier. |
| override [Equals](../../groupdocs.annotation/filetype/equals/#equals_1)(object) | Vérification d'équivalence avec un objet. |
| override [GetHashCode](../../groupdocs.annotation/filetype/gethashcode/)() | Obtenir le code de hachage. |
| override [ToString](../../groupdocs.annotation/filetype/tostring/)() | Renvoie une chaîne qui représente le type de fichier. |
| static [GetSupportedFileTypes](../../groupdocs.annotation/filetype/getsupportedfiletypes/)() | Obtenir l'énumération des types de fichiers pris en charge. |
| [operator ==](../../groupdocs.annotation/filetype/op_equality/) | Surcharge d'opérateur. |
| [operator !=](../../groupdocs.annotation/filetype/op_inequality/) | Surcharge d'opérateur. |

### Voir aussi

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


