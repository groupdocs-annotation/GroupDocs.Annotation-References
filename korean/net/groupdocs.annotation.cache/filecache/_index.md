---
title: "클래스 FileCache"
second_title: "GroupDocs.Annotation for .NET API 레퍼런스"
description: "GroupDocs.Annotation.Cache.FileCache 클래스. 로컬 온디스크 캐시와 작업할 수 있도록 하는 클래스"
type: docs
weight: 30
url: /ko/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

로컬 디스크 캐시와 작업할 수 있는 클래스를 제공합니다.

```csharp
public class FileCache : ICache
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [FileCache](filecache/#constructor)() | `FileCache` 클래스의 새 인스턴스를 초기화합니다. |
| [FileCache](filecache/#constructor_1)(string) | `FileCache` 클래스의 새 인스턴스를 초기화합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | 파일 이름에 필터가 포함된 모든 파일 이름을 반환합니다. |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | 데이터를 로컬 디스크에 직렬화합니다. |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | 해당 키와 연결된 데이터를 존재한다면 역직렬화합니다. |

### 또 보기

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


