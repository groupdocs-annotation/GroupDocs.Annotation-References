---
title: "인터페이스 ICache"
second_title: "GroupDocs.Annotation for .NET API 레퍼런스"
description: "GroupDocs.Annotation.Cache.ICache 인터페이스. 렌더링된 문서 및 문서 리소스 캐시를 저장하는 데 필요한 메서드를 정의합니다."
type: docs
weight: 40
url: /ko/net/groupdocs.annotation.cache/icache/
---
## ICache interface

렌더링된 문서 및 문서 리소스 캐시를 저장하는 데 필요한 메서드를 정의합니다.

```csharp
public interface ICache
```

## 메서드

| 이름 | 설명 |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | 필터와 일치하는 모든 키를 반환합니다. |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | 캐시 항목을 캐시에 삽입합니다. |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | 해당 키와 연결된 항목이 존재한다면 가져옵니다. |

### 또 보기

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


