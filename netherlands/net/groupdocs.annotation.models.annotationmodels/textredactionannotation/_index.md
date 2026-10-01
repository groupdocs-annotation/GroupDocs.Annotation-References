---
title: "Klasse TextRedactionAnnotation"
second_title: "GroupDocs.Annotation voor .NET API-referentie"
description: "GroupDocs.Annotation.Models.AnnotationModels.TextRedactionAnnotation klasse. Vertegenwoordigt de eigenschappen van een tekstredactie-annotatie"
type: docs
weight: 740
url: /nl/net/groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
## TextRedactionAnnotation class

Stelt tekstredactie-annotatie-eigenschappen voor

```csharp
public class TextRedactionAnnotation : AnnotationBase, IEquatable<TextRedactionAnnotation>, 
    ITextRedactionAnnotation
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [TextRedactionAnnotation](textredactionannotation/)() | Initialiseert een nieuw exemplaar van de `TextRedactionAnnotation`-klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Haalt of stelt de aanmaakdatum van de annotatie in |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/fontcolor/) { get; set; } | Haalt op of stelt de lettertypekleur van de tekstredactie-annotatie in |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Haalt of stelt de unieke identifier van de annotatie in. Dit veld wordt automatisch verhoogd. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Haalt op of stelt annotatiebericht in |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Paginanummer waarop de annotatie moet worden geplaatst |
| [Points](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/points/) { get; set; } | Haalt op of stelt een verzameling punten in die rechthoeken met tekst beschrijven |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | De lijst met reacties (commentaren) die aan de annotatie zijn gekoppeld |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Slaat de vorige staat van de tekst op. De staat die bestond vóór het annoteren |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Haalt op of stelt annotatietype in |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Haalt op of stelt annotatie‑auteur in |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/clone/)() | Retourneert een nieuw exemplaar met dezelfde waarden |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergelijkt basisannotaties met behulp van de IEquatable Equals‑methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_2)(object) | Vergelijkt tekstredactie-annotatie met behulp van de standaard object Equals-methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_1)(TextRedactionAnnotation) | Vergelijkt tekstredactie-annotatie met behulp van de IEquatable Equals-methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/gethashcode/)() | Retourneert de hashcode van de tekstredactie-annotatie |

## Opmerkingen

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding text redaction annotations to documents of various types: [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)

### Zie ook

* class [AnnotationBase](../annotationbase/)
* interface [ITextRedactionAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


