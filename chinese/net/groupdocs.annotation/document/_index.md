---
title: "类 Document"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Document 类。表示各种文档属性"
type: docs
weight: 50
url: /zh/net/groupdocs.annotation/document/
---
## Document class

表示各种文档属性

```csharp
public class Document
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Document](document/#constructor)(Stream) | 初始化 `Document` 类的新实例。 |
| [Document](document/#constructor_1)(Stream, string) | 初始化 `Document` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Name](../../groupdocs.annotation/document/name/) { get; set; } | 文档名称 |
| [Password](../../groupdocs.annotation/document/password/) { get; } | 文档密码 |
| [Stream](../../groupdocs.annotation/document/stream/) { get; } | 文档流 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddImageToDocument](../../groupdocs.annotation/document/addimagetodocument/)(string, string, int, int) | 更改图像质量并将图像添加到文档 |
| [GeneratePreview](../../groupdocs.annotation/document/generatepreview/)(PreviewOptions) | 生成文档页面预览（每页的截图）。 |
| [GetDocumentInfo](../../groupdocs.annotation/document/getdocumentinfo/)() | 获取文档信息 - 文档类型和大小、页数以及每页的详细信息。 |

### 另见

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


