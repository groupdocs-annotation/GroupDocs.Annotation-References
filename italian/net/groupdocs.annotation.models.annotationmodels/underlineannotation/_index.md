---
title: "Classe UnderlineAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.UnderlineAnnotation. Rappresenta le proprietà dell'annotazione di sottolineatura"
type: docs
weight: 750
url: /it/net/groupdocs.annotation.models.annotationmodels/underlineannotation/
---
## UnderlineAnnotation class

Rappresenta le proprietà dell'annotazione sottolineata

```csharp
public class UnderlineAnnotation : AnnotationBase, IEquatable<UnderlineAnnotation>, 
    IUnderlineAnnotation
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [UnderlineAnnotation](underlineannotation/)() | Inizializza una nuova istanza della classe `UnderlineAnnotation`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/underlineannotation/backgroundcolor/) { get; set; } | Ottiene o imposta il colore di sfondo del testo dell'annotazione di sottolineatura |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Ottiene o imposta la data di creazione dell'annotazione |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/underlineannotation/fontcolor/) { get; set; } | Ottiene o imposta il colore del testo dell'annotazione di sottolineatura |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Ottiene o imposta l'identificatore univoco dell'annotazione. Questo campo è auto-incrementato. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Ottiene o imposta il messaggio dell'annotazione |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/underlineannotation/opacity/) { get; set; } | Ottiene o imposta l'opacità dell'annotazione di sottolineatura |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numero di pagina in cui dovrebbe trovarsi l'annotazione |
| [Points](../../groupdocs.annotation.models.annotationmodels/underlineannotation/points/) { get; set; } | Ottiene o imposta la raccolta di punti che descrivono i rettangoli con testo |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | L'elenco delle risposte (commenti) associate all'annotazione |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Memorizza lo stato precedente del testo. Stato precedente all'annotazione |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Ottiene o imposta il tipo di annotazione |
| [UnderlineColor](../../groupdocs.annotation.models.annotationmodels/underlineannotation/underlinecolor/) { get; set; } | Ottiene o imposta il colore dell'annotazione di sottolineatura |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Ottiene o imposta l'autore dell'annotazione |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/underlineannotation/clone/)() | Restituisce una nuova istanza con gli stessi valori |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Confronta le annotazioni di base usando il metodo Equals di IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/underlineannotation/equals/#equals_2)(object) | Confronta l'annotazione di sottolineatura usando il metodo Equals standard dell'oggetto |
| [Equals](../../groupdocs.annotation.models.annotationmodels/underlineannotation/equals/#equals_1)(UnderlineAnnotation) | Confronta l'annotazione di sottolineatura usando il metodo Equals di IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/underlineannotation/gethashcode/)() | Restituisce l'HashCode dell'annotazione di sottolineatura |

## Osservazioni

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding underline annotations to documents of various types: [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)

### Vedi anche

* class [AnnotationBase](../annotationbase/)
* interface [IUnderlineAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iunderlineannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


