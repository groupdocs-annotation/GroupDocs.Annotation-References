---
title: "类 WatermarkAnnotation"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Models.AnnotationModels.WatermarkAnnotation 类。表示水印注释属性"
type: docs
weight: 760
url: /zh/net/groupdocs.annotation.models.annotationmodels/watermarkannotation/
---
## WatermarkAnnotation class

表示水印注释属性

```csharp
public class WatermarkAnnotation : AnnotationBase, IEquatable<WatermarkAnnotation>, 
    IWatermarkAnnotation
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [WatermarkAnnotation](watermarkannotation/)() | 初始化 `WatermarkAnnotation` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Angle](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/angle/) { get; set; } | 获取或设置水印注释的旋转角度 |
| [AutoScale](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/autoscale/) { get; set; } | 获取或设置水印注释的自动缩放 |
| [Box](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/box/) { get; set; } | 获取或设置水印注释的位置 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 获取或设置注释创建日期 |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontcolor/) { get; set; } | 获取或设置水印注释文本的颜色 |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontfamily/) { get; set; } | 获取或设置水印注释文本的字体系列 |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/fontsize/) { get; set; } | 获取或设置水印注释文本的大小 |
| [HorizontalAlignment](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/horizontalalignment/) { get; set; } | 获取或设置文档中水印的水平对齐方式 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 获取或设置注释唯一标识符。此字段为自动递增。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 获取或设置批注消息 |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/opacity/) { get; set; } | 获取或设置水印注释的不透明度 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 批注应位于的页码 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 附加到批注的回复（评论）列表 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 存储文本的先前状态。即标注之前的状态 |
| [Text](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/text/) { get; set; } | 获取或设置水印文本 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 获取或设置批注类型 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 获取或设置批注作者 |
| [VerticalAlignment](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/verticalalignment/) { get; set; } | 获取或设置文档上水印的垂直对齐方式 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/clone/)() | 返回具有相同值的新实例 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | 使用 IEquatable Equals 方法比较基础批注 |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/equals/#equals_2)(object) | 使用标准对象 Equals 方法比较水印注释 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/equals/#equals_1)(WatermarkAnnotation) | 使用 IEquatable Equals 方法比较水印注释 |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/watermarkannotation/gethashcode/)() | 返回水印注释的 HashCode |

## 备注

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding watermark annotations to documents of various types: [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)

### 另见

* class [AnnotationBase](../annotationbase/)
* interface [IWatermarkAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iwatermarkannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


