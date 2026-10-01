---
title: "Класс RepeatingBlockWithOffset"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Класс GroupDocs.Annotation.Projects.Images.Models.RepeatingBlockWithOffset. Представление повторяющегося блока данных с определённым смещением в массиве байтов"
type: docs
weight: 1220
url: /ru/net/groupdocs.annotation.projects.images.models/repeatingblockwithoffset/
---
## RepeatingBlockWithOffset class

Представление повторяющегося блока данных с определённым смещением в массиве байтов.

```csharp
public class RepeatingBlockWithOffset : BlockWithOffset
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [RepeatingBlockWithOffset](repeatingblockwithoffset/#constructor)() | Создаёт экземпляр RepeatingBlockWithOffset со значениями по умолчанию |
| [RepeatingBlockWithOffset](repeatingblockwithoffset/#constructor_1)(byte[], int, int, int) | Создаёт экземпляр RepeatingBlockWithOffset с предопределёнными значениями |

## Методы

| Имя | Описание |
| --- | --- |
| override [GetLength](../../groupdocs.annotation.projects.images.models/repeatingblockwithoffset/getlength/)() | Возвращает размер блока |
| override [RestoreBytes](../../groupdocs.annotation.projects.images.models/repeatingblockwithoffset/restorebytes/)(byte[]) | Копирует байты блока в заданный массив. |

## Поля

| Имя | Описание |
| --- | --- |
| [Block](../../groupdocs.annotation.projects.images.models/blockwithoffset/block/) | Байт-блок |
| [Offset](../../groupdocs.annotation.projects.images.models/blockwithoffset/offset/) | Информация о сокращении байтового блока |
| [_repeatingCount](../../groupdocs.annotation.projects.images.models/repeatingblockwithoffset/_repeatingcount/) | Количество повторений блока данных |

### См. также

* class [BlockWithOffset](../blockwithoffset/)
* namespace [GroupDocs.Annotation.Projects.Images.Models](../../groupdocs.annotation.projects.images.models/)
* assembly [GroupDocs.Annotation](../../)


