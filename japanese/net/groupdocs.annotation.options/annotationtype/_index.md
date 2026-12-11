---
title: "列挙体 AnnotationType"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Options.AnnotationType 列挙体。GroupDocs.Annotation for .NET がサポートする注釈タイプを記述する列挙です。"
type: docs
weight: 990
url: /ja/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

GroupDocs.Annotation for .NET がサポートする注釈タイプを記述する列挙体。

```csharp
[Flags]
public enum AnnotationType
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| None | `0` | デフォルト値 |
| Area | `2` | ドキュメントページ内の矩形領域をハイライトするエリア注釈タイプ |
| Arrow | `4` | ドキュメントページに矢印を描画する注釈タイプ |
| Distance | `8` | ドキュメントページの要素間の距離を測定する注釈タイプ |
| Ellipse | `10` | ドキュメント内容の一部をマークする楕円形の注釈 |
| Link | `20` | リモートリソースへのハイパーリンクを表すアノテーションタイプ |
| Point | `40` | ドキュメントページ内の任意の場所にコメントを付けるポイントアノテーションタイプ |
| Polyline | `80` | ドキュメントページに図形やフリーハンドラインを追加できるポリラインアノテーションタイプ |
| ResourcesRedaction | `100` | テキストコンテンツを黒い矩形の背後に隠すアノテーションタイプ |
| TextField | `200` | カラー枠内のテキストコメントを表すテキストフィールドアノテーションタイプ |
| TextHighlight | `400` | 選択されたテキストをハイライトし、コメントを付けるアノテーションタイプ |
| TextRedaction | `800` | 選択されたテキストの一部を黒い矩形で塗りつぶすアノテーションタイプ。 |
| TextReplacement | `1000` | 元のテキストを提供された別のテキストフラグメントに置き換えるアノテーションタイプ |
| TextStrikeout | `2000` | テキストフラグメントに取り消し線スタイルを付けるアノテーションタイプ |
| TextUnderline | `4000` | テキストに下線スタイルを付けるアノテーションタイプ |
| Watermark | `8000` | ドキュメントページ上にテキストの透かしを追加するアノテーションタイプ |
| Image | `10000` | ドキュメントページのコンテンツ上に画像オーバーレイを追加するアノテーションタイプ |
| Dropdown | `20000` | PDFドキュメントにドロップダウンコンポーネントを追加するコンポーネントタイプ **only** |
| Checkbox | `21000` | PDFドキュメントにチェックボックスを追加するアノテーションタイプ |
| Button | `22000` | PDFドキュメントにボタンを追加するアノテーションタイプ |
| TextSquiggly | `2500` | 選択されたテキストに波線を付け、コメントを付けるアノテーションタイプ |
| SearchText | `2700` | ドキュメント内のテキストフラグメントを検索するアノテーションタイプ |
| All | `7FFFFFFF` | すべて |

## 備考

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### 参照

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


