---
title: "Document 클래스"
second_title: "GroupDocs.Annotation for .NET API 레퍼런스"
description: "GroupDocs.Annotation.Document 클래스. 다양한 문서 속성을 나타냅니다"
type: docs
weight: 50
url: /ko/net/groupdocs.annotation/document/
---
## Document class

다양한 문서 속성을 나타냅니다

```csharp
public class Document
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Document](document/#constructor)(Stream) | `Document` 클래스의 새 인스턴스를 초기화합니다. |
| [Document](document/#constructor_1)(Stream, string) | `Document` 클래스의 새 인스턴스를 초기화합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Name](../../groupdocs.annotation/document/name/) { get; set; } | 문서 이름 |
| [Password](../../groupdocs.annotation/document/password/) { get; } | 문서 비밀번호 |
| [Stream](../../groupdocs.annotation/document/stream/) { get; } | 문서 스트림 |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [AddImageToDocument](../../groupdocs.annotation/document/addimagetodocument/)(string, string, int, int) | 이미지 품질을 변경하고 이미지를 문서에 추가 |
| [GeneratePreview](../../groupdocs.annotation/document/generatepreview/)(PreviewOptions) | 문서 페이지 미리보기를 생성합니다 (각 페이지의 스크린샷). |
| [GetDocumentInfo](../../groupdocs.annotation/document/getdocumentinfo/)() | 문서에 대한 정보를 가져옵니다 - 문서 유형 및 크기, 페이지 수 및 각 페이지에 대한 자세한 정보. |

### 또 보기

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


