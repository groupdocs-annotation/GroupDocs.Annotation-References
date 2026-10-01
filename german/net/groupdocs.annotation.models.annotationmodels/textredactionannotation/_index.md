---
title: "Klasse TextRedactionAnnotation"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.TextRedactionAnnotation Klasse. Stellt die Eigenschaften der Textredaktionsannotation dar"
type: docs
weight: 740
url: /de/net/groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
## TextRedactionAnnotation class

Stellt die Eigenschaften von Text-Redaktionsanmerkungen dar

```csharp
public class TextRedactionAnnotation : AnnotationBase, IEquatable<TextRedactionAnnotation>, 
    ITextRedactionAnnotation
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [TextRedactionAnnotation](textredactionannotation/)() | Initialisiert eine neue Instanz der `TextRedactionAnnotation`-Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/fontcolor/) { get; set; } | Liest oder setzt die Schriftfarbe der Textredaktionsannotation |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [Points](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/points/) { get; set; } | Liest oder legt die Sammlung von Punkten fest, die Rechtecke mit Text beschreiben |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_2)(object) | Vergleicht die Textredaktionsannotation mit der Standard-Object-Equals-Methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_1)(TextRedactionAnnotation) | Vergleicht die Textredaktionsannotation mit der IEquatable-Equals-Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/gethashcode/)() | Gibt den HashCode der Textredaktionsannotation zurück |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding text redaction annotations to documents of various types: [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)

### Siehe auch

* class [AnnotationBase](../annotationbase/)
* interface [ITextRedactionAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


