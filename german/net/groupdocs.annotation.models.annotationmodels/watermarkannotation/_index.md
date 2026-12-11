---
title: "Klasse WatermarkAnnotation"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.WatermarkAnnotation Klasse. Stellt Eigenschaften der Wasserzeichenannotation dar"
type: docs
weight: 760
url: /de/net/groupdocs.annotation.models.annotationmodels/watermarkannotation/
---
## WatermarkAnnotation class

Stellt die Eigenschaften von Wasserzeichen-Anmerkungen dar

```csharp
public class WatermarkAnnotation : AnnotationBase, IEquatable<WatermarkAnnotation>, 
    IWatermarkAnnotation
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [WatermarkAnnotation](watermarkannotation/)() | Initialisiert eine neue Instanz der `WatermarkAnnotation`-Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Angle](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/angle/) { get; set; } | Liest oder setzt den Rotationswinkel der Wasserzeichenannotation |
| [AutoScale](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/autoscale/) { get; set; } | Liest oder setzt die automatische Skalierung für die Wasserzeichenannotation |
| [Box](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/box/) { get; set; } | Liest oder setzt die Position der Wasserzeichenannotation |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontcolor/) { get; set; } | Liest oder setzt die Textfarbe der Wasserzeichenannotation |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontfamily/) { get; set; } | Liest oder setzt die Schriftfamilie des Textes der Wasserzeichenannotation |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontsize/) { get; set; } | Liest oder setzt die Textgröße der Wasserzeichenannotation |
| [HorizontalAlignment](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/horizontalalignment/) { get; set; } | Liest oder setzt die horizontale Ausrichtung des Wasserzeichens im Dokument |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/opacity/) { get; set; } | Liest oder setzt die Deckkraft der Wasserzeichenannotation |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Text](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/text/) { get; set; } | Liest oder setzt den Wasserzeichentext |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |
| [VerticalAlignment](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/verticalalignment/) { get; set; } | Liest oder setzt die vertikale Ausrichtung des Wasserzeichens im Dokument |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/equals/#equals_2)(object) | Vergleicht die Wasserzeichen-Annotation mithilfe der standardmäßigen Object-Equals-Methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/equals/#equals_1)(WatermarkAnnotation) | Vergleicht die Wasserzeichen-Annotation mithilfe der IEquatable-Equals-Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/gethashcode/)() | Gibt den HashCode der Wasserzeichen-Annotation zurück |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding watermark annotations to documents of various types: [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)

### Siehe auch

* class [AnnotationBase](../annotationbase/)
* interface [IWatermarkAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iwatermarkannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


