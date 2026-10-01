---
title: "Interface ICache"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Interface GroupDocs.Annotation.Cache.ICache. Définit les méthodes requises pour stocker le cache du document rendu et des ressources du document"
type: docs
weight: 40
url: /fr/net/groupdocs.annotation.cache/icache/
---
## ICache interface

Définit les méthodes requises pour stocker le cache du document rendu et des ressources du document.

```csharp
public interface ICache
```

## Méthodes

| Nom | Description |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | Renvoie toutes les clés correspondant au filtre. |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | Insère une entrée de cache dans le cache. |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | Obtient l'entrée associée à cette clé si elle est présente. |

### Voir aussi

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


