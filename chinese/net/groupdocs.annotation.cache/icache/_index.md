---
title: "接口 ICache"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Cache.ICache 接口。定义用于存储渲染文档和文档资源缓存的方法"
type: docs
weight: 40
url: /zh/net/groupdocs.annotation.cache/icache/
---
## ICache interface

定义存储渲染文档和文档资源缓存所需的方法。

```csharp
public interface ICache
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | 返回所有匹配过滤条件的键。 |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | 向缓存中插入缓存项。 |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | 如果存在，获取与此键关联的条目。 |

### 另见

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


