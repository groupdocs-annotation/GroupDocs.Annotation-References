---
title: "Classe ArrowAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.ArrowAnnotation. Rappresenta le proprietà dell'annotazione freccia"
type: docs
weight: 220
url: /it/net/groupdocs.annotation.models.annotationmodels/arrowannotation/
---
## ArrowAnnotation class

Rappresenta le proprietà dell'annotazione freccia

```csharp
public class ArrowAnnotation : AnnotationBase, IArrowAnnotation, IEquatable<ArrowAnnotation>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [ArrowAnnotation](arrowannotation/)() | Inizializza una nuova istanza della classe `ArrowAnnotation`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/arrowannotation/box/) { get; set; } | Ottiene o imposta la posizione dell'annotazione freccia |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Ottiene o imposta la data di creazione dell'annotazione |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Ottiene o imposta l'identificatore univoco dell'annotazione. Questo campo è auto-incrementato. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Ottiene o imposta il messaggio dell'annotazione |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/arrowannotation/opacity/) { get; set; } | Ottiene o imposta l'opacità dell'annotazione freccia |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numero di pagina in cui dovrebbe trovarsi l'annotazione |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/arrowannotation/pencolor/) { get; set; } | Ottiene o imposta il colore della penna dell'annotazione freccia |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/arrowannotation/penstyle/) { get; set; } | Ottiene o imposta lo stile della penna dell'annotazione freccia |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/arrowannotation/penwidth/) { get; set; } | Ottiene o imposta lo spessore della penna dell'annotazione freccia |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | L'elenco delle risposte (commenti) associate all'annotazione |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Memorizza lo stato precedente del testo. Stato precedente all'annotazione |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Ottiene o imposta il tipo di annotazione |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Ottiene o imposta l'autore dell'annotazione |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/arrowannotation/clone/)() | Restituisce una nuova istanza con gli stessi valori |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Confronta le annotazioni di base usando il metodo Equals di IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/arrowannotation/equals/#equals_1)(ArrowAnnotation) | Confronta l'annotazione area usando il metodo Equals di IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/arrowannotation/equals/#equals_2)(object) | Confronta l'annotazione freccia usando il metodo standard Equals dell'oggetto |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/arrowannotation/gethashcode/)() | Restituisce l'HashCode dell'annotazione freccia |

## Osservazioni

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding arrow annotations to documents of various types: [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)

### Vedi anche

* class [AnnotationBase](../annotationbase/)
* interface [IArrowAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iarrowannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


