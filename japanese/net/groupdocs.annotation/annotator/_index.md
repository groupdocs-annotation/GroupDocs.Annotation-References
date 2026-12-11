---
title: "クラス Annotator"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Annotator クラス。Annotator クラスは、さまざまな形式にわたる文書注釈プロセスを管理および促進するように設計された GroupDocs.Annotation API の中心コンポーネントです。多様な注釈タイプを適用するための簡潔なインターフェイスを提供し、注釈機能を統合するための主要なツールとなります。"
type: docs
weight: 10
url: /ja/net/groupdocs.annotation/annotator/
---
## Annotator class

'Annotator' クラスは GroupDocs.Annotation API の中心コンポーネントであり、さまざまな形式にわたるドキュメント注釈プロセスの管理と促進を目的としています。多様な注釈タイプを適用するための簡素化されたインターフェイスを提供し、注釈機能を統合するための主要なツールとなります。

```csharp
public class Annotator : IDisposable
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | ドキュメントストリームを受け入れる annotator クラスを初期化します |
| [Annotator](annotator/#constructor_4)(string) | ドキュメントパスを受け入れる annotator クラスを初期化します |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | ドキュメントストリームと設定を受け入れる annotator クラスを初期化します |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | ドキュメントストリームとオプションを受け入れる annotator クラスを初期化します |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | ドキュメントパスと設定を受け入れる annotator クラスを初期化します |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | ドキュメントパスとオプションを受け入れる annotator クラスを初期化します |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | ドキュメントストリーム、オプション、設定を受け入れる annotator クラスを初期化します |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | ドキュメントパス、オプション、設定を受け入れる annotator クラスを初期化します |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | アップロードされたドキュメントに関するさまざまな情報が含まれています |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | 処理されたページ数 |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | ドキュメントの回転角度を指定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | ドキュメントにアノテーションを追加します |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | ドキュメントにアノテーションのコレクションを追加します。 |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | 破棄 |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | XML ファイルからアノテーションをエクスポートします。 |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | ドキュメントのアノテーション コレクションを取得します。 |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | アノテーションの種類でドキュメントのアノテーション コレクションを取得します。 |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | バージョンからアノテーションを取得します。 |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | バージョンを取得します。 |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | ドキュメントから XML ファイルへアノテーションをインポートします。 |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | ドキュメントからアノテーションを削除します。 |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | ID によってアノテーション リストからアノテーションを削除します。 |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | ドキュメントからアノテーションのコレクションを削除します。 |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | 提供されたアノテーション ID によってドキュメントからアノテーションのコレクションを削除します。 |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | アノテーションの追加、更新、または削除の後にドキュメントを保存します。 |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | アノテーションの追加、更新、または削除の後にドキュメントを保存します。 |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | アノテーションの追加、更新、または削除の後にドキュメントを保存します。 |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | アノテーションの追加、更新、または削除の後にドキュメントを保存します。 |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | アノテーションの追加、更新、または削除の後にドキュメントを保存します。 |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | アノテーションの追加、更新、または削除の後にドキュメントを保存します。 |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | ID によってドキュメントのアノテーションを更新します。 |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | 前のリストを新しいものに置き換えてドキュメントのアノテーション コレクションを更新します |

## 備考

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### 参照

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


