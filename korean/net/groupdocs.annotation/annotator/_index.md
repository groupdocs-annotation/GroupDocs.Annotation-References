---
title: "Annotator 클래스"
second_title: "GroupDocs.Annotation for .NET API 레퍼런스"
description: "GroupDocs.Annotation.Annotator 클래스. Annotator 클래스는 다양한 형식에 걸쳐 문서 주석 작업을 관리하고 촉진하도록 설계된 GroupDocs.Annotation API의 핵심 구성 요소입니다. 다양한 주석 유형을 적용하기 위한 간소화된 인터페이스를 제공하여 주석 기능을 통합하는 주요 도구가 됩니다."
type: docs
weight: 10
url: /ko/net/groupdocs.annotation/annotator/
---
## Annotator class

'Annotator' 클래스는 GroupDocs.Annotation API의 핵심 구성 요소로, 다양한 형식에 걸쳐 문서 주석 프로세스를 관리하고 촉진하도록 설계되었습니다. 다양한 주석 유형을 적용하기 위한 간소화된 인터페이스를 제공하여 주석 기능을 통합하는 주요 도구가 됩니다.

```csharp
public class Annotator : IDisposable
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | 문서 스트림을 수락하는 annotator 클래스를 초기화합니다 |
| [Annotator](annotator/#constructor_4)(string) | 문서 경로를 수락하는 annotator 클래스를 초기화합니다 |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | 문서 스트림과 설정을 수락하는 annotator 클래스를 초기화합니다 |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | 문서 스트림과 옵션을 수락하는 annotator 클래스를 초기화합니다 |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | 문서 경로와 설정을 수락하는 annotator 클래스를 초기화합니다 |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | 문서 경로와 옵션을 수락하는 annotator 클래스를 초기화합니다 |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | 문서 스트림, 옵션 및 설정을 수락하는 annotator 클래스를 초기화합니다 |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | 문서 경로, 옵션 및 설정을 수락하는 annotator 클래스를 초기화합니다 |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | 업로드된 문서에 대한 다양한 정보를 포함합니다 |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | 처리된 페이지 수 |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | 문서 회전 각도를 지정합니다 |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | 문서에 주석을 추가합니다 |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | 문서에 주석 컬렉션을 추가합니다. |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | 해제 |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | XML 파일에서 주석을 내보냅니다. |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | 문서 주석 컬렉션을 가져옵니다. |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | 주석 유형별로 문서 주석 컬렉션을 가져옵니다. |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | 버전에서 주석을 가져옵니다. |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | 버전을 가져옵니다. |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | 문서에서 XML 파일로 주석을 가져옵니다. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | 문서에서 주석을 제거합니다. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | ID로 주석 목록에서 주석을 제거합니다. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | 문서에서 주석 컬렉션을 제거합니다. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | 제공된 주석 ID로 문서에서 주석 컬렉션을 제거합니다. |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | 주석을 추가, 업데이트 또는 제거한 후 문서를 저장합니다. |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | ID로 문서 주석을 업데이트합니다. |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | 이전 목록을 새 목록으로 교체하여 문서 주석 컬렉션을 업데이트합니다 |

## 비고

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### 또 보기

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


