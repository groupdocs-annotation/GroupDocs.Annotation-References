---
title: "Annotator 类"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Annotator 类。Annotator 类是 GroupDocs.Annotation API 的核心组件，旨在管理和促进跨各种格式的文档注释过程。它提供了一个简化的界面用于应用多种注释类型，使其成为集成注释功能的主要工具。"
type: docs
weight: 10
url: /zh/net/groupdocs.annotation/annotator/
---
## Annotator class

'Annotator' 类是 GroupDocs.Annotation API 的核心组件，旨在管理和促进跨各种格式的文档注释过程。它提供了一个简化的界面用于应用多种注释类型，使其成为集成注释功能的主要工具。

```csharp
public class Annotator : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | 初始化接受文档流的 annotator 类 |
| [Annotator](annotator/#constructor_4)(string) | 初始化接受文档路径的 annotator 类 |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | 初始化接受文档流和设置的 annotator 类 |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | 初始化接受文档流和选项的 annotator 类 |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | 初始化接受文档路径和设置的 annotator 类 |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | 初始化接受文档路径和选项的 annotator 类 |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | 初始化接受文档流、选项和设置的 annotator 类 |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | 初始化接受文档路径、选项和设置的 annotator 类 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | 包含有关已上传文档的各种信息 |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | 已处理页面的计数 |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | 指定文档旋转角度 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | 向文档添加注释 |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | 向文档添加注释集合。 |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | 释放 |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | 从 XML 文件导出注释。 |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | 获取文档注释的集合。 |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | 按注释类型获取文档注释的集合。 |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | 从版本获取注释。 |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | 获取版本。 |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | 将注释从文档导入到 XML 文件。 |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | 从文档中移除注释。 |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | 按 Id 从注释列表中移除注释。 |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | 从文档中移除注释集合。 |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | 按提供的注释 ID 从文档中移除注释集合。 |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | 在添加、更新或移除注释后保存文档。 |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | 在添加、更新或移除注释后保存文档。 |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | 在添加、更新或移除注释后保存文档。 |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | 在添加、更新或移除注释后保存文档。 |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | 在添加、更新或移除注释后保存文档。 |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | 在添加、更新或移除注释后保存文档。 |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | 按 id 更新文档注释。 |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | 通过用新列表覆盖先前的列表来更新文档注释集合 |

## 备注

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### 另见

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


