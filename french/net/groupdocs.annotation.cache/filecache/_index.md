---
title: "Classe FileCache"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Classe GroupDocs.Annotation.Cache.FileCache. Classe qui permet de travailler avec le cache local sur disque"
type: docs
weight: 30
url: /fr/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

Classe qui permet de travailler avec le cache local sur disque.

```csharp
public class FileCache : ICache
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [FileCache](filecache/#constructor)() | Initialise une nouvelle instance de la classe `FileCache`. |
| [FileCache](filecache/#constructor_1)(string) | Initialise une nouvelle instance de la classe `FileCache`. |

## Méthodes

| Nom | Description |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | Renvoie tous les noms de fichiers qui contiennent le filtre dans le nom de fichier. |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | Sérialise les données sur le disque local. |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | Désérialise les données associées à cette clé si elles sont présentes. |

### Voir aussi

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


