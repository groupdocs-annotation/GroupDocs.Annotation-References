---
title: "Klasse AnnotationBase"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Models.AnnotationModels.AnnotationBase Klasse. Basisklasse für alle Annotationsarten. Enthält grundlegende Annotationsinformationen"
type: docs
weight: 200
url: /de/net/groupdocs.annotation.models.annotationmodels/annotationbase/
---
## AnnotationBase class

Basisklasse für alle Annotationsarten. Enthält grundlegende Annotationsinformationen.

```csharp
public abstract class AnnotationBase : ICloneable, IEquatable<AnnotationBase>
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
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
| virtual [Clone](../../groupdocs.annotation.models.annotationmodels/annotationbase/clone/)() | Gibt eine neue Instanz mit denselben Werten zurück |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals)(AnnotationBase) | Vergleicht Basis-Anmerkungen mithilfe der IEquatable Equals-Methode |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals_1)(object) | Vergleicht Basis-Annotationen mithilfe der standardmäßigen Object-Equals-Methode |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/annotationbase/gethashcode/)() | Gibt den HashCode der Eigenschaften Message, PageNumber und Type von AnnotationBase zurück |

### Siehe auch

* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


