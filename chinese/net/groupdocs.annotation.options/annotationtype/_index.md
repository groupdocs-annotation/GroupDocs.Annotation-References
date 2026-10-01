---
title: "枚举 AnnotationType"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Options.AnnotationType 枚举。描述 GroupDocs.Annotation 在 .NET 中支持的注释类型的枚举"
type: docs
weight: 990
url: /zh/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

枚举，描述 GroupDocs.Annotation for .NET 支持的注释类型

```csharp
[Flags]
public enum AnnotationType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 默认值 |
| Area | `2` | 在文档页面内突出显示矩形区域的区域注释类型 |
| Arrow | `4` | 在文档页面上绘制箭头的注释类型 |
| Distance | `8` | 测量文档页面元素之间距离的注释类型 |
| Ellipse | `10` | 以椭圆形标记文档内容部分的注释 |
| Link | `20` | 表示指向远程资源的超链接的注释类型 |
| Point | `40` | 在文档页面的任意位置粘贴评论的点注释类型 |
| Polyline | `80` | 允许在文档页面添加绘图形状和自由线条的折线注释类型 |
| ResourcesRedaction | `100` | 将文本内容隐藏在黑色矩形后面的注释类型 |
| TextField | `200` | 表示彩色框内文本评论的文本字段注释类型 |
| TextHighlight | `400` | 高亮并对所选文本添加评论的注释类型 |
| TextRedaction | `800` | 用黑色矩形填充所选文本部分的注释类型。 |
| TextReplacement | `1000` | 将原始文本替换为其他提供的文本片段的注释类型 |
| TextStrikeout | `2000` | 使用删除线样式标记文本片段的注释类型 |
| TextUnderline | `4000` | 使用下划线样式标记文本的注释类型 |
| Watermark | `8000` | 在文档页面上添加文字水印的注释类型 |
| Image | `10000` | 在文档页面内容上添加图像覆盖层的注释类型 |
| Dropdown | `20000` | 仅为 PDF 文档添加下拉组件的组件类型 **only** |
| Checkbox | `21000` | 为 PDF 文档添加复选框的注释类型 |
| Button | `22000` | 为 PDF 文档添加按钮的注释类型 |
| TextSquiggly | `2500` | 对所选文本进行波浪线标记并添加评论的注释类型 |
| SearchText | `2700` | 在文档中搜索文本片段的注释类型 |
| All | `7FFFFFFF` | 全部 |

## 备注

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### 另见

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


