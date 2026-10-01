---
title: "LoadOptions"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "允许在打开文档进行批注时指定额外选项，例如密码。"
type: docs
weight: 10
url: /zh/java/com.groupdocs.annotation.options/loadoptions/
---
**Inheritance:**
java.lang.Object
```
public class LoadOptions
```

在打开文档进行注释时，允许指定附加选项（例如密码）。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [LoadOptions()](#LoadOptions--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getPassword()](#getPassword--) | 文档密码 |
| [setPassword(String value)](#setPassword-java.lang.String-) | 文档密码 |
| [getVersion()](#getVersion--) | 设置要加载的文档版本。 |
| [setVersion(Object value)](#setVersion-java.lang.Object-) | 设置要加载的文档版本。 |
| [getFontDirectories()](#getFontDirectories--) | 用于加载自定义字体的字体目录列表 |
| [setFontDirectories(List<String> value)](#setFontDirectories-java.util.List-java.lang.String--) | 用于加载自定义字体的字体目录列表 |
### LoadOptions() {#LoadOptions--}
```
public LoadOptions()
```


### getPassword() {#getPassword--}
```
public final String getPassword()
```


文档密码

**Returns:**
java.lang.String -
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```


文档密码

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getVersion() {#getVersion--}
```
public final Object getVersion()
```


设置要加载的文档版本。默认状态 - 最近。

**Returns:**
java.lang.Object -
### setVersion(Object value) {#setVersion-java.lang.Object-}
```
public final void setVersion(Object value)
```


设置要加载的文档版本。默认状态 - 最近。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Object |  |

### getFontDirectories() {#getFontDirectories--}
```
public final List<String> getFontDirectories()
```


用于加载自定义字体的字体目录列表

**Returns:**
java.util.List<java.lang.String> -
### setFontDirectories(List<String> value) {#setFontDirectories-java.util.List-java.lang.String--}
```
public final void setFontDirectories(List<String> value)
```


用于加载自定义字体的字体目录列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.List<java.lang.String> |  |

