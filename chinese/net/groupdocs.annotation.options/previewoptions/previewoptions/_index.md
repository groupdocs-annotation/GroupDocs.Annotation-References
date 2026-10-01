---
title: "PreviewOptions.PreviewOptions"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "PreviewOptions 构造函数。初始化 PreviewOptions 类的新实例"
type: docs
weight: 10
url: /zh/net/groupdocs.annotation.options/previewoptions/previewoptions/
---
## PreviewOptions(CreatePageStream) {#constructor}

初始化 [`PreviewOptions`](../) 类的新实例。

```csharp
public PreviewOptions(CreatePageStream createPageStream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| createPageStream | CreatePageStream | 委托，定义创建输出页面预览流的方法。 |

### 另见

* delegate [CreatePageStream](../../createpagestream/)
* class [PreviewOptions](../)
* namespace [GroupDocs.Annotation.Options](../../previewoptions/)
* assembly [GroupDocs.Annotation](../../../)

---

## PreviewOptions(CreatePageStream, ReleasePageStream) {#constructor_1}

初始化 [`PreviewOptions`](../) 类的新实例。

```csharp
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| createPageStream | CreatePageStream | 委托，定义创建输出页面预览流的方法。 |
| releasePageStream | ReleasePageStream | 定义用于释放输出页面预览流的方法的委托。 |

### 另见

* delegate [CreatePageStream](../../createpagestream/)
* delegate [ReleasePageStream](../../releasepagestream/)
* class [PreviewOptions](../)
* namespace [GroupDocs.Annotation.Options](../../previewoptions/)
* assembly [GroupDocs.Annotation](../../../)


