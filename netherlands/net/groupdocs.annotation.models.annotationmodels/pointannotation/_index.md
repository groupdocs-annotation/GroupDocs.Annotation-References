---
title: "Klasse PointAnnotation"
second_title: "GroupDocs.Annotation voor .NET API-referentie"
description: "GroupDocs.Annotation.Models.AnnotationModels.PointAnnotation klasse. Vertegenwoordigt de eigenschappen van een puntannotatie"
type: docs
weight: 660
url: /nl/net/groupdocs.annotation.models.annotationmodels/pointannotation/
---
## PointAnnotation class

Stelt puntannotatie-eigenschappen voor

```csharp
public class PointAnnotation : AnnotationBase, IEquatable<PointAnnotation>, IPointAnnotation
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [PointAnnotation](pointannotation/)() | Initialiseert een nieuwe instantie van de `PointAnnotation` klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/pointannotation/box/) { get; set; } | Haalt op of stelt de positie van de puntannotatie in |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Haalt of stelt de aanmaakdatum van de annotatie in |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Haalt of stelt de unieke identifier van de annotatie in. Dit veld wordt automatisch verhoogd. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Haalt op of stelt annotatiebericht in |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Paginanummer waarop de annotatie moet worden geplaatst |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | De lijst met reacties (commentaren) die aan de annotatie zijn gekoppeld |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Slaat de vorige staat van de tekst op. De staat die bestond vóór het annoteren |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Haalt op of stelt annotatietype in |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Haalt op of stelt annotatie‑auteur in |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/pointannotation/clone/)() | Retourneert een nieuw exemplaar met dezelfde waarden |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergelijkt basisannotaties met behulp van de IEquatable Equals‑methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/pointannotation/equals/#equals_2)(object) | Vergelijkt puntannotatie met behulp van de standaard object Equals-methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/pointannotation/equals/#equals_1)(PointAnnotation) | Vergelijkt puntannotatie met behulp van de IEquatable Equals-methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/pointannotation/gethashcode/)() | Retourneert de hashcode van de puntannotatie |

## Opmerkingen

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding point annotations to documents of various types: [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)

### Zie ook

* class [AnnotationBase](../annotationbase/)
* interface [IPointAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


