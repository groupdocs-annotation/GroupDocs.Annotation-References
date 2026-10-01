---
title: "类 ResourcesRedactionAnnotation"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Models.AnnotationModels.ResourcesRedactionAnnotation 类。表示资源编辑注释属性"
type: docs
weight: 690
url: /zh/net/groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/
---
## ResourcesRedactionAnnotation class

表示资源编辑注释属性

```csharp
public class ResourcesRedactionAnnotation : AnnotationBase, 
    IEquatable<ResourcesRedactionAnnotation>, IResourcesRedactionAnnotation
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ResourcesRedactionAnnotation](resourcesredactionannotation/)() | 初始化 `ResourcesRedactionAnnotation` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/box/) { get; set; } | 获取或设置资源编辑注释的位置 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 获取或设置注释创建日期 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 获取或设置注释唯一标识符。此字段为自动递增。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 获取或设置批注消息 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 批注应位于的页码 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 附加到批注的回复（评论）列表 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 存储文本的先前状态。即标注之前的状态 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 获取或设置批注类型 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 获取或设置批注作者 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/clone/)() | 返回具有相同值的新实例 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | 使用 IEquatable Equals 方法比较基础批注 |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/equals/#equals_2)(object) | 使用标准对象 Equals 方法比较资源编辑注释 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/equals/#equals_1)(ResourcesRedactionAnnotation) | 使用 IEquatable Equals 方法比较资源编辑注释 |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/gethashcode/)() | 返回资源编辑注释的哈希码 |

## 备注

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding resource redaction annotations to documents of various types: [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)

### 另见

* class [AnnotationBase](../annotationbase/)
* interface [IResourcesRedactionAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iresourcesredactionannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


