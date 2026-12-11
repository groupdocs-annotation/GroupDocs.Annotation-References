---
title: "クラス CheckBoxComponent"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.CheckBoxComponent クラス。CheckBox のプロパティを表します"
type: docs
weight: 810
url: /ja/net/groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
## CheckBoxComponent class

チェックボックスプロパティを表します

```csharp
public class CheckBoxComponent : AnnotationBase, ICheckBoxComponent, IEquatable<CheckBoxComponent>
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [CheckBoxComponent](checkboxcomponent/)() | `CheckBoxComponent` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/box/) { get; set; } | コンポーネントの位置を取得または設定します |
| [Checked](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/checked/) { get; set; } | コンポーネントのチェック状態を取得または設定します |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/pencolor/) { get; set; } | コンポーネントの色を取得または設定します |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Style](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/style/) { get; set; } | スタイル ボックスを取得または設定します |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/equals/#equals_1)(CheckBoxComponent) | IEquatable の Equals メソッドを使用して CheckBox コンポーネントを比較します |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/equals/#equals_2)(object) | 標準の object Equals メソッドを使用して CheckBox コンポーネントを比較します |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/gethashcode/)() | CheckBox コンポーネントの HashCode を返します |

## 備考

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding checkBox component to PDF: [How to add checkBox component in C#](https://docs.groupdocs.com/display/annotationnet/Add+dropdown+component)

### 参照

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [ICheckBoxComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


