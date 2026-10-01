---
title: "クラス ArrowAnnotation"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.AnnotationModels.ArrowAnnotation クラス。矢印アノテーションのプロパティを表します"
type: docs
weight: 220
url: /ja/net/groupdocs.annotation.models.annotationmodels/arrowannotation/
---
## ArrowAnnotation class

矢印アノテーションのプロパティを表します

```csharp
public class ArrowAnnotation : AnnotationBase, IArrowAnnotation, IEquatable<ArrowAnnotation>
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [ArrowAnnotation](arrowannotation/)() | `ArrowAnnotation` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/arrowannotation/box/) { get; set; } | 矢印アノテーションの位置を取得または設定します |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/arrowannotation/opacity/) { get; set; } | 矢印アノテーションの不透明度を取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/arrowannotation/pencolor/) { get; set; } | 矢印アノテーションのペンの色を取得または設定します |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/arrowannotation/penstyle/) { get; set; } | 矢印アノテーションのペンスタイルを取得または設定します |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/arrowannotation/penwidth/) { get; set; } | 矢印アノテーションのペン幅を取得または設定します |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/arrowannotation/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/arrowannotation/equals/#equals_1)(ArrowAnnotation) | IEquatable の Equals メソッドを使用してエリアアノテーションを比較します |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/arrowannotation/equals/#equals_2)(object) | 標準オブジェクトの Equals メソッドを使用して矢印アノテーションを比較します |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/arrowannotation/gethashcode/)() | 矢印アノテーションの HashCode を返します |

## 備考

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding arrow annotations to documents of various types: [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)

### 参照

* class [AnnotationBase](../annotationbase/)
* interface [IArrowAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iarrowannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


