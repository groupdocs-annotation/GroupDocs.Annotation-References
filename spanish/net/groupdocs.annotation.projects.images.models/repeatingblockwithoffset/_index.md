---
title: "Clase RepeatingBlockWithOffset"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Clase GroupDocs.Annotation.Projects.Images.Models.RepeatingBlockWithOffset. La representación de un bloque de datos repetido con un cierto desplazamiento en el arreglo de bytes"
type: docs
weight: 1220
url: /es/net/groupdocs.annotation.projects.images.models/repeatingblockwithoffset/
---
## RepeatingBlockWithOffset class

La representación de un bloque de datos repetido con un cierto desplazamiento en la matriz de bytes.

```csharp
public class RepeatingBlockWithOffset : BlockWithOffset
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [RepeatingBlockWithOffset](repeatingblockwithoffset/#constructor)() | Crea una instancia predeterminada de RepeatingBlockWithOffset |
| [RepeatingBlockWithOffset](repeatingblockwithoffset/#constructor_1)(byte[], int, int, int) | Crea una instancia de RepeatingBlockWithOffset con valores predefinidos |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [GetLength](../../groupdocs.annotation.projects.images.models/repeatingblockwithoffset/getlength/)() | Devuelve el tamaño del bloque |
| override [RestoreBytes](../../groupdocs.annotation.projects.images.models/repeatingblockwithoffset/restorebytes/)(byte[]) | Copia los bytes del bloque al arreglo dado. |

## Campos

| Nombre | Descripción |
| --- | --- |
| [Block](../../groupdocs.annotation.projects.images.models/blockwithoffset/block/) | Bloque de bytes |
| [Offset](../../groupdocs.annotation.projects.images.models/blockwithoffset/offset/) | Información de reducción del bloque de bytes |
| [_repeatingCount](../../groupdocs.annotation.projects.images.models/repeatingblockwithoffset/_repeatingcount/) | Número de repeticiones del bloque de datos |

### Ver también

* class [BlockWithOffset](../blockwithoffset/)
* namespace [GroupDocs.Annotation.Projects.Images.Models](../../groupdocs.annotation.projects.images.models/)
* assembly [GroupDocs.Annotation](../../)


