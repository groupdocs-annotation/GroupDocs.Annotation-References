---
title: "Klasse StrikeoutAnnotation"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.StrikeoutAnnotation Klasse. Stellt Eigenschaften der Durchstreichungsannotation dar"
type: docs
weight: 720
url: /de/net/groupdocs.annotation.models.annotationmodels/strikeoutannotation/
---
## StrikeoutAnnotation class

Stellt die Eigenschaften von Durchstreichungsanmerkungen dar

```csharp
public class StrikeoutAnnotation : AnnotationBase, IEquatable<StrikeoutAnnotation>, 
    IStrikeoutAnnotation
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [StrikeoutAnnotation](strikeoutannotation/)() | Initialisiert eine neue Instanz der `StrikeoutAnnotation`-Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/backgroundcolor/) { get; set; } | Liest oder setzt die Hintergrundfarbe des Textes der Durchstreichungsannotation |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/fontcolor/) { get; set; } | Liest oder setzt die Schriftfarbe des Textes der Durchstreichungsannotation |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/opacity/) { get; set; } | Liest oder setzt die Deckkraft der Durchstreichungsannotation |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [Points](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/points/) { get; set; } | Liest oder legt die Sammlung von Punkten fest, die Rechtecke mit Text beschreiben |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/equals/#equals_2)(object) | Vergleicht die Durchstreichungsannotation mit der standardmäßigen Object Equals-Methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/equals/#equals_1)(StrikeoutAnnotation) | Vergleicht die Durchstreichungsannotation mit der IEquatable Equals-Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/gethashcode/)() | Gibt den HashCode der Durchstreichungsannotation zurück |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding strikeout annotations to documents of various types: [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)

### Siehe auch

* class [AnnotationBase](../annotationbase/)
* interface [IStrikeoutAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/istrikeoutannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


