---
title: "Classe PolylineAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.PolylineAnnotation. Rappresenta le proprietà dell'annotazione polilinea"
type: docs
weight: 670
url: /it/net/groupdocs.annotation.models.annotationmodels/polylineannotation/
---
## PolylineAnnotation class

Rappresenta le proprietà dell'annotazione polilinea

```csharp
public class PolylineAnnotation : AnnotationBase, IEquatable<PolylineAnnotation>, 
    IPolylineAnnotation
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [PolylineAnnotation](polylineannotation/)() | Inizializza una nuova istanza della classe [`AreaAnnotation`](../areaannotation/). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/polylineannotation/box/) { get; set; } | Ottiene o imposta la posizione dell'annotazione polilinea |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Ottiene o imposta la data di creazione dell'annotazione |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Ottiene o imposta l'identificatore univoco dell'annotazione. Questo campo è auto-incrementato. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Ottiene o imposta il messaggio dell'annotazione |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/polylineannotation/opacity/) { get; set; } | Ottiene o imposta l'opacità dell'annotazione polilinea |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numero di pagina in cui dovrebbe trovarsi l'annotazione |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/polylineannotation/pencolor/) { get; set; } | Ottiene o imposta il colore della penna dell'annotazione polilinea |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/polylineannotation/penstyle/) { get; set; } | Ottiene o imposta lo stile della penna dell'annotazione polilinea |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/polylineannotation/penwidth/) { get; set; } | Ottiene o imposta lo spessore della penna dell'annotazione polilinea |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | L'elenco delle risposte (commenti) associate all'annotazione |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Memorizza lo stato precedente del testo. Stato precedente all'annotazione |
| [SvgPath](../../groupdocs.annotation.models.annotationmodels/polylineannotation/svgpath/) { get; set; } | Ottiene o imposta il percorso SVG dell'annotazione polilinea |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Ottiene o imposta il tipo di annotazione |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Ottiene o imposta l'autore dell'annotazione |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/polylineannotation/clone/)() | Restituisce una nuova istanza con gli stessi valori |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Confronta le annotazioni di base usando il metodo Equals di IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/polylineannotation/equals/#equals_2)(object) | Confronta l'annotazione polilinea usando il metodo standard Equals dell'oggetto |
| [Equals](../../groupdocs.annotation.models.annotationmodels/polylineannotation/equals/#equals_1)(PolylineAnnotation) | Confronta l'annotazione polilinea usando il metodo Equals di IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/polylineannotation/gethashcode/)() | Restituisce l'HashCode dell'annotazione polilinea |

## Osservazioni

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding polyline annotations to documents of various types: [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)

### Vedi anche

* class [AnnotationBase](../annotationbase/)
* interface [IPolylineAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipolylineannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


