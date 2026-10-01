---
title: "クラス HighlightAnnotation"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.AnnotationModels.HighlightAnnotation クラス。ハイライトアノテーションのプロパティを表します"
type: docs
weight: 250
url: /ja/net/groupdocs.annotation.models.annotationmodels/highlightannotation/
---
## HighlightAnnotation class

ハイライトアノテーションのプロパティを表します

```csharp
public class HighlightAnnotation : AnnotationBase, IEquatable<HighlightAnnotation>, 
    IHighlightAnnotation
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [HighlightAnnotation](highlightannotation/)() | `HighlightAnnotation` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/highlightannotation/backgroundcolor/) { get; set; } | ハイライトアノテーションの背景色を取得または設定します |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/highlightannotation/fontcolor/) { get; set; } | ハイライトアノテーションのテキストフォントカラーを取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/highlightannotation/opacity/) { get; set; } | ハイライトアノテーションの不透明度を取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [Points](../../groupdocs.annotation.models.annotationmodels/highlightannotation/points/) { get; set; } | テキストを含む矩形を表すポイントのコレクションを取得または設定します |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/highlightannotation/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/highlightannotation/equals/#equals_1)(HighlightAnnotation) | IEquatable Equals メソッドを使用してハイライト注釈を比較します |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/highlightannotation/equals/#equals_2)(object) | 標準の object Equals メソッドを使用してハイライト注釈を比較します |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/highlightannotation/gethashcode/)() | ハイライト注釈の HashCode を返します |

## 備考

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding highlight annotations to documents of various types: [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)

### 参照

* class [AnnotationBase](../annotationbase/)
* interface [IHighlightAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ihighlightannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


