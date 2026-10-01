---
title: "VersionsList.AddVersion"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "VersionsList メソッド。注釈のリストを追加"
type: docs
weight: 40
url: /ja/net/groupdocs.annotation.models/versionslist/addversion/
---
## AddVersion(List&lt;AnnotationBase&gt;) {#addversion}

注釈のリストを追加。

```csharp
public void AddVersion(List<AnnotationBase> annotations)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| annotations | List`1 | 追加する注釈のリスト。[`AnnotationBase`](../../../groupdocs.annotation.models.annotationmodels/annotationbase/) |

### 参照

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)

---

## AddVersion(object, List&lt;AnnotationBase&gt;) {#addversion_1}

バージョン ley ごとの注釈リストを追加。

```csharp
public void AddVersion(object newVersionKey, List<AnnotationBase> annotations)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| newVersionKey | Object | バージョンのキー |
| 注釈 | List`1 | 注釈のリスト |

### 例外

| 例外 | 条件 |
| --- | --- |
| 例外 | バージョンキーがすでに存在する場合、例外をスローします |

### 参照

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)


