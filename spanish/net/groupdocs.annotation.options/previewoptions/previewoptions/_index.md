---
title: "PreviewOptions.PreviewOptions"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Constructor PreviewOptions. Inicializa una nueva instancia de la clase PreviewOptions"
type: docs
weight: 10
url: /es/net/groupdocs.annotation.options/previewoptions/previewoptions/
---
## PreviewOptions(CreatePageStream) {#constructor}

Inicializa una nueva instancia de la clase [`PreviewOptions`](../).

```csharp
public PreviewOptions(CreatePageStream createPageStream)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| createPageStream | CreatePageStream | Delegado que define el método para crear el flujo de vista previa de la página de salida. |

### Ver también

* delegate [CreatePageStream](../../createpagestream/)
* class [PreviewOptions](../)
* namespace [GroupDocs.Annotation.Options](../../previewoptions/)
* assembly [GroupDocs.Annotation](../../../)

---

## PreviewOptions(CreatePageStream, ReleasePageStream) {#constructor_1}

Inicializa una nueva instancia de la clase [`PreviewOptions`](../).

```csharp
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| createPageStream | CreatePageStream | Delegado que define el método para crear el flujo de vista previa de la página de salida. |
| releasePageStream | ReleasePageStream | Delegado que define el método para liberar el stream de vista previa de la página de salida. |

### Ver también

* delegate [CreatePageStream](../../createpagestream/)
* delegate [ReleasePageStream](../../releasepagestream/)
* class [PreviewOptions](../)
* namespace [GroupDocs.Annotation.Options](../../previewoptions/)
* assembly [GroupDocs.Annotation](../../../)


