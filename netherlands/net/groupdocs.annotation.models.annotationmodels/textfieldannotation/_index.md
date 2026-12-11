---
title: "Klasse TextFieldAnnotation"
second_title: "GroupDocs.Annotation voor .NET API-referentie"
description: "GroupDocs.Annotation.Models.AnnotationModels.TextFieldAnnotation klasse. Vertegenwoordigt de eigenschappen van een tekstveldannotatie"
type: docs
weight: 730
url: /nl/net/groupdocs.annotation.models.annotationmodels/textfieldannotation/
---
## TextFieldAnnotation class

Stelt tekstveld-annotatie-eigenschappen voor

```csharp
public class TextFieldAnnotation : AnnotationBase, IEquatable<TextFieldAnnotation>, 
    ITextFieldAnnotation
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [TextFieldAnnotation](textfieldannotation/)() | Initialiseert een nieuw exemplaar van de `TextFieldAnnotation` klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/backgroundcolor/) { get; set; } | Haalt op of stelt de achtergrondkleur van de tekstveldannotatie in |
| [Box](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/box/) { get; set; } | Haalt op of stelt de positie van de tekstveldannotatie in |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Haalt of stelt de aanmaakdatum van de annotatie in |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontcolor/) { get; set; } | Haalt op of stelt de letterkleur van de tekstveldannotatie in |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontfamily/) { get; set; } | Haalt op of stelt het lettertype van de tekstveldannotatie in |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontsize/) { get; set; } | Haalt op of stelt de lettergrootte van de tekstveldannotatie in |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Haalt of stelt de unieke identifier van de annotatie in. Dit veld wordt automatisch verhoogd. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Haalt op of stelt annotatiebericht in |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/opacity/) { get; set; } | Haalt op of stelt de doorzichtigheid van de tekstveldannotatie in |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Paginanummer waarop de annotatie moet worden geplaatst |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/pencolor/) { get; set; } | Haalt op of stelt de penkleur van de tekstveldannotatie in |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/penstyle/) { get; set; } | Haalt op of stelt de penstijl van de tekstveldannotatie in |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/penwidth/) { get; set; } | Haalt op of stelt de penbreedte van de tekstveldannotatie in |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | De lijst met reacties (commentaren) die aan de annotatie zijn gekoppeld |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Slaat de vorige staat van de tekst op. De staat die bestond vóór het annoteren |
| [Text](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/text/) { get; set; } | Haalt op of stelt de tekst van de tekstveldannotatie in |
| [TextHorizontalAlignment](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/texthorizontalalignment/) { get; set; } | Haalt op of stelt de horizontale uitlijning van de tekst in |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Haalt op of stelt annotatietype in |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Haalt op of stelt annotatie‑auteur in |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/clone/)() | Retourneert een nieuw exemplaar met dezelfde waarden |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergelijkt basisannotaties met behulp van de IEquatable Equals‑methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/equals/#equals_2)(object) | Vergelijkt tekstveldannotatie met behulp van de standaard Equals-methode van object |
| [Equals](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/equals/#equals_1)(TextFieldAnnotation) | Vergelijkt tekstveldannotatie met behulp van de IEquatable Equals-methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/gethashcode/)() | Retourneert hashcode van de tekstveldannotatie |

## Opmerkingen

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding text field annotations to documents of various types: [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)

### Zie ook

* class [AnnotationBase](../annotationbase/)
* interface [ITextFieldAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextfieldannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


