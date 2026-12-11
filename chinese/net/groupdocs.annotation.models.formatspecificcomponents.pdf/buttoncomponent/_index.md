---
title: "类 ButtonComponent"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.ButtonComponent 类。表示按钮属性"
type: docs
weight: 800
url: /zh/net/groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
## ButtonComponent class

表示按钮属性

```csharp
public class ButtonComponent : AnnotationBase, IButtonComponent, IEquatable<ButtonComponent>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ButtonComponent](buttoncomponent/)() | 初始化 `ButtonComponent` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AlternateName](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/alternatename/) { get; set; } | 获取或设置组件的备用名称。备用名称在 Adobe Acrobat 中用作字段提示。 |
| [BorderColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/bordercolor/) { get; set; } | 获取或设置注释边框颜色 |
| [BorderWidth](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/borderwidth/) { get; set; } | 获取或设置注释边框宽度 |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/box/) { get; set; } | 获取或设置组件位置 |
| [ButtonColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/buttoncolor/) { get; set; } | 获取或设置组件颜色 |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | 获取或设置注释创建日期 |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | 获取或设置注释唯一标识符。此字段为自动递增。 |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | 获取或设置批注消息 |
| [NormalCaption](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/normalcaption/) { get; set; } | 获取或设置组件的普通标题 |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | 批注应位于的页码 |
| [PartialName](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/partialname/) { get; set; } | 获取或设置组件的部分名称 |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/pencolor/) { get; set; } | 获取或设置组件的笔颜色 |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | 附加到批注的回复（评论）列表 |
| [RolloverCaption](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/rollovercaption/) { get; set; } | 获取或设置按钮的悬停标题，当用户将光标移动到其活动区域而未按下鼠标按钮时显示。 |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | 存储文本的先前状态。即标注之前的状态 |
| [Style](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/style/) { get; set; } | 获取或设置注释边框 |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | 获取或设置批注类型 |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | 获取或设置批注作者 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/clone/)() | 返回具有相同值的新实例 |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | 使用 IEquatable Equals 方法比较基础批注 |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/equals/#equals_1)(ButtonComponent) | 使用 IEquatable Equals 方法比较按钮组件 |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/equals/#equals_2)(object) | 使用标准对象 Equals 方法比较按钮组件 |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/gethashcode/)() | 返回按钮组件的哈希码 |

## 备注

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding button component to PDF: [How to add button component in C#](https://docs.groupdocs.com/display/annotationnet/Add+button+component)

### 另见

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [IButtonComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


