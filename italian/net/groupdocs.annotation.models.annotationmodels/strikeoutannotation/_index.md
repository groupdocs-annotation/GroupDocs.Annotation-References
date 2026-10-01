---
title: "Classe StrikeoutAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.StrikeoutAnnotation. Rappresenta le proprietà dell'annotazione barrata"
type: docs
weight: 720
url: /it/net/groupdocs.annotation.models.annotationmodels/strikeoutannotation/
---
## StrikeoutAnnotation class

Rappresenta le proprietà dell'annotazione barrata

```csharp
public class StrikeoutAnnotation : AnnotationBase, IEquatable<StrikeoutAnnotation>, 
    IStrikeoutAnnotation
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [StrikeoutAnnotation](strikeoutannotation/)() | Inizializza una nuova istanza della classe `StrikeoutAnnotation`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/backgroundcolor/) { get; set; } | Ottiene o imposta il colore di sfondo del testo dell'annotazione barrata |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Ottiene o imposta la data di creazione dell'annotazione |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/fontcolor/) { get; set; } | Ottiene o imposta il colore del carattere del testo dell'annotazione barrata |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Ottiene o imposta l'identificatore univoco dell'annotazione. Questo campo è auto-incrementato. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Ottiene o imposta il messaggio dell'annotazione |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/opacity/) { get; set; } | Ottiene o imposta l'opacità dell'annotazione barrata |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numero di pagina in cui dovrebbe trovarsi l'annotazione |
| [Points](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/points/) { get; set; } | Ottiene o imposta la raccolta di punti che descrivono i rettangoli con testo |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | L'elenco delle risposte (commenti) associate all'annotazione |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Memorizza lo stato precedente del testo. Stato precedente all'annotazione |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Ottiene o imposta il tipo di annotazione |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Ottiene o imposta l'autore dell'annotazione |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/clone/)() | Restituisce una nuova istanza con gli stessi valori |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Confronta le annotazioni di base usando il metodo Equals di IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/equals/#equals_2)(object) | Confronta l'annotazione barrata usando il metodo standard Equals dell'oggetto |
| [Equals](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/equals/#equals_1)(StrikeoutAnnotation) | Confronta l'annotazione barrata usando il metodo Equals di IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/strikeoutannotation/gethashcode/)() | Restituisce l'HashCode dell'annotazione barrata |

## Osservazioni

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding strikeout annotations to documents of various types: [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)

### Vedi anche

* class [AnnotationBase](../annotationbase/)
* interface [IStrikeoutAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/istrikeoutannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


