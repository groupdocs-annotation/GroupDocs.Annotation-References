---
title: "VersionsList.AddVersion"
second_title: "GroupDocs.Annotation voor .NET API-referentie"
description: "VersionsList methode. Voeg lijst van de annotaties toe"
type: docs
weight: 40
url: /nl/net/groupdocs.annotation.models/versionslist/addversion/
---
## AddVersion(List&lt;AnnotationBase&gt;) {#addversion}

Voeg lijst van de annotaties toe.

```csharp
public void AddVersion(List<AnnotationBase> annotations)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| annotations | List`1 | Lijst van de annotaties om toe te voegen. [`AnnotationBase`](../../../groupdocs.annotation.models.annotationmodels/annotationbase/) |

### Zie ook

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)

---

## AddVersion(object, List&lt;AnnotationBase&gt;) {#addversion_1}

Voeg lijst van annotaties per versie toe.

```csharp
public void AddVersion(object newVersionKey, List<AnnotationBase> annotations)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| newVersionKey | Object | Sleutel van de versie |
| annotaties | List`1 | Lijst van de annotaties |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| Uitzondering | Gooit een uitzondering als de versie‑sleutel al bestaat |

### Zie ook

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)


