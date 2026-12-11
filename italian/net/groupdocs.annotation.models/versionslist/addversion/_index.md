---
title: "VersionsList.AddVersion"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "VersionsList metodo. Aggiungi l'elenco delle annotazioni"
type: docs
weight: 40
url: /it/net/groupdocs.annotation.models/versionslist/addversion/
---
## AddVersion(List&lt;AnnotationBase&gt;) {#addversion}

Aggiungi l'elenco delle annotazioni.

```csharp
public void AddVersion(List<AnnotationBase> annotations)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| annotations | List`1 | Elenco delle annotazioni da aggiungere. [`AnnotationBase`](../../../groupdocs.annotation.models.annotationmodels/annotationbase/) |

### Vedi anche

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)

---

## AddVersion(object, List&lt;AnnotationBase&gt;) {#addversion_1}

Aggiungi elenco di annotazioni per chiave di versione

```csharp
public void AddVersion(object newVersionKey, List<AnnotationBase> annotations)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| newVersionKey | Object | Chiave della versione |
| annotazioni | List`1 | Elenco delle annotazioni |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| Eccezione | Genera un'eccezione se la chiave della versione esiste già |

### Vedi anche

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)


