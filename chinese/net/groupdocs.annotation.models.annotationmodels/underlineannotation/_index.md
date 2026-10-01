---
title: "类 UnderlineAnnotation"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Models.AnnotationModels.UnderlineAnnotation 类。表示下划线批注属性"
type: docs
weight: 750
url: /zh/net/groupdocs.annotation.models.annotationmodels/underlineannotation/
---
## UnderlineAnnotation class

表示下划线注释属性

```csharp
public class UnderlineAnnotation : AnnotationBase, IEquatable<UnderlineAnnotation>, 
    IUnderlineAnnotation
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [UnderlineAnnotation](underlineannotation/)() | 初始化 `UnderlineAnnotation` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/underlineannotation/backgroundcolor/) { get; set; } | 获取或设置下划线批注文本背景颜色 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 获取或设置注释创建日期 |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/underlineannotation/fontcolor/) { get; set; } | 获取或设置下划线批注文本颜色 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 获取或设置注释唯一标识符。此字段为自动递增。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 获取或设置批注消息 |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/underlineannotation/opacity/) { get; set; } | 获取或设置下划线批注不透明度 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 批注应位于的页码 |
| [Points](../../groupdocs.annotation.models.annotationmodels/underlineannotation/points/) { get; set; } | 获取或设置描述带文本矩形的点集合 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 附加到批注的回复（评论）列表 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 存储文本的先前状态。即标注之前的状态 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 获取或设置批注类型 |
| [UnderlineColor](../../groupdocs.annotation.models.annotationmodels/underlineannotation/underlinecolor/) { get; set; } | 获取或设置下划线批注颜色 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 获取或设置批注作者 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/underlineannotation/clone/)() | 返回具有相同值的新实例 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | 使用 IEquatable Equals 方法比较基础批注 |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/underlineannotation/equals/#equals_2)(object) | 使用标准对象 Equals 方法比较下划线批注 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/underlineannotation/equals/#equals_1)(UnderlineAnnotation) | 使用 IEquatable Equals 方法比较下划线批注 |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/underlineannotation/gethashcode/)() | 返回下划线批注的哈希码 |

## 备注

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding underline annotations to documents of various types: [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)

### 另见

* class [AnnotationBase](../annotationbase/)
* interface [IUnderlineAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iunderlineannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


