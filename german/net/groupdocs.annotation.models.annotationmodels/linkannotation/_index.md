---
title: "Klasse LinkAnnotation"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.LinkAnnotation Klasse. Stellt die Eigenschaften der Linkannotation dar"
type: docs
weight: 650
url: /de/net/groupdocs.annotation.models.annotationmodels/linkannotation/
---
## LinkAnnotation class

Stellt die Eigenschaften von Linkanmerkungen dar

```csharp
public class LinkAnnotation : AnnotationBase, IEquatable<LinkAnnotation>, ILinkAnnotation
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [LinkAnnotation](linkannotation/)() | Initialisiert eine neue Instanz der `LinkAnnotation`-Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/linkannotation/backgroundcolor/) { get; set; } | Erhält oder legt die Hintergrundfarbe der Linkannotation fest |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/linkannotation/fontcolor/) { get; set; } | Erhält oder legt die Textfarbe der Linkannotation fest |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/linkannotation/opacity/) { get; set; } | Erhält oder legt die Deckkraft der Linkannotation fest |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [Points](../../groupdocs.annotation.models.annotationmodels/linkannotation/points/) { get; set; } | Erhält oder legt die Koordinaten der Linkannotation als Array von Punkten fest |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [Url](../../groupdocs.annotation.models.annotationmodels/linkannotation/url/) { get; set; } | Liest oder setzt die Anmerkungs-Link-URL |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/linkannotation/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/linkannotation/equals/#equals_1)(LinkAnnotation) | Vergleicht die Linkannotation mithilfe der IEquatable Equals‑Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/linkannotation/equals/#equals_2)(object) | Vergleicht die Linkannotation mithilfe der standardmäßigen Objekt‑Equals‑Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/linkannotation/gethashcode/)() | Gibt den HashCode der Linkannotation zurück |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding link annotations to documents of various types: [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)

### Siehe auch

* class [AnnotationBase](../annotationbase/)
* interface [ILinkAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


