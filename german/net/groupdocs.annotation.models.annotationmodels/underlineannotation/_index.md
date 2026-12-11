---
title: "Klasse UnderlineAnnotation"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.UnderlineAnnotation Klasse. Stellt Eigenschaften der Unterstreichungs-Anmerkung dar"
type: docs
weight: 750
url: /de/net/groupdocs.annotation.models.annotationmodels/underlineannotation/
---
## UnderlineAnnotation class

Stellt die Eigenschaften von Unterstreichungsanmerkungen dar

```csharp
public class UnderlineAnnotation : AnnotationBase, IEquatable<UnderlineAnnotation>, 
    IUnderlineAnnotation
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [UnderlineAnnotation](underlineannotation/)() | Initialisiert eine neue Instanz der `UnderlineAnnotation`‑Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/underlineannotation/backgroundcolor/) { get; set; } | Liest oder legt die Hintergrundfarbe des Textes der Unterstreichungs-Anmerkung fest |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/underlineannotation/fontcolor/) { get; set; } | Liest oder legt die Textfarbe der Unterstreichungs-Anmerkung fest |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/underlineannotation/opacity/) { get; set; } | Liest oder legt die Deckkraft der Unterstreichungs-Anmerkung fest |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [Points](../../groupdocs.annotation.models.annotationmodels/underlineannotation/points/) { get; set; } | Liest oder legt die Sammlung von Punkten fest, die Rechtecke mit Text beschreiben |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [UnderlineColor](../../groupdocs.annotation.models.annotationmodels/underlineannotation/underlinecolor/) { get; set; } | Liest oder legt die Farbe der Unterstreichungs-Anmerkung fest |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/underlineannotation/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/underlineannotation/equals/#equals_2)(object) | Vergleicht Unterstreichungs-Anmerkung mithilfe der standardmäßigen Object Equals-Methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/underlineannotation/equals/#equals_1)(UnderlineAnnotation) | Vergleicht Unterstreichungs-Anmerkung mithilfe der IEquatable Equals-Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/underlineannotation/gethashcode/)() | Gibt den HashCode der Unterstreichungs-Anmerkung zurück |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding underline annotations to documents of various types: [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)

### Siehe auch

* class [AnnotationBase](../annotationbase/)
* interface [IUnderlineAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iunderlineannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


