---
title: "Clase FileCache"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Clase GroupDocs.Annotation.Cache.FileCache. Clase que permite trabajar con la caché local en disco"
type: docs
weight: 30
url: /es/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

Clase que permite trabajar con la caché local en disco.

```csharp
public class FileCache : ICache
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [FileCache](filecache/#constructor)() | Inicializa una nueva instancia de la clase `FileCache`. |
| [FileCache](filecache/#constructor_1)(string) | Inicializa una nueva instancia de la clase `FileCache`. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | Devuelve todos los nombres de archivo que contienen el filtro en el nombre del archivo. |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | Serializa datos al disco local. |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | Deserializa datos asociados con esta clave si están presentes. |

### Ver también

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


