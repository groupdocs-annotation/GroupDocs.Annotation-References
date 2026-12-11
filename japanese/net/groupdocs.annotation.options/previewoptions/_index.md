---
title: "クラス PreviewOptions"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Options.PreviewOptions クラス。ドキュメントのプレビューオプションを表します"
type: docs
weight: 1030
url: /ja/net/groupdocs.annotation.options/previewoptions/
---
## PreviewOptions class

ドキュメントプレビューオプションを表します。

```csharp
public class PreviewOptions
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [PreviewOptions](previewoptions/#constructor)(CreatePageStream) | `PreviewOptions` クラスの新しいインスタンスを初期化します。 |
| [PreviewOptions](previewoptions/#constructor_1)(CreatePageStream, ReleasePageStream) | `PreviewOptions` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [CreatePageStream](../../groupdocs.annotation.options/previewoptions/createpagestream/) { get; set; } | 出力ページプレビュー ストリームを作成するメソッドを定義するデリゲート。 |
| [Height](../../groupdocs.annotation.options/previewoptions/height/) { get; set; } | ページプレビューの高さ。 |
| [PageNumbers](../../groupdocs.annotation.options/previewoptions/pagenumbers/) { get; set; } | プレビュー対象となるページ番号。 |
| [PreviewFormat](../../groupdocs.annotation.options/previewoptions/previewformat/) { get; set; } | プレビュー画像の形式。 |
| [ReleasePageStream](../../groupdocs.annotation.options/previewoptions/releasepagestream/) { get; set; } | 出力ページプレビュー ストリームを削除するメソッドを定義するデリゲート |
| [RenderAnnotations](../../groupdocs.annotation.options/previewoptions/renderannotations/) { get; set; } | プレビューでアノテーションが生成されるかどうかを制御するプロパティです。デフォルト状態 - true。 |
| [RenderComments](../../groupdocs.annotation.options/previewoptions/rendercomments/) { get; set; } | プレビューでコメントが生成されるかどうかを制御するプロパティです。デフォルト状態 - true。現在、MS Word ドキュメントでのみサポートされています |
| [Resolution](../../groupdocs.annotation.options/previewoptions/resolution/) { get; set; } | 生成された画像の解像度（ドット毎インチ）を取得または設定します。 |
| [Width](../../groupdocs.annotation.options/previewoptions/width/) { get; set; } | ページプレビューの幅。 |
| [WorksheetColumns](../../groupdocs.annotation.options/previewoptions/worksheetcolumns/) { get; set; } | 生成するワークシートの列。指定された順序で生成が進行します。 |

### 参照

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


