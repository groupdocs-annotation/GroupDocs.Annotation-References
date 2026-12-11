---
title: "Classe HighlightAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.HighlightAnnotation. Rappresenta le proprietà dell'annotazione evidenziazione"
type: docs
weight: 250
url: /it/net/groupdocs.annotation.models.annotationmodels/highlightannotation/
---
## HighlightAnnotation class

Rappresenta le proprietà dell'annotazione evidenziazione

```csharp
public class HighlightAnnotation : AnnotationBase, IEquatable<HighlightAnnotation>, 
    IHighlightAnnotation
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [HighlightAnnotation](highlightannotation/)() | Inizializza una nuova istanza della classe `HighlightAnnotation`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/highlightannotation/backgroundcolor/) { get; set; } | Ottiene o imposta il colore di sfondo dell'annotazione evidenziazione |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Ottiene o imposta la data di creazione dell'annotazione |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/highlightannotation/fontcolor/) { get; set; } | Ottiene o imposta il colore del carattere del testo dell'annotazione evidenziazione |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Ottiene o imposta l'identificatore univoco dell'annotazione. Questo campo è auto-incrementato. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Ottiene o imposta il messaggio dell'annotazione |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/highlightannotation/opacity/) { get; set; } | Ottiene o imposta l'opacità dell'annotazione evidenziazione |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numero di pagina in cui dovrebbe trovarsi l'annotazione |
| [Points](../../groupdocs.annotation.models.annotationmodels/highlightannotation/points/) { get; set; } | Ottiene o imposta la raccolta di punti che descrivono i rettangoli con testo |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | L'elenco delle risposte (commenti) associate all'annotazione |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Memorizza lo stato precedente del testo. Stato precedente all'annotazione |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Ottiene o imposta il tipo di annotazione |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Ottiene o imposta l'autore dell'annotazione |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/highlightannotation/clone/)() | Restituisce una nuova istanza con gli stessi valori |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Confronta le annotazioni di base usando il metodo Equals di IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/highlightannotation/equals/#equals_1)(HighlightAnnotation) | Confronta l'annotazione evidenziata usando il metodo Equals di IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/highlightannotation/equals/#equals_2)(object) | Confronta le annotazioni evidenziate usando il metodo Equals standard dell'oggetto |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/highlightannotation/gethashcode/)() | Restituisce l'HashCode dell'annotazione evidenziata |

## Osservazioni

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding highlight annotations to documents of various types: [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)

### Vedi anche

* class [AnnotationBase](../annotationbase/)
* interface [IHighlightAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ihighlightannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


