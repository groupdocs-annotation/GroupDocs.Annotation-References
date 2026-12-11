---
title: "クラス ButtonComponent"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.ButtonComponent クラス。ボタンのプロパティを表します"
type: docs
weight: 800
url: /ja/net/groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
## ButtonComponent class

ボタンプロパティを表します

```csharp
public class ButtonComponent : AnnotationBase, IButtonComponent, IEquatable<ButtonComponent>
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [ButtonComponent](buttoncomponent/)() | `ButtonComponent` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AlternateName](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/alternatename/) { get; set; } | コンポーネントの代替名を取得または設定します。代替名は Adobe Acrobat でフィールドのツールチップとして使用されます。 |
| [BorderColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/bordercolor/) { get; set; } | 注釈の枠線色を取得または設定します |
| [BorderWidth](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/borderwidth/) { get; set; } | 注釈の枠線幅を取得または設定します |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/box/) { get; set; } | コンポーネントの位置を取得または設定します |
| [ButtonColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/buttoncolor/) { get; set; } | コンポーネントの色を取得または設定します |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [NormalCaption](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/normalcaption/) { get; set; } | コンポーネントの通常キャプションを取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [PartialName](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/partialname/) { get; set; } | コンポーネントの部分名を取得または設定します |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/pencolor/) { get; set; } | コンポーネントのペンの色を取得または設定します |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [RolloverCaption](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/rollovercaption/) { get; set; } | ユーザーがマウスボタンを押さずにカーソルをアクティブ領域に入れたときに表示されるボタンのロールオーバーキャプションを取得または設定します。 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Style](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/style/) { get; set; } | 注釈の境界線を取得または設定します |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/equals/#equals_1)(ButtonComponent) | IEquatable の Equals メソッドを使用してボタン コンポーネントを比較します |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/equals/#equals_2)(object) | 標準の object Equals メソッドを使用してボタン コンポーネントを比較します |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/gethashcode/)() | ボタン コンポーネントの HashCode を返します |

## 備考

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding button component to PDF: [How to add button component in C#](https://docs.groupdocs.com/display/annotationnet/Add+button+component)

### 参照

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [IButtonComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


