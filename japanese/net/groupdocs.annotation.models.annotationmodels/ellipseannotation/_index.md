---
title: "クラス EllipseAnnotation"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.AnnotationModels.EllipseAnnotation クラス。楕円注釈のプロパティを表します"
type: docs
weight: 240
url: /ja/net/groupdocs.annotation.models.annotationmodels/ellipseannotation/
---
## EllipseAnnotation class

楕円アノテーションのプロパティを表します

```csharp
public class EllipseAnnotation : AnnotationBase, IEllipseAnnotation, IEquatable<EllipseAnnotation>
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [EllipseAnnotation](ellipseannotation/)() | `EllipseAnnotation` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/backgroundcolor/) { get; set; } | 楕円注釈の背景色を取得または設定します |
| [Box](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/box/) { get; set; } | 楕円注釈の位置を取得または設定します |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/opacity/) { get; set; } | 注釈の不透明度を取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/pencolor/) { get; set; } | 楕円注釈のペンの色を取得または設定します |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/penstyle/) { get; set; } | 楕円注釈のペンのスタイルを取得または設定します |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/penwidth/) { get; set; } | 楕円注釈のペンの幅を取得または設定します |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/equals/#equals_1)(EllipseAnnotation) | IEquatable Equals メソッドを使用して楕円注釈を比較します |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/equals/#equals_2)(object) | 標準のオブジェクト Equals メソッドを使用して楕円注釈を比較します |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/gethashcode/)() | 楕円注釈の HashCode を返します |

## 備考

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding ellipse annotations to documents of various types: [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)

### 参照

* class [AnnotationBase](../annotationbase/)
* interface [IEllipseAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iellipseannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


