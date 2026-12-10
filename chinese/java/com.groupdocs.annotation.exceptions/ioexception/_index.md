---
title: "IOException"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "当文件处理失败时抛出的异常。"
type: docs
weight: 14
url: /zh/java/com.groupdocs.annotation.exceptions/ioexception/
---
**Inheritance:**
java.lang.Object, java.lang.Throwable, java.lang.Exception, java.lang.RuntimeException, com.aspose.ms.System.Exception, com.groupdocs.foundation.exception.GroupDocsException, [com.groupdocs.annotation.exceptions.AnnotatorException](../../com.groupdocs.annotation.exceptions/annotatorexception)
```
public class IOException extends AnnotatorException
```

当文件处理失败时抛出的异常。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [IOException(String message)](#IOException-java.lang.String-) | 初始化一个新的 [IOException](../../com.groupdocs.annotation.exceptions/ioexception) 类的实例。 |
| [IOException(String message, RuntimeException innerException)](#IOException-java.lang.String-java.lang.RuntimeException-) | 初始化一个新的 [IOException](../../com.groupdocs.annotation.exceptions/ioexception) 类的实例。 |
### IOException(String message) {#IOException-java.lang.String-}
```
public IOException(String message)
```


初始化一个新的 [IOException](../../com.groupdocs.annotation.exceptions/ioexception) 类的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.String | 描述错误的消息。 |

### IOException(String message, RuntimeException innerException) {#IOException-java.lang.String-java.lang.RuntimeException-}
```
public IOException(String message, RuntimeException innerException)
```


初始化一个新的 [IOException](../../com.groupdocs.annotation.exceptions/ioexception) 类的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.String | 解释异常原因的错误消息。 |
| innerException | java.lang.RuntimeException | 当前异常的原因异常，或者如果未指定内部异常，则为 null 引用（Visual Basic 中为 Nothing）。 |

