---
title: "Klasse TextFieldAnnotation"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.TextFieldAnnotation Klasse. Stellt die Eigenschaften der Textfeldannotation dar"
type: docs
weight: 730
url: /de/net/groupdocs.annotation.models.annotationmodels/textfieldannotation/
---
## TextFieldAnnotation class

Stellt die Eigenschaften von Textfeld-Anmerkungen dar

```csharp
public class TextFieldAnnotation : AnnotationBase, IEquatable<TextFieldAnnotation>, 
    ITextFieldAnnotation
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [TextFieldAnnotation](textfieldannotation/)() | Initialisiert eine neue Instanz der Klasse `TextFieldAnnotation`. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/backgroundcolor/) { get; set; } | Liefert oder setzt die Hintergrundfarbe der Textfeldannotation |
| [Box](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/box/) { get; set; } | Liefert oder setzt die Position der Textfeldannotation |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontcolor/) { get; set; } | Liefert oder setzt die Schriftfarbe des Textes der Textfeldannotation |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontfamily/) { get; set; } | Liefert oder setzt die Schriftfamilie des Textes der Textfeldannotation |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontsize/) { get; set; } | Liefert oder setzt die Schriftgröße der Textfeldannotation |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/opacity/) { get; set; } | Liefert oder setzt die Deckkraft der Textfeldannotation |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/pencolor/) { get; set; } | Liefert oder setzt die Stiftfarbe der Textfeldannotation |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/penstyle/) { get; set; } | Liefert oder setzt den Stiftstil der Textfeldannotation |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/penwidth/) { get; set; } | Liefert oder setzt die Stiftbreite der Textfeldannotation |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Text](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/text/) { get; set; } | Liefert oder setzt den Text der Textfeldannotation |
| [TextHorizontalAlignment](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/texthorizontalalignment/) { get; set; } | Liefert oder setzt die horizontale Ausrichtung des Textes |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/equals/#equals_2)(object) | Vergleicht die Textfeldannotation mit der standardmäßigen Objekt‑Equals‑Methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/equals/#equals_1)(TextFieldAnnotation) | Vergleicht die Textfeldannotation mit der IEquatable‑Equals‑Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/gethashcode/)() | Gibt den HashCode der Textfeldannotation zurück |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding text field annotations to documents of various types: [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)

### Siehe auch

* class [AnnotationBase](../annotationbase/)
* interface [ITextFieldAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextfieldannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


