---
title: "クラス FileType"
second_title: "GroupDocs.Annotation for .NET API リファレンス"
description: "GroupDocs.Annotation.FileType クラス。ファイルの種類や拡張子などの情報を提供します。"
type: docs
weight: 130
url: /ja/net/groupdocs.annotation/filetype/
---
## FileType class

ファイルに関する情報（タイプ、拡張子など）

```csharp
public sealed class FileType : IEquatable<FileType>
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| static [Bmp](../../groupdocs.annotation/filetype/bmp/) { get; } | ビットマップ画像ファイル。 |
| static [Doc](../../groupdocs.annotation/filetype/doc/) { get; } | Microsoft Word 形式。 |
| static [Docm](../../groupdocs.annotation/filetype/docm/) { get; } | Microsoft Word 2007 マクロファイル。 |
| static [Docx](../../groupdocs.annotation/filetype/docx/) { get; } | Microsoft Word Open XML 形式。 |
| static [Dot](../../groupdocs.annotation/filetype/dot/) { get; } | Microsoft Word ドキュメントテンプレート。 |
| static [Dotm](../../groupdocs.annotation/filetype/dotm/) { get; } | Microsoft Word マクロ有効ドキュメントテンプレート。 |
| static [Dotx](../../groupdocs.annotation/filetype/dotx/) { get; } | Microsoft Word テンプレート。 |
| static [Dwg](../../groupdocs.annotation/filetype/dwg/) { get; } | AutoCAD 図面データベース ファイル。 |
| static [Dxf](../../groupdocs.annotation/filetype/dxf/) { get; } | Drawing Exchange Format ファイル。 |
| static [Eml](../../groupdocs.annotation/filetype/eml/) { get; } | MIME 標準のファイル。 |
| static [Emlx](../../groupdocs.annotation/filetype/emlx/) { get; } | Apple の Mail.app プログラム ファイル形式。 |
| static [Htm](../../groupdocs.annotation/filetype/htm/) { get; } | ハイパーテキストマークアップ言語 ファイル。 |
| static [Html](../../groupdocs.annotation/filetype/html/) { get; } | ハイパーテキストマークアップ言語 ファイル。 |
| static [Jpeg](../../groupdocs.annotation/filetype/jpeg/) { get; } | Joint Photographic Experts Group。 |
| static [Jpg](../../groupdocs.annotation/filetype/jpg/) { get; } | Joint Photographic Experts Group。 |
| static [Odp](../../groupdocs.annotation/filetype/odp/) { get; } | Open Document プレゼンテーション。 |
| static [Ods](../../groupdocs.annotation/filetype/ods/) { get; } | OpenDocument スプレッドシート ドキュメント形式 |
| static [Odt](../../groupdocs.annotation/filetype/odt/) { get; } | Open Document テキスト。 |
| static [Pdf](../../groupdocs.annotation/filetype/pdf/) { get; } | Adobe Portable Document 形式。 |
| static [Png](../../groupdocs.annotation/filetype/png/) { get; } | Portable Network Graphic ファイル。 |
| static [Pps](../../groupdocs.annotation/filetype/pps/) { get; } | Microsoft PowerPoint スライドショー（レガシー）。 |
| static [Ppsx](../../groupdocs.annotation/filetype/ppsx/) { get; } | Microsoft PowerPoint スライドショー。 |
| static [Ppt](../../groupdocs.annotation/filetype/ppt/) { get; } | Microsoft PowerPoint プレゼンテーション。 |
| static [Pptx](../../groupdocs.annotation/filetype/pptx/) { get; } | Microsoft PowerPoint Open XML プレゼンテーション。 |
| static [Rtf](../../groupdocs.annotation/filetype/rtf/) { get; } | リッチテキスト形式 ファイル。 |
| static [Tif](../../groupdocs.annotation/filetype/tif/) { get; } | タグ付き画像ファイル。 |
| static [Tiff](../../groupdocs.annotation/filetype/tiff/) { get; } | タグ付き画像ファイル形式 |
| static [Unknown](../../groupdocs.annotation/filetype/unknown/) { get; } | 不明。 |
| static [Vsd](../../groupdocs.annotation/filetype/vsd/) { get; } | Microsoft Visio VSD バイナリ形式。 |
| static [Vsdm](../../groupdocs.annotation/filetype/vsdm/) { get; } | Microsoft Visio マクロ有効図面。 |
| static [Vsdx](../../groupdocs.annotation/filetype/vsdx/) { get; } | Microsoft Visio 2013 VSDX ファイル形式。 |
| static [Vss](../../groupdocs.annotation/filetype/vss/) { get; } | Microsoft Visio ステンシル ファイル。 |
| static [Vssx](../../groupdocs.annotation/filetype/vssx/) { get; } | Microsoft Visio ステンシル ファイル。 |
| static [Vst](../../groupdocs.annotation/filetype/vst/) { get; } | Microsoft Visio VST バイナリテンプレート形式。 |
| static [Vstm](../../groupdocs.annotation/filetype/vstm/) { get; } | Microsoft Visio マクロ対応図面テンプレート。 |
| static [Vsx](../../groupdocs.annotation/filetype/vsx/) { get; } | Microsoft Visio ステンシル XML ファイル。 |
| static [Xls](../../groupdocs.annotation/filetype/xls/) { get; } | Microsoft Excel スプレッドシート形式。 |
| static [Xlsb](../../groupdocs.annotation/filetype/xlsb/) { get; } | Excel バイナリ ファイル形式 |
| static [Xlsm](../../groupdocs.annotation/filetype/xlsm/) { get; } | Microsoft Excel スプレッドシートマクロ形式 |
| static [Xlsx](../../groupdocs.annotation/filetype/xlsx/) { get; } | Microsoft Excel Open XML スプレッドシート。 |
| [Extension](../../groupdocs.annotation/filetype/extension/) { get; } | ファイル拡張子 |
| [FileFormat](../../groupdocs.annotation/filetype/fileformat/) { get; } | ファイル形式 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [FromFileNameOrExtension](../../groupdocs.annotation/filetype/fromfilenameorextension/)(string) | ファイル名または拡張子に基づいて FileType を返します。 |
| [Equals](../../groupdocs.annotation/filetype/equals/#equals)(FileType) | ファイルタイプの等価性チェック。 |
| override [Equals](../../groupdocs.annotation/filetype/equals/#equals_1)(object) | オブジェクトとの等価性チェック。 |
| override [GetHashCode](../../groupdocs.annotation/filetype/gethashcode/)() | ハッシュコードを取得します。 |
| override [ToString](../../groupdocs.annotation/filetype/tostring/)() | ファイルタイプを表す文字列を返します。 |
| static [GetSupportedFileTypes](../../groupdocs.annotation/filetype/getsupportedfiletypes/)() | サポートされているファイルタイプの列挙を取得します。 |
| [operator ==](../../groupdocs.annotation/filetype/op_equality/) | 演算子オーバーロード。 |
| [operator !=](../../groupdocs.annotation/filetype/op_inequality/) | 演算子オーバーロード。 |

### 参照

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


