---
title: "클래스 WatermarkAnnotation"
second_title: "GroupDocs.Annotation for .NET API 레퍼런스"
description: "GroupDocs.Annotation.Models.AnnotationModels.WatermarkAnnotation 클래스. 워터마크 주석 속성을 나타냅니다"
type: docs
weight: 760
url: /ko/net/groupdocs.annotation.models.annotationmodels/watermarkannotation/
---
## WatermarkAnnotation class

워터마크 주석 속성을 나타냅니다

```csharp
public class WatermarkAnnotation : AnnotationBase, IEquatable<WatermarkAnnotation>, 
    IWatermarkAnnotation
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [WatermarkAnnotation](watermarkannotation/)() | `WatermarkAnnotation` 클래스의 새 인스턴스를 초기화합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Angle](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/angle/) { get; set; } | 워터마크 주석 회전 각도를 가져오거나 설정합니다 |
| [AutoScale](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/autoscale/) { get; set; } | 워터마크 주석의 자동 스케일을 가져오거나 설정합니다 |
| [Box](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/box/) { get; set; } | 워터마크 주석 위치를 가져오거나 설정합니다 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 주석 생성 날짜를 가져오거나 설정합니다 |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontcolor/) { get; set; } | 워터마크 주석 텍스트 색을 가져오거나 설정합니다 |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontfamily/) { get; set; } | 워터마크 주석 텍스트 글꼴 패밀리를 가져오거나 설정합니다 |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontsize/) { get; set; } | 워터마크 주석 텍스트 크기를 가져오거나 설정합니다 |
| [HorizontalAlignment](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/horizontalalignment/) { get; set; } | 문서에서 워터마크 수평 정렬을 가져오거나 설정합니다 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 주석 고유 식별자를 가져오거나 설정합니다. 이 필드는 자동 증가됩니다. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 주석 메시지를 가져오거나 설정합니다 |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/opacity/) { get; set; } | 워터마크 주석 불투명도를 가져오거나 설정합니다 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 주석이 위치해야 하는 페이지 번호 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 주석에 첨부된 답글(댓글) 목록 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 텍스트의 이전 상태를 저장합니다. 주석을 달기 전 상태 |
| [Text](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/text/) { get; set; } | 워터마크 텍스트를 가져오거나 설정합니다 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 주석 유형을 가져오거나 설정합니다 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 주석 작성자를 가져오거나 설정합니다 |
| [VerticalAlignment](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/verticalalignment/) { get; set; } | 문서에서 워터마크 수직 정렬을 가져오거나 설정합니다 |

## 메서드

| 이름 | 설명 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/clone/)() | 동일한 값을 가진 새 인스턴스를 반환합니다 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals 메서드를 사용하여 기본 주석을 비교합니다 |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/equals/#equals_2)(object) | 표준 객체 Equals 메서드를 사용하여 워터마크 주석을 비교합니다 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/equals/#equals_1)(WatermarkAnnotation) | IEquatable Equals 메서드를 사용하여 워터마크 주석을 비교합니다 |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/gethashcode/)() | 워터마크 주석의 HashCode를 반환합니다 |

## 비고

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding watermark annotations to documents of various types: [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)

### 또 보기

* class [AnnotationBase](../annotationbase/)
* interface [IWatermarkAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iwatermarkannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


