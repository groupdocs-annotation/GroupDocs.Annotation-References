---
title: "Klasse ImageAnnotation"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.ImageAnnotation Klasse. Stellt Eigenschaften der Bildannotation dar"
type: docs
weight: 260
url: /de/net/groupdocs.annotation.models.annotationmodels/imageannotation/
---
## ImageAnnotation class

Stellt die Eigenschaften von Bildanmerkungen dar

```csharp
public class ImageAnnotation : AnnotationBase, IAngle, IBox, IEquatable<ImageAnnotation>, IOpacity
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [ImageAnnotation](imageannotation/)() | Initialisiert eine neue Instanz der `ImageAnnotation` Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Angle](../../groupdocs.annotation.models.annotationmodels/imageannotation/angle/) { get; set; } | Liest oder setzt den Rotationswinkel der Bildannotation |
| [Box](../../groupdocs.annotation.models.annotationmodels/imageannotation/box/) { get; set; } | Liest oder setzt die Position der Bildannotation |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [ImageData](../../groupdocs.annotation.models.annotationmodels/imageannotation/imagedata/) { get; set; } | Liest oder setzt die Daten der Bildannotation |
| [ImageExtension](../../groupdocs.annotation.models.annotationmodels/imageannotation/imageextension/) { get; } | Liest die Bild-Erweiterungen (png, jpg, svg usw.) |
| [ImagePath](../../groupdocs.annotation.models.annotationmodels/imageannotation/imagepath/) { get; set; } | Liest oder setzt den Pfad der Bildannotation |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/imageannotation/opacity/) { get; set; } | Liest oder setzt die Deckkraft der Bildannotation |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |
| [ZIndex](../../groupdocs.annotation.models.annotationmodels/imageannotation/zindex/) { get; set; } | Liest oder setzt den Z-Index der Bildannotation. Standardwert ist 0 |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/imageannotation/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/imageannotation/equals/#equals_1)(ImageAnnotation) | Vergleicht die Bildannotation mit der IEquatable-Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/imageannotation/equals/#equals_2)(object) | Vergleicht die Bildannotation mit der standardmäßigen Object Equals-Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/imageannotation/gethashcode/)() | Gibt den HashCode der Bildannotation zurück |
| [GetImage](../../groupdocs.annotation.models.annotationmodels/imageannotation/getimage/)() | Liefert das Bildobjekt |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding image annotations to documents of various types: [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### Siehe auch

* class [AnnotationBase](../annotationbase/)
* interface [IAngle](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/iangle/)
* interface [IBox](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/ibox/)
* interface [IOpacity](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/iopacity/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


