---
title: "클래스 AnnotationBase"
second_title: "GroupDocs.Annotation for .NET API 레퍼런스"
description: "GroupDocs.Annotation.Models.AnnotationModels.AnnotationBase 클래스. 모든 주석 유형의 기본 클래스. 기본 주석 정보를 포함합니다"
type: docs
weight: 200
url: /ko/net/groupdocs.annotation.models.annotationmodels/annotationbase/
---
## AnnotationBase class

모든 주석 유형의 기본 클래스입니다. 기본 주석 정보를 포함합니다.

```csharp
public abstract class AnnotationBase : ICloneable, IEquatable<AnnotationBase>
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 주석 생성 날짜를 가져오거나 설정합니다 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 주석 고유 식별자를 가져오거나 설정합니다. 이 필드는 자동 증가됩니다. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 주석 메시지를 가져오거나 설정합니다 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 주석이 위치해야 하는 페이지 번호 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 주석에 첨부된 답글(댓글) 목록 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 텍스트의 이전 상태를 저장합니다. 주석을 달기 전 상태 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 주석 유형을 가져오거나 설정합니다 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 주석 작성자를 가져오거나 설정합니다 |

## 메서드

| 이름 | 설명 |
| --- | --- |
| virtual [Clone](../../groupdocs.annotation.models.annotationmodels/annotationbase/clone/)() | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals)(AnnotationBase) | IEquatable Equals 메서드를 사용하여 기본 주석을 비교합니다 |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals_1)(object) | 표준 객체 Equals 메서드를 사용하여 기본 주석을 비교합니다 |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/annotationbase/gethashcode/)() | AnnotationBase의 Message, PageNumber 및 Type 속성의 HashCode를 반환합니다 |

### 또 보기

* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


