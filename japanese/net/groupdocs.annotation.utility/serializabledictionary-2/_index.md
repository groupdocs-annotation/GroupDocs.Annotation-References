---
title: "クラス SerializableDictionaryTKeyTValue"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue クラス。キーと値のシリアライズ可能なカスタム辞書コレクションを表します"
type: docs
weight: 1300
url: /ja/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

キーと値のシリアライズ可能なカスタム辞書コレクションを表します。

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| パラメーター | 説明 |
| --- | --- |
| TKey | 辞書内のキーの型です。 |
| TValue | 辞書内の値の型です。 |

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | 空でデフォルトの初期容量を持ち、キー型のデフォルトの等価比較子を使用する SerializableDictionary クラスの新しいインスタンスを初期化します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | 辞書をキーと値のペアのリストとしてシリアライズする |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | コレクションの XML スキーマを返します |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | 指定されたリーダー XmlReader からコレクションデータを読み取ります |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | 指定されたライター XmlWriter にコレクションデータを書き込みます |

### 参照

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


