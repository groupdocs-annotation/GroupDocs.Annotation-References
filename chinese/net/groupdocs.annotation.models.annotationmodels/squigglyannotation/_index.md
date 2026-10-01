---
title: "类 SquigglyAnnotation"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Models.AnnotationModels.SquigglyAnnotation 类。表示波浪线注释属性"
type: docs
weight: 710
url: /zh/net/groupdocs.annotation.models.annotationmodels/squigglyannotation/
---
## SquigglyAnnotation class

表示波浪线注释属性

```csharp
public class SquigglyAnnotation : AnnotationBase, IEquatable<SquigglyAnnotation>, 
    ISquigglyAnnotation
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SquigglyAnnotation](squigglyannotation/)() | 初始化 `SquigglyAnnotation` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/backgroundcolor/) { get; set; } | 获取或设置波浪线注释的文本背景颜色 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 获取或设置注释创建日期 |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/fontcolor/) { get; set; } | 获取或设置波浪线注释的文本字体颜色 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 获取或设置注释唯一标识符。此字段为自动递增。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 获取或设置批注消息 |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/opacity/) { get; set; } | 获取或设置波浪线注释的不透明度 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 批注应位于的页码 |
| [Points](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/points/) { get; set; } | 获取或设置描述带文本矩形的点集合 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 附加到批注的回复（评论）列表 |
| [SquigglyColor](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/squigglycolor/) { get; set; } | 获取或设置波浪线注释的颜色 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 存储文本的先前状态。即标注之前的状态 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 获取或设置批注类型 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 获取或设置批注作者 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/clone/)() | 返回具有相同值的新实例 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | 使用 IEquatable Equals 方法比较基础批注 |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/equals/#equals_2)(object) | 使用标准对象 Equals 方法比较波浪线注释 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/equals/#equals_1)(SquigglyAnnotation) | 使用 IEquatable Equals 方法比较波浪线注释 |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/squigglyannotation/gethashcode/)() | 返回波浪线注释的哈希码 |

## 备注

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding squiggly annotations to documents of various types: [How to add squiggly annotations in C#](https://docs.groupdocs.com/annotation/net/add-squiggly-annotation/)

### 另见

* class [AnnotationBase](../annotationbase/)
* interface [ISquigglyAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/isquigglyannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


