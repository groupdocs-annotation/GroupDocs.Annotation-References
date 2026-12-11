---
title: "类 RepeatingBlockWithOffset"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Projects.Images.Models.RepeatingBlockWithOffset 类。字节数组中具有特定偏移的重复数据块的表示"
type: docs
weight: 1220
url: /zh/net/groupdocs.annotation.projects.images.models/repeatingblockwithoffset/
---
## RepeatingBlockWithOffset class

在字节数组中具有特定偏移的重复数据块的表示。

```csharp
public class RepeatingBlockWithOffset : BlockWithOffset
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [RepeatingBlockWithOffset](repeatingblockwithoffset/#constructor)() | 创建 RepeatingBlockWithOffset 的默认实例 |
| [RepeatingBlockWithOffset](repeatingblockwithoffset/#constructor_1)(byte[], int, int, int) | 使用预定义值创建 RepeatingBlockWithOffset 的实例 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [GetLength](../../groupdocs.annotation.projects.images.models/repeatingblockwithoffset/getlength/)() | 返回块的大小 |
| override [RestoreBytes](../../groupdocs.annotation.projects.images.models/repeatingblockwithoffset/restorebytes/)(byte[]) | 将块字节复制到给定的数组。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| [Block](../../groupdocs.annotation.projects.images.models/blockwithoffset/block/) | 字节块 |
| [Offset](../../groupdocs.annotation.projects.images.models/blockwithoffset/offset/) | 字节块压缩信息 |
| [_repeatingCount](../../groupdocs.annotation.projects.images.models/repeatingblockwithoffset/_repeatingcount/) | 数据块的重复次数 |

### 另见

* class [BlockWithOffset](../blockwithoffset/)
* namespace [GroupDocs.Annotation.Projects.Images.Models](../../groupdocs.annotation.projects.images.models/)
* assembly [GroupDocs.Annotation](../../)


