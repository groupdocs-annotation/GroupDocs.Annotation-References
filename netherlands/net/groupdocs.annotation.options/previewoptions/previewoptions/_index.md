---
title: "PreviewOptions.PreviewOptions"
second_title: "GroupDocs.Annotation voor .NET API-referentie"
description: "PreviewOptions-constructor. Initialiseert een nieuwe instantie van de PreviewOptions-klasse"
type: docs
weight: 10
url: /nl/net/groupdocs.annotation.options/previewoptions/previewoptions/
---
## PreviewOptions(CreatePageStream) {#constructor}

Initialiseert een nieuwe instantie van de [`PreviewOptions`](../)-klasse.

```csharp
public PreviewOptions(CreatePageStream createPageStream)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| createPageStream | CreatePageStream | Delegate die de methode definieert om een uitvoerpagina-voorbeeldstroom te maken. |

### Zie ook

* delegate [CreatePageStream](../../createpagestream/)
* class [PreviewOptions](../)
* namespace [GroupDocs.Annotation.Options](../../previewoptions/)
* assembly [GroupDocs.Annotation](../../../)

---

## PreviewOptions(CreatePageStream, ReleasePageStream) {#constructor_1}

Initialiseert een nieuwe instantie van de [`PreviewOptions`](../)-klasse.

```csharp
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| createPageStream | CreatePageStream | Delegate die de methode definieert om een uitvoerpagina-voorbeeldstroom te maken. |
| releasePageStream | ReleasePageStream | Delegate die de methode definieert om de uitvoer-pagina-previewstream vrij te geven. |

### Zie ook

* delegate [CreatePageStream](../../createpagestream/)
* delegate [ReleasePageStream](../../releasepagestream/)
* class [PreviewOptions](../)
* namespace [GroupDocs.Annotation.Options](../../previewoptions/)
* assembly [GroupDocs.Annotation](../../../)


