---
title: "VersionsList.AddVersion"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "VersionsList 方法。添加注释列表"
type: docs
weight: 40
url: /zh/net/groupdocs.annotation.models/versionslist/addversion/
---
## AddVersion(List&lt;AnnotationBase&gt;) {#addversion}

添加注释列表。

```csharp
public void AddVersion(List<AnnotationBase> annotations)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| annotations | List`1 | 要添加的注释列表。[`AnnotationBase`](../../../groupdocs.annotation.models.annotationmodels/annotationbase/) |

### 另见

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)

---

## AddVersion(object, List&lt;AnnotationBase&gt;) {#addversion_1}

为每个版本键添加注释列表。

```csharp
public void AddVersion(object newVersionKey, List<AnnotationBase> annotations)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newVersionKey | Object | 版本的键 |
| 注释 | List`1 | 注释列表 |

### 异常

| 异常 | 条件 |
| --- | --- |
| 异常 | 如果版本键已存在，则抛出异常 |

### 另见

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)


