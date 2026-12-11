---
title: "Klasse FileCache"
second_title: "GroupDocs.Annotation voor .NET API-referentie"
description: "GroupDocs.Annotation.Cache.FileCache klasse. Klasse die het mogelijk maakt om met de lokale on-disk cache te werken."
type: docs
weight: 30
url: /nl/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

Klasse die het werken met de lokale cache op schijf mogelijk maakt.

```csharp
public class FileCache : ICache
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [FileCache](filecache/#constructor)() | Initialiseert een nieuw exemplaar van de `FileCache` klasse. |
| [FileCache](filecache/#constructor_1)(string) | Initialiseert een nieuw exemplaar van de `FileCache` klasse. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | Retourneert alle bestandsnamen die de filter bevatten in de bestandsnaam. |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | Serialiseert gegevens naar de lokale schijf. |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | Deserialiseert gegevens die aan deze sleutel zijn gekoppeld, indien aanwezig. |

### Zie ook

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


