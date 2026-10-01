---
title: "VersionsList.AddVersion"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "VersionsList Methode. Liste der Annotationen hinzufügen"
type: docs
weight: 40
url: /de/net/groupdocs.annotation.models/versionslist/addversion/
---
## AddVersion(List&lt;AnnotationBase&gt;) {#addversion}

Liste der Anmerkungen hinzufügen.

```csharp
public void AddVersion(List<AnnotationBase> annotations)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| annotations | List`1 | Liste der hinzuzufügenden Annotationen. [`AnnotationBase`](../../../groupdocs.annotation.models.annotationmodels/annotationbase/) |

### Siehe auch

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)

---

## AddVersion(object, List&lt;AnnotationBase&gt;) {#addversion_1}

Liste von Anmerkungen pro Versionsschlüssel hinzufügen.

```csharp
public void AddVersion(object newVersionKey, List<AnnotationBase> annotations)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| newVersionKey | Objekt | Schlüssel der Version |
| Annotationen | List`1 | Liste der Annotationen |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| Ausnahme | Wirft eine Ausnahme, wenn der Versionsschlüssel bereits existiert |

### Siehe auch

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)


