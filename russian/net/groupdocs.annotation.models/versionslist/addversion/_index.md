---
title: "VersionsList.AddVersion"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Метод VersionsList. Добавить список аннотаций"
type: docs
weight: 40
url: /ru/net/groupdocs.annotation.models/versionslist/addversion/
---
## AddVersion(List&lt;AnnotationBase&gt;) {#addversion}

Добавить список аннотаций.

```csharp
public void AddVersion(List<AnnotationBase> annotations)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| annotations | List`1 | Список аннотаций для добавления. [`AnnotationBase`](../../../groupdocs.annotation.models.annotationmodels/annotationbase/) |

### См. также

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)

---

## AddVersion(object, List&lt;AnnotationBase&gt;) {#addversion_1}

Добавить список аннотаций для ключа версии

```csharp
public void AddVersion(object newVersionKey, List<AnnotationBase> annotations)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| newVersionKey | Object | Ключ версии |
| аннотации | List`1 | Список аннотаций |

### Исключения

| исключение | условие |
| --- | --- |
| Исключение | Выбрасывает исключение, если ключ версии уже существует |

### См. также

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)


