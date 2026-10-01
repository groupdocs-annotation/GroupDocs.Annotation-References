---
title: "Klasse PointAnnotation"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.PointAnnotation Klasse. Stellt die Eigenschaften der Punkt-Annotation dar"
type: docs
weight: 660
url: /de/net/groupdocs.annotation.models.annotationmodels/pointannotation/
---
## PointAnnotation class

Stellt die Eigenschaften von Punktanmerkungen dar

```csharp
public class PointAnnotation : AnnotationBase, IEquatable<PointAnnotation>, IPointAnnotation
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [PointAnnotation](pointannotation/)() | Initialisiert eine neue Instanz der Klasse `PointAnnotation`. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/pointannotation/box/) { get; set; } | Liest oder setzt die Position der Punkt-Annotation |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Liest oder setzt das Erstellungsdatum der Anmerkung |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Liest oder setzt die eindeutige Kennung der Anmerkung. Dieses Feld wird automatisch inkrementiert. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Liest oder legt die Anmerkungsnachricht fest |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Seitenzahl, an der die Anmerkung platziert werden soll |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Die Liste der Antworten (Kommentare), die an die Anmerkung angehängt sind |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Speichert den vorherigen Zustand des Textes. Zustand, der vor dem Annotieren bestand |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Liest oder legt den Anmerkungstyp fest |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Liest oder legt den Anmerkungsautor fest |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/pointannotation/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/pointannotation/equals/#equals_2)(object) | Vergleicht die Punkt-Annotation mithilfe der standardmäßigen Object-Equals-Methode |
| [Equals](../../groupdocs.annotation.models.annotationmodels/pointannotation/equals/#equals_1)(PointAnnotation) | Vergleicht die Punkt-Annotation mithilfe der IEquatable-Equals-Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/pointannotation/gethashcode/)() | Gibt den HashCode der Punktannotation zurück |

## Hinweise

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding point annotations to documents of various types: [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)

### Siehe auch

* class [AnnotationBase](../annotationbase/)
* interface [IPointAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


