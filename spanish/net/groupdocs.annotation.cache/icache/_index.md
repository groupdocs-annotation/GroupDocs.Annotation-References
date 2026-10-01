---
title: "Interfaz ICache"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Interfaz GroupDocs.Annotation.Cache.ICache. Define los métodos requeridos para almacenar la caché de documentos renderizados y recursos de documentos"
type: docs
weight: 40
url: /es/net/groupdocs.annotation.cache/icache/
---
## ICache interface

Define los métodos necesarios para almacenar la caché del documento renderizado y los recursos del documento.

```csharp
public interface ICache
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | Devuelve todas las claves que coinciden con el filtro. |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | Inserta una entrada en la caché. |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | Obtiene la entrada asociada a esta clave si está presente. |

### Ver también

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


