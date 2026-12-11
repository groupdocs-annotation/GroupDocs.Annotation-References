---
title: "クラス SearchTextFragment"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.AnnotationModels.SearchTextFragment クラス。searchText 注釈プロパティを表します"
type: docs
weight: 700
url: /ja/net/groupdocs.annotation.models.annotationmodels/searchtextfragment/
---
## SearchTextFragment class

searchText アノテーションのプロパティを表します

```csharp
public class SearchTextFragment : AnnotationBase, IEquatable<SearchTextFragment>, 
    ISerachTextFragment
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [SearchTextFragment](searchtextfragment/)() | `SearchTextFragment` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/backgroundcolor/) { get; set; } | テキストの背景色を取得または設定します |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/fontcolor/) { get; set; } | テキストの色を取得または設定します |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/fontfamily/) { get; set; } | テキストのフォントファミリーを取得または設定します |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/fontsize/) { get; set; } | テキストのサイズを取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Text](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/text/) { get; set; } | 検索対象を取得または設定します |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/equals/#equals_2)(object) | 標準のオブジェクト Equals メソッドを使用して検索テキスト アノテーションを比較します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/equals/#equals_1)(SearchTextFragment) | IEquatable Equals メソッドを使用して検索テキスト アノテーションを比較します |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/gethashcode/)() | SearchText Annotation のハッシュコードを返します |

## 備考

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding searchText annotations to documents of various types: [How to add searchText annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+searchText+annotation)

### 参照

* class [AnnotationBase](../annotationbase/)
* interface [ISerachTextFragment](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iserachtextfragment/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


