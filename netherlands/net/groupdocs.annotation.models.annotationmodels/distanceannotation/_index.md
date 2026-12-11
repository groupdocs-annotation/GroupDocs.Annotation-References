---
title: "Klasse DistanceAnnotation"
second_title: "GroupDocs.Annotation voor .NET API-referentie"
description: "GroupDocs.Annotation.Models.AnnotationModels.DistanceAnnotation klasse. Vertegenwoordigt eigenschappen van distance-annotatie"
type: docs
weight: 230
url: /nl/net/groupdocs.annotation.models.annotationmodels/distanceannotation/
---
## DistanceAnnotation class

Stelt eigenschappen van afstandsannotatie voor

```csharp
public class DistanceAnnotation : AnnotationBase, IDistanceAnnotation, 
    IEquatable<DistanceAnnotation>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [DistanceAnnotation](distanceannotation/)() | Initialiseert een nieuw exemplaar van de `DistanceAnnotation` klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/distanceannotation/box/) { get; set; } | Krijgt of stelt de positie van de distance-annotatie in |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Haalt of stelt de aanmaakdatum van de annotatie in |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Haalt of stelt de unieke identifier van de annotatie in. Dit veld wordt automatisch verhoogd. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Haalt op of stelt annotatiebericht in |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/distanceannotation/opacity/) { get; set; } | Krijgt of stelt de doorzichtigheid van de distance annotatio in |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Paginanummer waarop de annotatie moet worden geplaatst |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/distanceannotation/pencolor/) { get; set; } | Krijgt of stelt de penkleur van de distance annotatio in |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/distanceannotation/penstyle/) { get; set; } | Krijgt of stelt de penstijl van de distance annotatio in |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/distanceannotation/penwidth/) { get; set; } | Krijgt of stelt de penbreedte van de distance annotatio in |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | De lijst met reacties (commentaren) die aan de annotatie zijn gekoppeld |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Slaat de vorige staat van de tekst op. De staat die bestond vóór het annoteren |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Haalt op of stelt annotatietype in |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Haalt op of stelt annotatie‑auteur in |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/distanceannotation/clone/)() | Retourneert een nieuw exemplaar met dezelfde waarden |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergelijkt basisannotaties met behulp van de IEquatable Equals‑methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/distanceannotation/equals/#equals_1)(DistanceAnnotation) | Vergelijkt distance-annotatie met behulp van de IEquatable Equals-methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/distanceannotation/equals/#equals_2)(object) | Vergelijkt distance-annotatie met behulp van de standaard object Equals-methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/distanceannotation/gethashcode/)() | Retourneert de HashCode van de distance-annotatie |

## Opmerkingen

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding distance annotations to documents of various types: [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)

### Zie ook

* class [AnnotationBase](../annotationbase/)
* interface [IDistanceAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/idistanceannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


