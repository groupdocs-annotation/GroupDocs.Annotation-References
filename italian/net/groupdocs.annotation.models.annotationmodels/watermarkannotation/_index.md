---
title: "Classe WatermarkAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.WatermarkAnnotation. Rappresenta le proprietà dell'annotazione filigrana"
type: docs
weight: 760
url: /it/net/groupdocs.annotation.models.annotationmodels/watermarkannotation/
---
## WatermarkAnnotation class

Rappresenta le proprietà dell'annotazione filigrana

```csharp
public class WatermarkAnnotation : AnnotationBase, IEquatable<WatermarkAnnotation>, 
    IWatermarkAnnotation
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [WatermarkAnnotation](watermarkannotation/)() | Inizializza una nuova istanza della classe `WatermarkAnnotation`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Angle](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/angle/) { get; set; } | Ottiene o imposta l'angolo di rotazione dell'annotazione filigrana |
| [AutoScale](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/autoscale/) { get; set; } | Ottiene o imposta la scala automatica per l'annotazione filigrana |
| [Box](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/box/) { get; set; } | Ottiene o imposta la posizione dell'annotazione filigrana |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Ottiene o imposta la data di creazione dell'annotazione |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontcolor/) { get; set; } | Ottiene o imposta il colore del testo dell'annotazione filigrana |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontfamily/) { get; set; } | Ottiene o imposta la famiglia di caratteri del testo dell'annotazione filigrana |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontsize/) { get; set; } | Ottiene o imposta la dimensione del testo dell'annotazione filigrana |
| [HorizontalAlignment](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/horizontalalignment/) { get; set; } | Ottiene o imposta l'allineamento orizzontale della filigrana sul documento |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Ottiene o imposta l'identificatore univoco dell'annotazione. Questo campo è auto-incrementato. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Ottiene o imposta il messaggio dell'annotazione |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/opacity/) { get; set; } | Ottiene o imposta l'opacità dell'annotazione filigrana |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numero di pagina in cui dovrebbe trovarsi l'annotazione |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | L'elenco delle risposte (commenti) associate all'annotazione |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Memorizza lo stato precedente del testo. Stato precedente all'annotazione |
| [Text](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/text/) { get; set; } | Ottiene o imposta il testo della filigrana |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Ottiene o imposta il tipo di annotazione |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Ottiene o imposta l'autore dell'annotazione |
| [VerticalAlignment](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/verticalalignment/) { get; set; } | Ottiene o imposta l'allineamento verticale della filigrana sul documento |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/clone/)() | Restituisce una nuova istanza con gli stessi valori |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Confronta le annotazioni di base usando il metodo Equals di IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/equals/#equals_2)(object) | Confronta l'annotazione della filigrana usando il metodo standard Equals dell'oggetto |
| [Equals](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/equals/#equals_1)(WatermarkAnnotation) | Confronta l'annotazione della filigrana usando il metodo Equals di IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/gethashcode/)() | Restituisce l'hash code dell'annotazione della filigrana |

## Osservazioni

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding watermark annotations to documents of various types: [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)

### Vedi anche

* class [AnnotationBase](../annotationbase/)
* interface [IWatermarkAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iwatermarkannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


