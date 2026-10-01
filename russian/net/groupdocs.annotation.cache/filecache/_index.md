---
title: "Класс FileCache"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Класс GroupDocs.Annotation.Cache.FileCache. Класс, позволяющий работать с локальным кэшем на диске"
type: docs
weight: 30
url: /ru/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

Класс, позволяющий работать с локальным дисковым кэшем.

```csharp
public class FileCache : ICache
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FileCache](filecache/#constructor)() | Инициализирует новый экземпляр класса `FileCache`. |
| [FileCache](filecache/#constructor_1)(string) | Инициализирует новый экземпляр класса `FileCache`. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | Возвращает все имена файлов, содержащие фильтр в имени файла. |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | Сериализует данные на локальный диск. |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | Десериализует данные, связанные с этим ключом, если они присутствуют. |

### См. также

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


