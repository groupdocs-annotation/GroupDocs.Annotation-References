---
title: "Klasse CheckBoxComponent"
second_title: "GroupDocs.Annotation voor .NET API-referentie"
description: "GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.CheckBoxComponent klasse. Vertegenwoordigt de eigenschappen van een checkbox"
type: docs
weight: 810
url: /nl/net/groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
## CheckBoxComponent class

Stelt selectievak‑eigenschappen voor

```csharp
public class CheckBoxComponent : AnnotationBase, ICheckBoxComponent, IEquatable<CheckBoxComponent>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [CheckBoxComponent](checkboxcomponent/)() | Initialiseert een nieuw exemplaar van de `CheckBoxComponent`-klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/box/) { get; set; } | Haalt op of stelt de positie van het component in |
| [Checked](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/checked/) { get; set; } | Haalt de aangevinkte status van de component op of stelt deze in |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Haalt of stelt de aanmaakdatum van de annotatie in |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Haalt of stelt de unieke identifier van de annotatie in. Dit veld wordt automatisch verhoogd. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Haalt op of stelt annotatiebericht in |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Paginanummer waarop de annotatie moet worden geplaatst |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/pencolor/) { get; set; } | Haalt de componentkleur op of stelt deze in |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | De lijst met reacties (commentaren) die aan de annotatie zijn gekoppeld |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Slaat de vorige staat van de tekst op. De staat die bestond vóór het annoteren |
| [Style](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/style/) { get; set; } | Haalt het stijlvak op of stelt dit in |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Haalt op of stelt annotatietype in |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Haalt op of stelt annotatie‑auteur in |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/clone/)() | Retourneert een nieuw Instance met dezelfde waarden |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergelijkt basisannotaties met behulp van de IEquatable Equals‑methode |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/equals/#equals_1)(CheckBoxComponent) | Vergelijkt checkboxcomponenten met behulp van de IEquatable Equals-methode |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/equals/#equals_2)(object) | Vergelijkt checkboxcomponenten met behulp van de standaard object Equals-methode |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/gethashcode/)() | Retourneert de hashcode van de checkboxcomponent |

## Opmerkingen

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding checkBox component to PDF: [How to add checkBox component in C#](https://docs.groupdocs.com/display/annotationnet/Add+dropdown+component)

### Zie ook

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [ICheckBoxComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


