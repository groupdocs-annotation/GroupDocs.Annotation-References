---
title: "열거형 AnnotationType"
second_title: "GroupDocs.Annotation for .NET API 레퍼런스"
description: "GroupDocs.Annotation.Options.AnnotationType 열거형. .NET용 GroupDocs.Annotation에서 지원하는 주석 유형을 설명하는 열거형"
type: docs
weight: 990
url: /ko/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

GroupDocs.Annotation for .NET이 지원하는 주석 유형을 설명하는 열거형입니다.

```csharp
[Flags]
public enum AnnotationType
```

### 값들

| 이름 | 값 | 설명 |
| --- | --- | --- |
| None | `0` | 기본값 |
| Area | `2` | 문서 페이지 내 직사각형 영역을 강조 표시하는 영역 주석 유형 |
| Arrow | `4` | 문서 페이지에 화살표를 그리는 주석 유형 |
| Distance | `8` | 문서 페이지 요소 간 거리를 측정하는 주석 유형 |
| Ellipse | `10` | 문서 내용의 일부를 표시하는 타원형 형태의 주석 |
| Link | `20` | 원격 리소스에 대한 하이퍼링크를 나타내는 주석 유형 |
| Point | `40` | 문서 페이지 내의 임의의 위치에 주석을 붙이는 포인트 주석 유형 |
| Polyline | `80` | 문서 페이지에 도형 및 자유형 선을 추가할 수 있는 폴리라인 주석 유형 |
| ResourcesRedaction | `100` | 텍스트 내용을 검은 사각형 뒤에 숨기는 주석 유형 |
| TextField | `200` | 색상 프레임 안에 텍스트 주석을 나타내는 텍스트 필드 주석 유형 |
| TextHighlight | `400` | 선택된 텍스트를 강조하고 주석을 다는 주석 유형 |
| TextRedaction | `800` | 선택된 텍스트의 일부를 검은 사각형으로 채우는 주석 유형. |
| TextReplacement | `1000` | 원본 텍스트를 제공된 다른 텍스트 조각으로 교체하는 주석 유형 |
| TextStrikeout | `2000` | 텍스트 조각에 취소선 스타일을 적용하는 주석 유형 |
| TextUnderline | `4000` | 텍스트에 밑줄 스타일을 적용하는 주석 유형 |
| Watermark | `8000` | 문서 페이지 위에 텍스트 워터마크를 추가하는 주석 유형 |
| Image | `10000` | 문서 페이지 내용 위에 이미지 오버레이를 추가하는 주석 유형 |
| Dropdown | `20000` | pdf 문서에 **only** 드롭다운 컴포넌트를 추가하는 컴포넌트 유형 |
| Checkbox | `21000` | pdf 문서에 체크박스를 추가하는 주석 유형 |
| Button | `22000` | pdf 문서에 버튼을 추가하는 주석 유형 |
| TextSquiggly | `2500` | 선택된 텍스트에 물결선 표시와 주석을 추가하는 주석 유형 |
| SearchText | `2700` | 문서에서 텍스트 조각을 검색하는 주석 유형 |
| All | `7FFFFFFF` | 전체 |

## 비고

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### 또 보기

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


