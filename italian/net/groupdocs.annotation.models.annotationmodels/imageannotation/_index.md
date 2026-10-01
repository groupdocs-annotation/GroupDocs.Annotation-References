---
title: "Classe ImageAnnotation"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Models.AnnotationModels.ImageAnnotation. Rappresenta le proprietà dell'annotazione immagine"
type: docs
weight: 260
url: /it/net/groupdocs.annotation.models.annotationmodels/imageannotation/
---
## ImageAnnotation class

Rappresenta le proprietà dell'annotazione immagine

```csharp
public class ImageAnnotation : AnnotationBase, IAngle, IBox, IEquatable<ImageAnnotation>, IOpacity
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [ImageAnnotation](imageannotation/)() | Inizializza una nuova istanza della classe `ImageAnnotation`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Angle](../../groupdocs.annotation.models.annotationmodels/imageannotation/angle/) { get; set; } | Ottiene o imposta l'angolo di rotazione dell'annotazione immagine |
| [Box](../../groupdocs.annotation.models.annotationmodels/imageannotation/box/) { get; set; } | Ottiene o imposta la posizione dell'annotazione immagine |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Ottiene o imposta la data di creazione dell'annotazione |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Ottiene o imposta l'identificatore univoco dell'annotazione. Questo campo è auto-incrementato. |
| [ImageData](../../groupdocs.annotation.models.annotationmodels/imageannotation/imagedata/) { get; set; } | Ottiene o imposta i dati dell'annotazione immagine |
| [ImageExtension](../../groupdocs.annotation.models.annotationmodels/imageannotation/imageextension/) { get; } | Ottiene le estensioni dell'immagine (png, jpg, svg ecc) |
| [ImagePath](../../groupdocs.annotation.models.annotationmodels/imageannotation/imagepath/) { get; set; } | Ottiene o imposta il percorso dell'annotazione immagine |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Ottiene o imposta il messaggio dell'annotazione |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/imageannotation/opacity/) { get; set; } | Ottiene o imposta l'opacità dell'annotazione immagine |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Numero di pagina in cui dovrebbe trovarsi l'annotazione |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | L'elenco delle risposte (commenti) associate all'annotazione |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Memorizza lo stato precedente del testo. Stato precedente all'annotazione |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Ottiene o imposta il tipo di annotazione |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Ottiene o imposta l'autore dell'annotazione |
| [ZIndex](../../groupdocs.annotation.models.annotationmodels/imageannotation/zindex/) { get; set; } | Ottiene o imposta lo z-index dell'annotazione immagine. Il valore predefinito è 0 |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/imageannotation/clone/)() | Restituisce una nuova istanza con gli stessi valori |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Confronta le annotazioni di base usando il metodo Equals di IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/imageannotation/equals/#equals_1)(ImageAnnotation) | Confronta l'annotazione immagine usando il metodo Equals di IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/imageannotation/equals/#equals_2)(object) | Confronta l'annotazione immagine usando il metodo standard Equals dell'oggetto |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/imageannotation/gethashcode/)() | Restituisce l'HashCode dell'annotazione immagine |
| [GetImage](../../groupdocs.annotation.models.annotationmodels/imageannotation/getimage/)() | Ottiene l'oggetto immagine |

## Osservazioni

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding image annotations to documents of various types: [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### Vedi anche

* class [AnnotationBase](../annotationbase/)
* interface [IAngle](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/iangle/)
* interface [IBox](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/ibox/)
* interface [IOpacity](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/iopacity/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


