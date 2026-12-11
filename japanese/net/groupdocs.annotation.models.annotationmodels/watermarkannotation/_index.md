---
title: "クラス WatermarkAnnotation"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.AnnotationModels.WatermarkAnnotation クラス。透かし注釈のプロパティを表します"
type: docs
weight: 760
url: /ja/net/groupdocs.annotation.models.annotationmodels/watermarkannotation/
---
## WatermarkAnnotation class

透かしアノテーションのプロパティを表します

```csharp
public class WatermarkAnnotation : AnnotationBase, IEquatable<WatermarkAnnotation>, 
    IWatermarkAnnotation
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [WatermarkAnnotation](watermarkannotation/)() | `WatermarkAnnotation` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Angle](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/angle/) { get; set; } | 透かし注釈の回転角度を取得または設定します |
| [AutoScale](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/autoscale/) { get; set; } | 透かし注釈の自動スケールを取得または設定します |
| [Box](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/box/) { get; set; } | 透かし注釈の位置を取得または設定します |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontcolor/) { get; set; } | 透かし注釈のテキスト色を取得または設定します |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontfamily/) { get; set; } | 透かし注釈のテキストフォントファミリを取得または設定します |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontsize/) { get; set; } | 透かし注釈のテキストサイズを取得または設定します |
| [HorizontalAlignment](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/horizontalalignment/) { get; set; } | 文書上の透かしの水平配置を取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/opacity/) { get; set; } | 透かし注釈の不透明度を取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Text](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/text/) { get; set; } | 透かしテキストを取得または設定します |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |
| [VerticalAlignment](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/verticalalignment/) { get; set; } | ドキュメント上の透かしの垂直位置を取得または設定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/equals/#equals_2)(object) | 標準のオブジェクト Equals メソッドを使用して透かし注釈を比較します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/equals/#equals_1)(WatermarkAnnotation) | IEquatable Equals メソッドを使用して透かし注釈を比較します |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/gethashcode/)() | 透かし注釈の HashCode を返します |

## 備考

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding watermark annotations to documents of various types: [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)

### 参照

* class [AnnotationBase](../annotationbase/)
* interface [IWatermarkAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iwatermarkannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


