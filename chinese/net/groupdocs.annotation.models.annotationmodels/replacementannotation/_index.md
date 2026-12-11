---
title: "类 ReplacementAnnotation"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Models.AnnotationModels.ReplacementAnnotation 类。表示替换注释属性"
type: docs
weight: 680
url: /zh/net/groupdocs.annotation.models.annotationmodels/replacementannotation/
---
## ReplacementAnnotation class

表示替换注释属性

```csharp
public class ReplacementAnnotation : AnnotationBase, IEquatable<ReplacementAnnotation>, 
    IReplacementAnnotation
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ReplacementAnnotation](replacementannotation/)() | 初始化 `ReplacementAnnotation` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/replacementannotation/backgroundcolor/) { get; set; } | 获取或设置替换注释的背景颜色 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 获取或设置注释创建日期 |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/replacementannotation/fontcolor/) { get; set; } | 获取或设置替换注释的文字颜色 |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/replacementannotation/fontsize/) { get; set; } | 获取或设置替换注释的文字大小 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 获取或设置注释唯一标识符。此字段为自动递增。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 获取或设置批注消息 |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/replacementannotation/opacity/) { get; set; } | 获取或设置替换注释的不透明度 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 批注应位于的页码 |
| [Points](../../groupdocs.annotation.models.annotationmodels/replacementannotation/points/) { get; set; } | 获取或设置描述带文本矩形的点集合 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 附加到批注的回复（评论）列表 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 存储文本的先前状态。即标注之前的状态 |
| [TextToReplace](../../groupdocs.annotation.models.annotationmodels/replacementannotation/texttoreplace/) { get; set; } | 获取或设置要替换的文本 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 获取或设置批注类型 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 获取或设置批注作者 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/replacementannotation/clone/)() | 返回具有相同值的新实例 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | 使用 IEquatable Equals 方法比较基础批注 |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/replacementannotation/equals/#equals_2)(object) | 使用标准对象 Equals 方法比较替换注释 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/replacementannotation/equals/#equals_1)(ReplacementAnnotation) | 使用 IEquatable Equals 方法比较替换注释 |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/replacementannotation/gethashcode/)() | 返回替换注释的 HashCode |

## 备注

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding replacement annotations to documents of various types: [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)

### 另见

* class [AnnotationBase](../annotationbase/)
* interface [IReplacementAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ireplacementannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


