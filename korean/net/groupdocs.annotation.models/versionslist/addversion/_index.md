---
title: "VersionsList.AddVersion"
second_title: "GroupDocs.Annotation for .NET API 레퍼런스"
description: "VersionsList 메서드. 주석 목록을 추가"
type: docs
weight: 40
url: /ko/net/groupdocs.annotation.models/versionslist/addversion/
---
## AddVersion(List&lt;AnnotationBase&gt;) {#addversion}

주석 목록 추가.

```csharp
public void AddVersion(List<AnnotationBase> annotations)
```

| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| annotations | List`1 | 추가할 주석 목록. [`AnnotationBase`](../../../groupdocs.annotation.models.annotationmodels/annotationbase/) |

### 또 보기

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)

---

## AddVersion(object, List&lt;AnnotationBase&gt;) {#addversion_1}

버전별 주석 목록 추가.

```csharp
public void AddVersion(object newVersionKey, List<AnnotationBase> annotations)
```

| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| newVersionKey | Object | 버전의 키 |
| 주석 | List`1 | 주석 목록 |

### 예외

| 예외 | 조건 |
| --- | --- |
| 예외 | 버전 키가 이미 존재하면 예외를 발생시킵니다 |

### 또 보기

* class [AnnotationBase](../../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* class [VersionsList](../)
* namespace [GroupDocs.Annotation.Models](../../versionslist/)
* assembly [GroupDocs.Annotation](../../../)


