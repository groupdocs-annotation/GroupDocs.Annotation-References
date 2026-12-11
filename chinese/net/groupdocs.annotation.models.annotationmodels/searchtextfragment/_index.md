---
title: "类 SearchTextFragment"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Models.AnnotationModels.SearchTextFragment 类。表示 searchText 注释属性"
type: docs
weight: 700
url: /zh/net/groupdocs.annotation.models.annotationmodels/searchtextfragment/
---
## SearchTextFragment class

表示 searchText 注释属性

```csharp
public class SearchTextFragment : AnnotationBase, IEquatable<SearchTextFragment>, 
    ISerachTextFragment
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SearchTextFragment](searchtextfragment/)() | 初始化 `SearchTextFragment` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/backgroundcolor/) { get; set; } | 获取或设置文本背景颜色 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 获取或设置注释创建日期 |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/fontcolor/) { get; set; } | 获取或设置文本颜色 |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/fontfamily/) { get; set; } | 获取或设置文本字体系列 |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/fontsize/) { get; set; } | 获取或设置文本大小 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 获取或设置注释唯一标识符。此字段为自动递增。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 获取或设置批注消息 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 批注应位于的页码 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 附加到批注的回复（评论）列表 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 存储文本的先前状态。即标注之前的状态 |
| [Text](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/text/) { get; set; } | 获取或设置需要查找的内容 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 获取或设置批注类型 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 获取或设置批注作者 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/clone/)() | 返回具有相同值的新实例 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | 使用 IEquatable Equals 方法比较基础批注 |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/equals/#equals_2)(object) | 使用标准对象 Equals 方法比较搜索文本批注 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/equals/#equals_1)(SearchTextFragment) | 使用 IEquatable Equals 方法比较搜索文本批注 |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/searchtextfragment/gethashcode/)() | 返回 SearchText 批注的哈希码 |

## 备注

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding searchText annotations to documents of various types: [How to add searchText annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+searchText+annotation)

### 另见

* class [AnnotationBase](../annotationbase/)
* interface [ISerachTextFragment](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iserachtextfragment/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


