---
title: "类 EllipseAnnotation"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Models.AnnotationModels.EllipseAnnotation 类。表示椭圆注释属性"
type: docs
weight: 240
url: /zh/net/groupdocs.annotation.models.annotationmodels/ellipseannotation/
---
## EllipseAnnotation class

表示椭圆注释属性

```csharp
public class EllipseAnnotation : AnnotationBase, IEllipseAnnotation, IEquatable<EllipseAnnotation>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EllipseAnnotation](ellipseannotation/)() | 初始化 `EllipseAnnotation` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/backgroundcolor/) { get; set; } | 获取或设置椭圆注释的背景颜色 |
| [Box](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/box/) { get; set; } | 获取或设置椭圆注释的位置 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 获取或设置注释创建日期 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 获取或设置注释唯一标识符。此字段为自动递增。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 获取或设置批注消息 |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/opacity/) { get; set; } | 获取或设置注释不透明度 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 批注应位于的页码 |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/pencolor/) { get; set; } | 获取或设置椭圆注释的笔颜色 |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/penstyle/) { get; set; } | 获取或设置椭圆注释的笔样式 |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/penwidth/) { get; set; } | 获取或设置椭圆注释的笔宽度 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 附加到批注的回复（评论）列表 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 存储文本的先前状态。即标注之前的状态 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 获取或设置批注类型 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 获取或设置批注作者 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/clone/)() | 返回具有相同值的新实例 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | 使用 IEquatable Equals 方法比较基础批注 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/equals/#equals_1)(EllipseAnnotation) | 使用 IEquatable Equals 方法比较椭圆注释 |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/equals/#equals_2)(object) | 使用标准对象 Equals 方法比较椭圆注释 |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/gethashcode/)() | 返回椭圆注释的 HashCode |

## 备注

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding ellipse annotations to documents of various types: [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)

### 另见

* class [AnnotationBase](../annotationbase/)
* interface [IEllipseAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iellipseannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


