---
title: "PageInfo"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示文档页面信息。"
type: docs
weight: 10
url: /zh/java/com.groupdocs.annotation.models/pageinfo/
---
**Inheritance:**
java.lang.Object
```
public class PageInfo
```

表示文档页面信息。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [PageInfo()](#PageInfo--) |  |
| [PageInfo(int width, int height)](#PageInfo-int-int-) | 初始化 [PageInfo](../../com.groupdocs.annotation.models/pageinfo) 类的新实例。 |
| [PageInfo(PageInfo pageInfo)](#PageInfo-com.groupdocs.annotation.models.PageInfo-) | 初始化 [PageInfo](../../com.groupdocs.annotation.models/pageinfo) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getWidth()](#getWidth--) | 页面宽度 |
| [setWidth(int value)](#setWidth-int-) | 页面宽度 |
| [getHeight()](#getHeight--) | 页面高度 |
| [setHeight(int value)](#setHeight-int-) | 页面高度 |
| [getPageNumber()](#getPageNumber--) | 页码 |
| [setPageNumber(int value)](#setPageNumber-int-) | 页码 |
| [getTextLines()](#getTextLines--) | 文本行信息 |
| [setTextLines(List<TextLineInfo> value)](#setTextLines-java.util.List-com.groupdocs.annotation.models.TextLineInfo--) | 文本行信息 |
| [equals(Object obj)](#equals-java.lang.Object-) |  |
| [equals(PageInfo obj1, PageInfo obj2)](#equals-com.groupdocs.annotation.models.PageInfo-com.groupdocs.annotation.models.PageInfo-) |  |
| [hashCode()](#hashCode--) |  |
### PageInfo() {#PageInfo--}
```
public PageInfo()
```


### PageInfo(int width, int height) {#PageInfo-int-int-}
```
public PageInfo(int width, int height)
```


初始化 [PageInfo](../../com.groupdocs.annotation.models/pageinfo) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 宽度 | int | 页面宽度。 |
| 高度 | int | 页面高度。 |

### PageInfo(PageInfo pageInfo) {#PageInfo-com.groupdocs.annotation.models.PageInfo-}
```
public PageInfo(PageInfo pageInfo)
```


初始化 [PageInfo](../../com.groupdocs.annotation.models/pageinfo) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pageInfo | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) | 页面信息来源。 |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


页面宽度

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


页面宽度

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


页面高度

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


页面高度

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### getPageNumber() {#getPageNumber--}
```
public final int getPageNumber()
```


页码

**Returns:**
int -
### setPageNumber(int value) {#setPageNumber-int-}
```
public final void setPageNumber(int value)
```


页码

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### getTextLines() {#getTextLines--}
```
public final List<TextLineInfo> getTextLines()
```


文本行信息

**Returns:**
java.util.List<com.groupdocs.annotation.models.TextLineInfo> -
### setTextLines(List<TextLineInfo> value) {#setTextLines-java.util.List-com.groupdocs.annotation.models.TextLineInfo--}
```
public final void setTextLines(List<TextLineInfo> value)
```


文本行信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.List<com.groupdocs.annotation.models.TextLineInfo> |  |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object |  |

**Returns:**
boolean
### equals(PageInfo obj1, PageInfo obj2) {#equals-com.groupdocs.annotation.models.PageInfo-com.groupdocs.annotation.models.PageInfo-}
```
public static boolean equals(PageInfo obj1, PageInfo obj2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj1 | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) |  |
| obj2 | [PageInfo](../../com.groupdocs.annotation.models/pageinfo) |  |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```




**Returns:**
int
