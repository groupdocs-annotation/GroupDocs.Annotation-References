---
title: "クラス ImageAnnotation"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.Models.AnnotationModels.ImageAnnotation クラス。画像注釈のプロパティを表します"
type: docs
weight: 260
url: /ja/net/groupdocs.annotation.models.annotationmodels/imageannotation/
---
## ImageAnnotation class

画像アノテーションのプロパティを表します

```csharp
public class ImageAnnotation : AnnotationBase, IAngle, IBox, IEquatable<ImageAnnotation>, IOpacity
```

## コンストラクター

| 名前 | 説明 |
| --- | --- |
| [ImageAnnotation](imageannotation/)() | `ImageAnnotation` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Angle](../../groupdocs.annotation.models.annotationmodels/imageannotation/angle/) { get; set; } | 画像注釈の回転角度を取得または設定します |
| [Box](../../groupdocs.annotation.models.annotationmodels/imageannotation/box/) { get; set; } | 画像注釈の位置を取得または設定します |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 注釈の作成日を取得または設定します |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 注釈の一意識別子を取得または設定します。このフィールドは自動インクリメントされます。 |
| [ImageData](../../groupdocs.annotation.models.annotationmodels/imageannotation/imagedata/) { get; set; } | 画像注釈のデータを取得または設定します |
| [ImageExtension](../../groupdocs.annotation.models.annotationmodels/imageannotation/imageextension/) { get; } | 画像拡張子（png、jpg、svg など）を取得します |
| [ImagePath](../../groupdocs.annotation.models.annotationmodels/imageannotation/imagepath/) { get; set; } | 画像注釈のパスを取得または設定します |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | アノテーション メッセージを取得または設定します |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/imageannotation/opacity/) { get; set; } | 画像注釈の不透明度を取得または設定します |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | アノテーションが配置されるページ番号 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | アノテーションに添付された返信（コメント）の一覧 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | テキストの以前の状態を保存します。アノテーション前の状態です |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | アノテーションの種類を取得または設定します |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | アノテーションの作成者を取得または設定します |
| [ZIndex](../../groupdocs.annotation.models.annotationmodels/imageannotation/zindex/) { get; set; } | 画像注釈の z-index を取得または設定します。デフォルト値は 0 です |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/imageannotation/clone/)() | 同じ値を持つ新しいインスタンスを返します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals メソッドを使用して Base Annotations を比較します |
| [Equals](../../groupdocs.annotation.models.annotationmodels/imageannotation/equals/#equals_1)(ImageAnnotation) | IEquatable Equals メソッドを使用して画像注釈を比較します |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/imageannotation/equals/#equals_2)(object) | 標準のオブジェクト Equals メソッドを使用して画像注釈を比較します |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/imageannotation/gethashcode/)() | 画像アノテーションのハッシュコードを返します |
| [GetImage](../../groupdocs.annotation.models.annotationmodels/imageannotation/getimage/)() | 画像オブジェクトを取得します |

## 備考

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding image annotations to documents of various types: [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### 参照

* class [AnnotationBase](../annotationbase/)
* interface [IAngle](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/iangle/)
* interface [IBox](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/ibox/)
* interface [IOpacity](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/iopacity/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


