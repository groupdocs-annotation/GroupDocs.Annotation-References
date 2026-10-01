---
title: "Klasse HighlightAnnotation"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.HighlightAnnotation Klasse. Stellt die Eigenschaften der Hervorhebungsannotation dar"
type: docs
weight: 250
url: /de/net/groupdocs.annotation.models.annotationmodels/highlightannotation/
---
## HighlightAnnotation class

Stellt Eigenschaften der Hervorhebungsannotation dar.

```csharp
public class HighlightAnnotation : AnnotationBase, IEquatable<HighlightAnnotation>, 
    IHighlightAnnotation
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [HighlightAnnotation](highlightannotation/)() | Initialisiert eine neue Instanz der Klasse `HighlightAnnotation`. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/highlightannotation/backgroundcolor/) { get; set; } | Liefert oder setzt die Hintergrundfarbe der Hervorhebungsannotation |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/highlightannotation/fontcolor/) { get; set; } | Liefert oder setzt die Schriftfarbe des Textes der Hervorhebungsannotation |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/highlightannotation/opacity/) { get; set; } | Liefert oder setzt die Deckkraft der Hervorhebungsannotation |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [Points](../../groupdocs.annotation.models.annotationmodels/highlightannotation/points/) { get; set; } | Liest oder legt die Sammlung von Punkten fest, die Rechtecke mit Text beschreiben |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/highlightannotation/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/highlightannotation/equals/#equals_1)(HighlightAnnotation) | Vergleicht Hervorhebungsannotation mithilfe der IEquatable Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/highlightannotation/equals/#equals_2)(object) | Vergleicht Hervorhebungsannotationen mithilfe der standardmäßigen Objekt-Equals-Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/highlightannotation/gethashcode/)() | Gibt den HashCode der Hervorhebungsannotation zurück |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding highlight annotations to documents of various types: [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)

### Siehe auch

* class [AnnotationBase](../annotationbase/)
* interface [IHighlightAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ihighlightannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


