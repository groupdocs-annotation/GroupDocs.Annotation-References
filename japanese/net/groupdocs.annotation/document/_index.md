---
title: "クラス Document"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Document クラス。さまざまなドキュメントプロパティを表します"
type: docs
weight: 50
url: /ja/net/groupdocs.annotation/document/
---
## Document class

さまざまなドキュメントプロパティを表します

```csharp
public class Document
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [Document](document/#constructor)(Stream) | `Document` クラスの新しいインスタンスを初期化します。 |
| [Document](document/#constructor_1)(Stream, string) | `Document` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Name](../../groupdocs.annotation/document/name/) { get; set; } | ドキュメント名 |
| [Password](../../groupdocs.annotation/document/password/) { get; } | ドキュメントのパスワード |
| [Stream](../../groupdocs.annotation/document/stream/) { get; } | ドキュメントストリーム |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [AddImageToDocument](../../groupdocs.annotation/document/addimagetodocument/)(string, string, int, int) | 画像品質を変更し、画像をドキュメントに追加する |
| [GeneratePreview](../../groupdocs.annotation/document/generatepreview/)(PreviewOptions) | ドキュメントページのプレビュー（各ページのスクリーンショット）を生成します。 |
| [GetDocumentInfo](../../groupdocs.annotation/document/getdocumentinfo/)() | ドキュメントに関する情報を取得します - ドキュメントの種類とサイズ、ページ数、各ページの詳細情報。 |

### 参照

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


