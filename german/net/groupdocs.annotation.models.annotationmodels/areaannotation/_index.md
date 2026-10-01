---
title: "Klasse AreaAnnotation"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.AreaAnnotation Klasse. Stellt die Eigenschaften der area Annotation dar"
type: docs
weight: 210
url: /de/net/groupdocs.annotation.models.annotationmodels/areaannotation/
---
## AreaAnnotation class

Stellt Eigenschaften der Flächenannotation dar.

```csharp
public class AreaAnnotation : AnnotationBase, IAreaAnnotation, IEquatable<AreaAnnotation>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [AreaAnnotation](areaannotation/)() | Initialisiert eine neue Instanz der `AreaAnnotation`‑Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/areaannotation/backgroundcolor/) { get; set; } | Erhält oder legt die Hintergrundfarbe der area Annotation fest |
| [Box](../../groupdocs.annotation.models.annotationmodels/areaannotation/box/) { get; set; } | Erhält oder legt die Position der area Annotation fest |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/areaannotation/opacity/) { get; set; } | Erhält oder legt die Deckkraft der area Annotation fest |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/areaannotation/pencolor/) { get; set; } | Erhält oder legt die Stiftfarbe der area Annotation fest |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/areaannotation/penstyle/) { get; set; } | Erhält oder legt den Stiftstil der area Annotation fest |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/areaannotation/penwidth/) { get; set; } | Liest oder setzt die Stiftbreite der Flächenannotation |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/areaannotation/clone/)() | Gibt eine neue Instanz der Flächenannotation mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/areaannotation/equals/#equals_1)(AreaAnnotation) | Vergleicht die Flächenannotation mit der IEquatable-Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/areaannotation/equals/#equals_2)(object) | Vergleicht die Flächenannotation mit der standardmäßigen Object Equals-Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/areaannotation/gethashcode/)() | Gibt den HashCode der Area Annotation-Instanz zurück |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding area annotations to documents of various types: [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)

### Siehe auch

* class [AnnotationBase](../annotationbase/)
* interface [IAreaAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iareaannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


