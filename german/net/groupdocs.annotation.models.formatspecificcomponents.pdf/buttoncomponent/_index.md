---
title: "Klasse ButtonComponent"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.ButtonComponent Klasse. Stellt Button-Eigenschaften dar"
type: docs
weight: 800
url: /de/net/groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
## ButtonComponent class

Stellt Button‑Eigenschaften dar.

```csharp
public class ButtonComponent : AnnotationBase, IButtonComponent, IEquatable<ButtonComponent>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [ButtonComponent](buttoncomponent/)() | Initialisiert eine neue Instanz der `ButtonComponent` Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AlternateName](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/alternatename/) { get; set; } | Liest oder legt den alternativen Namen der Komponente fest. Der alternative Name wird als Feld‑Tooltip in Adobe Acrobat verwendet. |
| [BorderColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/bordercolor/) { get; set; } | Liest oder legt die Rahmenfarbe der Anmerkung fest |
| [BorderWidth](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/borderwidth/) { get; set; } | Liest oder legt die Rahmenbreite der Anmerkung fest |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/box/) { get; set; } | Liest oder legt die Position der Komponente fest |
| [ButtonColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/buttoncolor/) { get; set; } | Liest oder setzt die Komponentenfarbe |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [NormalCaption](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/normalcaption/) { get; set; } | Liest oder setzt die normale Beschriftung der Komponente |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [PartialName](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/partialname/) { get; set; } | Liest oder setzt den Teilnamen der Komponente |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/pencolor/) { get; set; } | Liest oder setzt die Stiftfarbe der Komponente |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [RolloverCaption](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/rollovercaption/) { get; set; } | Liest oder setzt die Roll-over-Beschriftung der Schaltfläche, die angezeigt wird, wenn der Benutzer den Zeiger in den aktiven Bereich bewegt, ohne die Maustaste zu drücken. |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Style](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/style/) { get; set; } | Liest oder setzt den Anmerkungsrahmen |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/equals/#equals_1)(ButtonComponent) | Vergleicht Button-Komponenten mit der IEquatable Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/equals/#equals_2)(object) | Vergleicht Button-Komponenten mit der standardmäßigen Objekt-Equals-Methode |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/gethashcode/)() | Gibt den HashCode der Button-Komponente zurück |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding button component to PDF: [How to add button component in C#](https://docs.groupdocs.com/display/annotationnet/Add+button+component)

### Siehe auch

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [IButtonComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


