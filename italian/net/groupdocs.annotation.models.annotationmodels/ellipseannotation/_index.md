---
title: "Classe EllipseAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.EllipseAnnotation. Rappresenta le proprietà dell'annotazione ellittica"
type: docs
weight: 240
url: /it/net/groupdocs.annotation.models.annotationmodels/ellipseannotation/
---
## EllipseAnnotation class

Rappresenta le proprietà dell'annotazione ellisse

```csharp
public class EllipseAnnotation : AnnotationBase, IEllipseAnnotation, IEquatable<EllipseAnnotation>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [EllipseAnnotation](ellipseannotation/)() | Inizializza una nuova istanza della classe `EllipseAnnotation`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/backgroundcolor/) { get; set; } | Ottiene o imposta il colore di sfondo dell'annotazione ellittica |
| [Box](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/box/) { get; set; } | Ottiene o imposta la posizione dell'annotazione ellittica |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Ottiene o imposta la data di creazione dell'annotazione |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Ottiene o imposta l'identificatore univoco dell'annotazione. Questo campo è auto-incrementato. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Ottiene o imposta il messaggio dell'annotazione |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/opacity/) { get; set; } | Ottiene o imposta l'opacità dell'annotazione |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numero di pagina in cui dovrebbe trovarsi l'annotazione |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/pencolor/) { get; set; } | Ottiene o imposta il colore della penna dell'annotazione ellittica |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/penstyle/) { get; set; } | Ottiene o imposta lo stile della penna dell'annotazione ellittica |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/penwidth/) { get; set; } | Ottiene o imposta lo spessore della penna dell'annotazione ellittica |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | L'elenco delle risposte (commenti) associate all'annotazione |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Memorizza lo stato precedente del testo. Stato precedente all'annotazione |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Ottiene o imposta il tipo di annotazione |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Ottiene o imposta l'autore dell'annotazione |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/clone/)() | Restituisce una nuova istanza con gli stessi valori |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Confronta le annotazioni di base usando il metodo Equals di IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/equals/#equals_1)(EllipseAnnotation) | Confronta l'annotazione ellittica usando il metodo Equals di IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/equals/#equals_2)(object) | Confronta l'annotazione ellittica usando il metodo standard Equals dell'oggetto |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/gethashcode/)() | Restituisce l'hash code dell'annotazione ellittica |

## Osservazioni

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding ellipse annotations to documents of various types: [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)

### Vedi anche

* class [AnnotationBase](../annotationbase/)
* interface [IEllipseAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iellipseannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


