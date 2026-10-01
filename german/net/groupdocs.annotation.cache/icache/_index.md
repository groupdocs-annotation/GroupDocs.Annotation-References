---
title: "Schnittstelle ICache"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Cache.ICache Schnittstelle. Definiert Methoden, die für das Speichern des gerenderten Dokuments und des Dokumentressourcen-Caches erforderlich sind."
type: docs
weight: 40
url: /de/net/groupdocs.annotation.cache/icache/
---
## ICache interface

Definiert Methoden, die zum Speichern des gerenderten Dokuments und des Dokumentressourcen-Caches erforderlich sind.

```csharp
public interface ICache
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | Gibt alle Schlüssel zurück, die dem Filter entsprechen. |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | Fügt einen Cache-Eintrag in den Cache ein. |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | Liest den Eintrag, der mit diesem Schlüssel verknüpft ist, falls vorhanden. |

### Siehe auch

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


