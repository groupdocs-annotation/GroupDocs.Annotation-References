---
title: "クラス AnnotationBase"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.AnnotationModels.AnnotationBase クラス。すべての注釈タイプの基本クラス。基本的な注釈情報を含みます"
type: docs
weight: 200
url: /ja/net/groupdocs.annotation.models.annotationmodels/annotationbase/
---
## AnnotationBase class

すべてのアノテーションタイプの基底クラスです。基本的なアノテーション情報を含みます

```csharp
public abstract class AnnotationBase : ICloneable, IEquatable<AnnotationBase>
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |

## メソッド

| 名前 | 説明 |
| --- | --- |
| virtual [Clone](../../groupdocs.annotation.models.annotationmodels/annotationbase/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals_1)(object) | 標準のオブジェクト Equals メソッドを使用して基本注釈を比較します |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/annotationbase/gethashcode/)() | AnnotationBase の Message、PageNumber、Type プロパティの HashCode を返します |

### 参照

* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


