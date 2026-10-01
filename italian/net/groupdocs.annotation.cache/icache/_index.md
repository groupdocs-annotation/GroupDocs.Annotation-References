---
title: "Interfaccia ICache"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Interfaccia GroupDocs.Annotation.Cache.ICache. Definisce i metodi richiesti per memorizzare la cache del documento renderizzato e delle risorse del documento."
type: docs
weight: 40
url: /it/net/groupdocs.annotation.cache/icache/
---
## ICache interface

Definisce i metodi richiesti per memorizzare la cache del documento renderizzato e delle risorse del documento.

```csharp
public interface ICache
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | Restituisce tutte le chiavi corrispondenti al filtro. |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | Inserisce una voce nella cache. |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | Ottiene la voce associata a questa chiave, se presente. |

### Vedi anche

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


