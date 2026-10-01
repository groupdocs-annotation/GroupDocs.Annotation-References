---
title: "VersionsList.AddVersion"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "VersionsList méthode. Ajouter la liste des annotations"
type: docs
weight: 40
url: /fr/net/groupdocs.annotation.models/versionslist/addversion/
---
## AddVersion(List&lt;AnnotationBase&gt;) {#addversion}

Ajouter la liste des annotations.

```csharp
public void AddVersion(List<AnnotationBase> annotations)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| annotations | List`1 | Liste des annotations à ajouter. [`AnnotationBase`](../../../groupdocs.annotation.models.annotationmodels/annotationbase/) |

### Voir aussi

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)

---

## AddVersion(object, List&lt;AnnotationBase&gt;) {#addversion_1}

Ajouter la liste des annotations par version

```csharp
public void AddVersion(object newVersionKey, List<AnnotationBase> annotations)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| newVersionKey | Objet | Clé de la version |
| annotations | List`1 | Liste des annotations |

### Exceptions

| exception | condition |
| --- | --- |
| Exception | Lance une exception si la clé de version existe déjà |

### Voir aussi

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)


