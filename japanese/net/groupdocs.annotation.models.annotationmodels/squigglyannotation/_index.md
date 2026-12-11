---
title: "クラス SquigglyAnnotation"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.AnnotationModels.SquigglyAnnotation クラス。波線注釈のプロパティを表します"
type: docs
weight: 710
url: /ja/net/groupdocs.annotation.models.annotationmodels/squigglyannotation/
---
## SquigglyAnnotation class

波線アノテーションのプロパティを表します

```csharp
public class SquigglyAnnotation : AnnotationBase, IEquatable<SquigglyAnnotation>, 
    ISquigglyAnnotation
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [SquigglyAnnotation](squigglyannotation/)() | `SquigglyAnnotation` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/backgroundcolor/) { get; set; } | 波線注釈のテキスト背景色を取得または設定します |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/fontcolor/) { get; set; } | 波線注釈のテキストフォント色を取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/opacity/) { get; set; } | 波線注釈の不透明度を取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [Points](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/points/) { get; set; } | テキストを含む矩形を表すポイントのコレクションを取得または設定します |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [SquigglyColor](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/squigglycolor/) { get; set; } | 波線注釈の色を取得または設定します |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/equals/#equals_2)(object) | 標準のオブジェクト Equals メソッドを使用して波線注釈を比較します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/equals/#equals_1)(SquigglyAnnotation) | IEquatable の Equals メソッドを使用して波線注釈を比較します |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/gethashcode/)() | 波線注釈のハッシュコードを返します |

## 備考

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding squiggly annotations to documents of various types: [How to add squiggly annotations in C#](https://docs.groupdocs.com/annotation/net/add-squiggly-annotation/)

### 参照

* class [AnnotationBase](../annotationbase/)
* interface [ISquigglyAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/isquigglyannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


