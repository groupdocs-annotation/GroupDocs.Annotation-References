---
title: "クラス TextFieldAnnotation"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.AnnotationModels.TextFieldAnnotation クラス。テキストフィールドアノテーションのプロパティを表します"
type: docs
weight: 730
url: /ja/net/groupdocs.annotation.models.annotationmodels/textfieldannotation/
---
## TextFieldAnnotation class

テキストフィールドアノテーションのプロパティを表します

```csharp
public class TextFieldAnnotation : AnnotationBase, IEquatable<TextFieldAnnotation>, 
    ITextFieldAnnotation
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [TextFieldAnnotation](textfieldannotation/)() | `TextFieldAnnotation` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/backgroundcolor/) { get; set; } | テキストフィールドアノテーションの背景色を取得または設定します |
| [Box](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/box/) { get; set; } | テキストフィールドアノテーションの位置を取得または設定します |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontcolor/) { get; set; } | テキストフィールドアノテーションのテキストフォントカラーを取得または設定します |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontfamily/) { get; set; } | テキストフィールドアノテーションのテキストフォントファミリーを取得または設定します |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontsize/) { get; set; } | テキストフィールドアノテーションのフォントサイズを取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/opacity/) { get; set; } | テキストフィールドアノテーションの不透明度を取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/pencolor/) { get; set; } | テキストフィールドアノテーションのペンカラーを取得または設定します |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/penstyle/) { get; set; } | テキストフィールドアノテーションのペンスタイルを取得または設定します |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/penwidth/) { get; set; } | テキストフィールドアノテーションのペン幅を取得または設定します |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Text](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/text/) { get; set; } | テキストフィールドアノテーションのテキストを取得または設定します |
| [TextHorizontalAlignment](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/texthorizontalalignment/) { get; set; } | テキストの水平配置を取得または設定します |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/equals/#equals_2)(object) | 標準のオブジェクト Equals メソッドを使用してテキストフィールドアノテーションを比較します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/equals/#equals_1)(TextFieldAnnotation) | IEquatable Equals メソッドを使用してテキストフィールドアノテーションを比較します |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/gethashcode/)() | テキストフィールドアノテーションのハッシュコードを返します |

## 備考

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding text field annotations to documents of various types: [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)

### 参照

* class [AnnotationBase](../annotationbase/)
* interface [ITextFieldAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextfieldannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


