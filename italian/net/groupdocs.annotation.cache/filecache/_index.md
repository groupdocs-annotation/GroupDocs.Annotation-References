---
title: "Classe FileCache"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Cache.FileCache. Classe che consente di lavorare con la cache locale su disco"
type: docs
weight: 30
url: /it/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

Classe che consente di lavorare con la cache locale su disco.

```csharp
public class FileCache : ICache
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [FileCache](filecache/#constructor)() | Inizializza una nuova istanza della classe `FileCache`. |
| [FileCache](filecache/#constructor_1)(string) | Inizializza una nuova istanza della classe `FileCache`. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | Restituisce tutti i nomi file che contengono il filtro nel nome del file. |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | Serializza i dati sul disco locale. |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | Deserializza i dati associati a questa chiave, se presenti. |

### Vedi anche

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


