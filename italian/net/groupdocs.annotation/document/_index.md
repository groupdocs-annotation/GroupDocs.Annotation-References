---
title: "Classe Document"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Document. Rappresenta varie proprietà del documento"
type: docs
weight: 50
url: /it/net/groupdocs.annotation/document/
---
## Document class

Rappresenta varie proprietà del documento

```csharp
public class Document
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Document](document/#constructor)(Stream) | Inizializza una nuova istanza della classe `Document`. |
| [Document](document/#constructor_1)(Stream, string) | Inizializza una nuova istanza della classe `Document`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Name](../../groupdocs.annotation/document/name/) { get; set; } | Nome del documento |
| [Password](../../groupdocs.annotation/document/password/) { get; } | Password del documento |
| [Stream](../../groupdocs.annotation/document/stream/) { get; } | Flusso del documento |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [AddImageToDocument](../../groupdocs.annotation/document/addimagetodocument/)(string, string, int, int) | Modifica la qualità dell'immagine e aggiungi l'immagine al documento |
| [GeneratePreview](../../groupdocs.annotation/document/generatepreview/)(PreviewOptions) | Genera l'anteprima delle pagine del documento (screenshot di ogni pagina). |
| [GetDocumentInfo](../../groupdocs.annotation/document/getdocumentinfo/)() | Ottiene informazioni sul documento - tipo e dimensione del documento, numero di pagine e informazioni dettagliate su ogni pagina. |

### Vedi anche

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


