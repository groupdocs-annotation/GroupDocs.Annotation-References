---
title: "클래스 ArrowAnnotation"
second_title: "GroupDocs.Annotation for .NET API 레퍼런스"
description: "GroupDocs.Annotation.Models.AnnotationModels.ArrowAnnotation 클래스. 화살표 주석 속성을 나타냅니다"
type: docs
weight: 220
url: /ko/net/groupdocs.annotation.models.annotationmodels/arrowannotation/
---
## ArrowAnnotation class

화살표 주석 속성을 나타냅니다.

```csharp
public class ArrowAnnotation : AnnotationBase, IArrowAnnotation, IEquatable<ArrowAnnotation>
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [ArrowAnnotation](arrowannotation/)() | `ArrowAnnotation` 클래스의 새 인스턴스를 초기화합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/arrowannotation/box/) { get; set; } | 화살표 주석 위치를 가져오거나 설정합니다 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 주석 생성 날짜를 가져오거나 설정합니다 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 주석 고유 식별자를 가져오거나 설정합니다. 이 필드는 자동 증가됩니다. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 주석 메시지를 가져오거나 설정합니다 |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/arrowannotation/opacity/) { get; set; } | 화살표 주석 불투명도를 가져오거나 설정합니다 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 주석이 위치해야 하는 페이지 번호 |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/arrowannotation/pencolor/) { get; set; } | 화살표 주석 펜 색상을 가져오거나 설정합니다 |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/arrowannotation/penstyle/) { get; set; } | 화살표 주석 펜 스타일을 가져오거나 설정합니다 |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/arrowannotation/penwidth/) { get; set; } | 화살표 주석 펜 두께를 가져오거나 설정합니다 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 주석에 첨부된 답글(댓글) 목록 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 텍스트의 이전 상태를 저장합니다. 주석을 달기 전 상태 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 주석 유형을 가져오거나 설정합니다 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 주석 작성자를 가져오거나 설정합니다 |

## 메서드

| 이름 | 설명 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/arrowannotation/clone/)() | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals 메서드를 사용하여 기본 주석을 비교합니다 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/arrowannotation/equals/#equals_1)(ArrowAnnotation) | IEquatable Equals 메서드를 사용하여 영역 주석을 비교합니다 |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/arrowannotation/equals/#equals_2)(object) | 표준 객체 Equals 메서드를 사용하여 화살표 주석을 비교합니다 |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/arrowannotation/gethashcode/)() | 화살표 주석의 HashCode를 반환합니다 |

## 비고

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding arrow annotations to documents of various types: [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)

### 또 보기

* class [AnnotationBase](../annotationbase/)
* interface [IArrowAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iarrowannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


