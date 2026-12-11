---
title: "VersionsList.AddVersion"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "VersionsList método. Agregar lista de las anotaciones"
type: docs
weight: 40
url: /es/net/groupdocs.annotation.models/versionslist/addversion/
---
## AddVersion(List&lt;AnnotationBase&gt;) {#addversion}

Agregar lista de anotaciones.

```csharp
public void AddVersion(List<AnnotationBase> annotations)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| annotations | List`1 | Lista de las anotaciones a agregar. [`AnnotationBase`](../../../groupdocs.annotation.models.annotationmodels/annotationbase/) |

### Ver también

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)

---

## AddVersion(object, List&lt;AnnotationBase&gt;) {#addversion_1}

Agregar lista de anotaciones por clave de versión

```csharp
public void AddVersion(object newVersionKey, List<AnnotationBase> annotations)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| newVersionKey | Object | Clave de la versión |
| anotaciones | List`1 | Lista de las anotaciones |

### Excepciones

| excepción | condición |
| --- | --- |
| Excepción | Lanza una excepción si la clave de versión ya existe |

### Ver también

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)


