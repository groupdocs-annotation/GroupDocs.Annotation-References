---
title: "类 FileCache"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Cache.FileCache 类。允许使用本地磁盘缓存的类"
type: docs
weight: 30
url: /zh/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

允许使用本地磁盘缓存的类。

```csharp
public class FileCache : ICache
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [FileCache](filecache/#constructor)() | 初始化 `FileCache` 类的新实例。 |
| [FileCache](filecache/#constructor_1)(string) | 初始化 `FileCache` 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | 返回所有文件名中包含过滤条件的文件名。 |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | 将数据序列化到本地磁盘。 |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | 如果存在，则反序列化与此键关联的数据。 |

### 另见

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


