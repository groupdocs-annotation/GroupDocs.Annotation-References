---
title: "Classe AreaAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.AreaAnnotation. Rappresenta le proprietà dell'annotazione area"
type: docs
weight: 210
url: /it/net/groupdocs.annotation.models.annotationmodels/areaannotation/
---
## AreaAnnotation class

Rappresenta le proprietà dell'annotazione area

```csharp
public class AreaAnnotation : AnnotationBase, IAreaAnnotation, IEquatable<AreaAnnotation>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [AreaAnnotation](areaannotation/)() | Inizializza una nuova istanza della classe `AreaAnnotation`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/areaannotation/backgroundcolor/) { get; set; } | Ottiene o imposta il colore di sfondo dell'annotazione area |
| [Box](../../groupdocs.annotation.models.annotationmodels/areaannotation/box/) { get; set; } | Ottiene o imposta la posizione dell'annotazione area |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Ottiene o imposta la data di creazione dell'annotazione |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Ottiene o imposta l'identificatore univoco dell'annotazione. Questo campo è auto-incrementato. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Ottiene o imposta il messaggio dell'annotazione |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/areaannotation/opacity/) { get; set; } | Ottiene o imposta l'opacità dell'annotazione area |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numero di pagina in cui dovrebbe trovarsi l'annotazione |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/areaannotation/pencolor/) { get; set; } | Ottiene o imposta il colore della penna dell'annotazione area |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/areaannotation/penstyle/) { get; set; } | Ottiene o imposta lo stile della penna dell'annotazione area |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/areaannotation/penwidth/) { get; set; } | Ottiene o imposta la larghezza della penna dell'annotazione area |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | L'elenco delle risposte (commenti) associate all'annotazione |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Memorizza lo stato precedente del testo. Stato precedente all'annotazione |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Ottiene o imposta il tipo di annotazione |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Ottiene o imposta l'autore dell'annotazione |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/areaannotation/clone/)() | Restituisce una nuova istanza dell'annotazione area con gli stessi valori |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Confronta le annotazioni di base usando il metodo Equals di IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/areaannotation/equals/#equals_1)(AreaAnnotation) | Confronta l'annotazione area usando il metodo Equals di IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/areaannotation/equals/#equals_2)(object) | Confronta l'annotazione area usando il metodo standard Equals dell'oggetto |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/areaannotation/gethashcode/)() | Restituisce l'HashCode dell'istanza dell'annotazione area |

## Osservazioni

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding area annotations to documents of various types: [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)

### Vedi anche

* class [AnnotationBase](../annotationbase/)
* interface [IAreaAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iareaannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


