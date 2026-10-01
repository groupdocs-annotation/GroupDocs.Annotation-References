---
title: "PreviewOptions.PreviewOptions"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "PreviewOptions コンストラクタ。PreviewOptions クラスの新しいインスタンスを初期化します"
type: docs
weight: 10
url: /ja/net/groupdocs.annotation.options/previewoptions/previewoptions/
---
## PreviewOptions(CreatePageStream) {#constructor}

[`PreviewOptions`](../) クラスの新しいインスタンスを初期化します。

```csharp
public PreviewOptions(CreatePageStream createPageStream)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| createPageStream | CreatePageStream | 出力ページプレビュー ストリームを作成するメソッドを定義するデリゲート。 |

### 参照

* delegate [CreatePageStream](../../createpagestream/)
* class [PreviewOptions](../)
* namespace [GroupDocs.Annotation.Options](../../previewoptions/)
* assembly [GroupDocs.Annotation](../../../)

---

## PreviewOptions(CreatePageStream, ReleasePageStream) {#constructor_1}

[`PreviewOptions`](../) クラスの新しいインスタンスを初期化します。

```csharp
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| createPageStream | CreatePageStream | 出力ページプレビュー ストリームを作成するメソッドを定義するデリゲート。 |
| releasePageStream | ReleasePageStream | 出力ページプレビュー ストリームを解放するメソッドを定義するデリゲート。 |

### 参照

* delegate [CreatePageStream](../../createpagestream/)
* delegate [ReleasePageStream](../../releasepagestream/)
* class [PreviewOptions](../)
* namespace [GroupDocs.Annotation.Options](../../previewoptions/)
* assembly [GroupDocs.Annotation](../../../)


