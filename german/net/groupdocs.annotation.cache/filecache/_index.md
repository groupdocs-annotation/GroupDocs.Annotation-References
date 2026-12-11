---
title: "Klasse FileCache"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Cache.FileCache Klasse. Klasse, die die Arbeit mit dem lokalen Festplatten-Cache ermöglicht"
type: docs
weight: 30
url: /de/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

Klasse, die die Arbeit mit dem lokalen Festplattencache ermöglicht.

```csharp
public class FileCache : ICache
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [FileCache](filecache/#constructor)() | Initialisiert eine neue Instanz der `FileCache` Klasse. |
| [FileCache](filecache/#constructor_1)(string) | Initialisiert eine neue Instanz der `FileCache` Klasse. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | Gibt alle Dateinamen zurück, die den Filter im Dateinamen enthalten. |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | Serialisiert Daten auf die lokale Festplatte. |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | Deserialisiert Daten, die mit diesem Schlüssel verknüpft sind, falls vorhanden. |

### Siehe auch

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


