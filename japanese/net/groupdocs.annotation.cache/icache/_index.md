---
title: "インターフェイス ICache"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Cache.ICache インターフェイス。レンダリングされたドキュメントとドキュメントリソースのキャッシュを保存するために必要なメソッドを定義します"
type: docs
weight: 40
url: /ja/net/groupdocs.annotation.cache/icache/
---
## ICache interface

レンダリングされたドキュメントおよびドキュメントリソースのキャッシュを保存するために必要なメソッドを定義します。

```csharp
public interface ICache
```

## メソッド

| 名前 | 説明 |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | フィルタに一致するすべてのキーを返します。 |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | キャッシュにエントリを挿入します。 |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | このキーに関連付けられたエントリが存在すれば取得します。 |

### 参照

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


