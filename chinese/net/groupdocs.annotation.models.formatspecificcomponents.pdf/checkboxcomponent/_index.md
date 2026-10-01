---
title: "类 CheckBoxComponent"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.CheckBoxComponent 类。表示复选框属性"
type: docs
weight: 810
url: /zh/net/groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
## CheckBoxComponent class

表示复选框属性

```csharp
public class CheckBoxComponent : AnnotationBase, ICheckBoxComponent, IEquatable<CheckBoxComponent>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [CheckBoxComponent](checkboxcomponent/)() | 初始化 `CheckBoxComponent` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/box/) { get; set; } | 获取或设置组件位置 |
| [Checked](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/checked/) { get; set; } | 获取或设置组件的选中状态 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 获取或设置注释创建日期 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 获取或设置注释唯一标识符。此字段为自动递增。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 获取或设置批注消息 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 批注应位于的页码 |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/pencolor/) { get; set; } | 获取或设置组件颜色 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 附加到批注的回复（评论）列表 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 存储文本的先前状态。即标注之前的状态 |
| [Style](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/style/) { get; set; } | 获取或设置样式框 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 获取或设置批注类型 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 获取或设置批注作者 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/clone/)() | 返回具有相同值的新实例 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | 使用 IEquatable Equals 方法比较基础批注 |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/equals/#equals_1)(CheckBoxComponent) | 使用 IEquatable Equals 方法比较复选框组件 |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/equals/#equals_2)(object) | 使用标准对象 Equals 方法比较复选框组件 |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/gethashcode/)() | 返回复选框组件的哈希码 |

## 备注

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding checkBox component to PDF: [How to add checkBox component in C#](https://docs.groupdocs.com/display/annotationnet/Add+dropdown+component)

### 另见

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [ICheckBoxComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


