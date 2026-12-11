---
title: "クラス FileCache"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Cache.FileCache クラス。ローカルのオンディスクキャッシュを操作できるクラスです"
type: docs
weight: 30
url: /ja/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

ローカルのディスク上キャッシュを操作できるクラス。

```csharp
public class FileCache : ICache
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [FileCache](filecache/#constructor)() | `FileCache` クラスの新しいインスタンスを初期化します。 |
| [FileCache](filecache/#constructor_1)(string) | `FileCache` クラスの新しいインスタンスを初期化します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | ファイル名にフィルタが含まれるすべてのファイル名を返します。 |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | データをローカルディスクにシリアライズします。 |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | このキーに関連付けられたデータが存在すればデシリアライズします。 |

### 参照

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


