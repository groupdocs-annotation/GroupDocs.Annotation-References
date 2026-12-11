---
title: "Classe Annotator"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "classe GroupDocs.Annotation.Annotator. La classe Annotator est le composant central de l'API GroupDocs.Annotation conçue pour gérer et faciliter le processus d'annotation de documents à travers divers formats. Elle offre une interface simplifiée pour appliquer différents types d'annotation, ce qui en fait l'outil principal pour intégrer la fonctionnalité d'annotation."
type: docs
weight: 10
url: /fr/net/groupdocs.annotation/annotator/
---
## Annotator class

La classe 'Annotator' est le composant central de l'API GroupDocs.Annotation, conçue pour gérer et faciliter le processus d'annotation de documents à travers divers formats. Elle offre une interface simplifiée pour appliquer différents types d'annotation, en faisant l'outil principal pour intégrer la fonctionnalité d'annotation.

```csharp
public class Annotator : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | Initialiser la classe Annotator qui accepte le flux du document |
| [Annotator](annotator/#constructor_4)(string) | Initialiser la classe Annotator qui accepte le chemin du document |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | Initialiser la classe Annotator qui accepte le flux du document et les paramètres |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | Initialiser la classe Annotator qui accepte le flux du document et les options |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | Initialiser la classe Annotator qui accepte le chemin du document et les paramètres |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | Initialiser la classe Annotator qui accepte le chemin du document et les options |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | Initialiser la classe Annotator qui accepte le flux du document, les options et les paramètres |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | Initialiser la classe Annotator qui accepte le chemin du document, les options et les paramètres |

## Propriétés

| Nom | Description |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | Contient diverses informations sur le document téléchargé |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | Nombre de pages traitées |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | Spécifie l'angle de rotation du document |

## Méthodes

| Nom | Description |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | Ajoute une annotation au document |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | Ajoute une collection d'annotations à un document. |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | Libérer |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | Exporter les annotations depuis le fichier XML. |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | Obtient les collections d'annotations du document. |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | Obtient la collection d'annotations du document par type d'annotation. |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | Obtenir les annotations des versions. |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | Obtenir les versions. |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | Importer les annotations du document vers le fichier XML. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | Supprime l'annotation du document. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | Supprime l'annotation de la liste d'annotations par Id. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | Supprime la collection d'annotations du document. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | Supprime la collection d'annotations du document par les identifiants d'annotation fournis. |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | Enregistre le document après l'ajout, la mise à jour ou la suppression d'annotations. |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | Enregistre le document après l'ajout, la mise à jour ou la suppression d'annotations. |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | Enregistre le document après l'ajout, la mise à jour ou la suppression d'annotations. |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | Enregistre le document après l'ajout, la mise à jour ou la suppression d'annotations. |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | Enregistre le document après l'ajout, la mise à jour ou la suppression d'annotations. |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | Enregistre le document après l'ajout, la mise à jour ou la suppression d'annotations. |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | Met à jour l'annotation du document par id. |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | Met à jour la collection d'annotations du document en remplaçant la liste précédente par une nouvelle |

## Remarques

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### Voir aussi

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


