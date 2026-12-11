---
title: "Интерфейс ICache"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Интерфейс GroupDocs.Annotation.Cache.ICache. Определяет методы, необходимые для хранения кэша отрисованных документов и ресурсов документов"
type: docs
weight: 40
url: /ru/net/groupdocs.annotation.cache/icache/
---
## ICache interface

Определяет методы, необходимые для хранения кэша отрисованного документа и ресурсов документа.

```csharp
public interface ICache
```

## Методы

| Имя | Описание |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | Возвращает все ключи, соответствующие фильтру. |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | Вставляет запись в кэш. |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | Получает запись, связанную с этим ключом, если она присутствует. |

### См. также

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


