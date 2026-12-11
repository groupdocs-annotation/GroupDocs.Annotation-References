---
title: "Classe Annotator"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Annotator. La classe Annotator è il componente centrale dell'API GroupDocs.Annotation progettata per gestire e facilitare il processo di annotazione dei documenti attraverso vari formati. Offre un'interfaccia semplificata per l'applicazione di diversi tipi di annotazione, rendendola lo strumento principale per integrare la funzionalità di annotazione"
type: docs
weight: 10
url: /it/net/groupdocs.annotation/annotator/
---
## Annotator class

La classe 'Annotator' è il componente centrale dell'API GroupDocs.Annotation, progettata per gestire e facilitare il processo di annotazione dei documenti su vari formati. Offre un'interfaccia semplificata per applicare diversi tipi di annotazione, rendendola lo strumento principale per integrare la funzionalità di annotazione.

```csharp
public class Annotator : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | Inizializza la classe annotator che accetta lo stream del documento |
| [Annotator](annotator/#constructor_4)(string) | Inizializza la classe annotator che accetta il percorso del documento |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | Inizializza la classe annotator che accetta lo stream del documento e le impostazioni |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | Inizializza la classe annotator che accetta lo stream del documento e le opzioni |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | Inizializza la classe annotator che accetta il percorso del documento e le impostazioni |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | Inizializza la classe annotator che accetta il percorso del documento e le opzioni |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | Inizializza la classe annotator che accetta lo stream del documento, le opzioni e le impostazioni |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | Inizializza la classe annotator che accetta il percorso del documento, le opzioni e le impostazioni |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | Contiene varie informazioni sul documento caricato |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | Conteggio delle pagine elaborate |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | Specifica l'angolo di rotazione del documento |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | Aggiunge un'annotazione al documento |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | Aggiunge una raccolta di annotazioni a un documento. |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | Rilascia |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | Esporta le annotazioni da un file XML. |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | Ottiene le raccolte di annotazioni del documento. |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | Ottiene la raccolta di annotazioni del documento per tipo di annotazione. |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | Ottieni le annotazioni dalle versioni. |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | Ottieni le versioni. |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | Importa le annotazioni dal documento in un file XML. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | Rimuove l'annotazione dal documento. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | Rimuove l'annotazione dall'elenco delle annotazioni per Id. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | Rimuove la raccolta di annotazioni dal documento. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | Rimuove la raccolta di annotazioni dal documento per gli ID di annotazione forniti. |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | Aggiorna l'annotazione del documento per ID. |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | Aggiorna la raccolta di annotazioni del documento sovrascrivendo l'elenco precedente con uno nuovo |

## Osservazioni

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### Vedi anche

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


