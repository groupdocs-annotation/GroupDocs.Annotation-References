---
title: "FileCache"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示本地磁盘缓存。"
type: docs
weight: 10
url: /zh/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

表示本地磁盘缓存。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [FileCache()](#FileCache--) | 初始化 [FileCache](../../com.groupdocs.annotation.cache/filecache) 类的新实例。 |
| [FileCache(String path)](#FileCache-java.lang.String-) | 初始化 [FileCache](../../com.groupdocs.annotation.cache/filecache) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | 返回所有文件名，其中文件名包含过滤器。 |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | 将数据序列化到本地磁盘。 |
### FileCache() {#FileCache--}
```
public FileCache()
```


初始化 [FileCache](../../com.groupdocs.annotation.cache/filecache) 类的新实例。

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


初始化 [FileCache](../../com.groupdocs.annotation.cache/filecache) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 路径 | java.lang.String | 缓存数据将被保存的路径 |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


返回所有文件名，其中文件名包含过滤器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 过滤器 | java.lang.String | 要使用的过滤器。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - 文件名，其中文件名包含过滤器。
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


将数据序列化到本地磁盘。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 键 | java.lang.String | 缓存条目的唯一标识符。 |
| 值 | java.lang.Object | 要序列化的对象。 |

