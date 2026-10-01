---
title: "SerializableDictionaryTKeyTValue 클래스"
second_title: "GroupDocs.Annotation for .NET API 레퍼런스"
description: "GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue 클래스. 키와 값의 직렬화 가능한 사용자 정의 사전 컬렉션을 나타냅니다"
type: docs
weight: 1300
url: /ko/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

키와 값의 직렬화 가능한 사용자 정의 사전 컬렉션을 나타냅니다.

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| 매개변수 | 설명 |
| --- | --- |
| TKey | 사전에서 키의 유형입니다. |
| TValue | 사전에서 값의 유형입니다. |

## 생성자

| 이름 | 설명 |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | 빈 SerializableDictionary 클래스의 새 인스턴스를 초기화하고, 기본 초기 용량을 가지며, 키 유형에 대한 기본 등가 비교자를 사용합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | 사전을 키-값 쌍 목록으로 직렬화합니다 |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | 컬렉션의 XML 스키마를 반환합니다 |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | 주어진 XmlReader 리더에서 컬렉션 데이터를 읽습니다 |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | 주어진 XmlWriter 라이터에 컬렉션 데이터를 씁니다 |

### 또 보기

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


