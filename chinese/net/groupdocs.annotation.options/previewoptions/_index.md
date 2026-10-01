---
title: "类 PreviewOptions"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Options.PreviewOptions 类。表示文档预览选项"
type: docs
weight: 1030
url: /zh/net/groupdocs.annotation.options/previewoptions/
---
## PreviewOptions class

表示文档预览选项。

```csharp
public class PreviewOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PreviewOptions](previewoptions/#constructor)(CreatePageStream) | 初始化 `PreviewOptions` 类的新实例。 |
| [PreviewOptions](previewoptions/#constructor_1)(CreatePageStream, ReleasePageStream) | 初始化 `PreviewOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CreatePageStream](../../groupdocs.annotation.options/previewoptions/createpagestream/) { get; set; } | 委托，定义创建输出页面预览流的方法。 |
| [Height](../../groupdocs.annotation.options/previewoptions/height/) { get; set; } | 页面预览高度。 |
| [PageNumbers](../../groupdocs.annotation.options/previewoptions/pagenumbers/) { get; set; } | 将被预览的页面编号。 |
| [PreviewFormat](../../groupdocs.annotation.options/previewoptions/previewformat/) { get; set; } | 预览图像格式。 |
| [ReleasePageStream](../../groupdocs.annotation.options/previewoptions/releasepagestream/) { get; set; } | 委托，定义移除输出页面预览流的方法 |
| [RenderAnnotations](../../groupdocs.annotation.options/previewoptions/renderannotations/) { get; set; } | 控制是否在预览上生成注释的属性。默认状态 - true。 |
| [RenderComments](../../groupdocs.annotation.options/previewoptions/rendercomments/) { get; set; } | 控制是否在预览上生成评论的属性。默认状态 - true。现仅在 MS Word 文档中受支持 |
| [Resolution](../../groupdocs.annotation.options/previewoptions/resolution/) { get; set; } | 获取或设置生成图像的分辨率，单位为每英寸点数（dpi）。 |
| [Width](../../groupdocs.annotation.options/previewoptions/width/) { get; set; } | 页面预览宽度。 |
| [WorksheetColumns](../../groupdocs.annotation.options/previewoptions/worksheetcolumns/) { get; set; } | 要生成的工作表列。生成按指定顺序进行。 |

### 另见

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


