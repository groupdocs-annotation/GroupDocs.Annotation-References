---
title: "AnnotationType"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "注释类型"
type: docs
weight: 10
url: /zh/java/com.groupdocs.annotation.options.export/annotationtype/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class AnnotationType extends System.Enum
```

注释类型
## 字段

| 字段 | 描述 |
| --- | --- |
| [NONE](#NONE) | 默认值 |
| [AREA](#AREA) | 区域注释类型，用于在文档页面中突出显示矩形区域 |
| [ARROW](#ARROW) | 在文档页面上绘制箭头的注释类型 |
| [DISTANCE](#DISTANCE) | 用于测量文档页面元素之间距离的注释类型 |
| [ELLIPSE](#ELLIPSE) | 椭圆形注释，用于标记文档内容的部分 |
| [LINK](#LINK) | 表示指向远程资源的超链接的注释类型 |
| [POINT](#POINT) | 点注释类型，可将评论粘贴到文档页面的任意位置 |
| [POLYLINE](#POLYLINE) | 多线段注释类型，允许在文档页面添加绘图形状和自由线条 |
| [RESOURCES_REDACTION](#RESOURCES-REDACTION) | 将文本内容隐藏在黑色矩形后面的注释类型 |
| [TEXT_FIELD](#TEXT-FIELD) | 文本字段注释类型，表示彩色框内的文本评论 |
| [TEXT_HIGHLIGHT](#TEXT-HIGHLIGHT) | 突出显示并对所选文本进行评论的注释类型 |
| [TEXT_REDACTION](#TEXT-REDACTION) | 用黑色矩形填充所选文本部分的注释类型。 |
| [TEXT_REPLACEMENT](#TEXT-REPLACEMENT) | 将原始文本替换为其他提供的文本片段的注释类型 |
| [TEXT_STRIKEOUT](#TEXT-STRIKEOUT) | 使用删除线样式标记文本片段的注释类型 |
| [TEXT_UNDERLINE](#TEXT-UNDERLINE) | 使用下划线样式标记文本的注释类型 |
| [WATERMARK](#WATERMARK) | 在文档页面上添加文字水印的注释类型 |
| [IMAGE](#IMAGE) | 在文档页面内容上添加图像覆盖层的注释类型 |
| [DROPDOWN](#DROPDOWN) | 仅为 PDF 文档添加下拉组件的组件类型 **only** |
| [CHECKBOX](#CHECKBOX) | 为 PDF 文档添加复选框的注释类型 |
| [BUTTON](#BUTTON) | 为 PDF 文档添加按钮的注释类型 |
| [TEXT_SQUIGGLY](#TEXT-SQUIGGLY) | 对所选文本进行波浪线标记并评论的注释类型 |
| [SEARCH_TEXT](#SEARCH-TEXT) | 在文档中搜索文本片段的注释类型 |
| [ALL](#ALL) | 全部 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [numbers()](#numbers--) |  |
| [getName(int type)](#getName-int-) |  |
### NONE {#NONE}
```
public static final int NONE
```


默认值

### AREA {#AREA}
```
public static final int AREA
```


区域注释类型，用于在文档页面中突出显示矩形区域

### ARROW {#ARROW}
```
public static final int ARROW
```


在文档页面上绘制箭头的注释类型

### DISTANCE {#DISTANCE}
```
public static final int DISTANCE
```


用于测量文档页面元素之间距离的注释类型

### ELLIPSE {#ELLIPSE}
```
public static final int ELLIPSE
```


椭圆形注释，用于标记文档内容的部分

### LINK {#LINK}
```
public static final int LINK
```


表示指向远程资源的超链接的注释类型

### POINT {#POINT}
```
public static final int POINT
```


点注释类型，可将评论粘贴到文档页面的任意位置

### POLYLINE {#POLYLINE}
```
public static final int POLYLINE
```


多线段注释类型，允许在文档页面添加绘图形状和自由线条

### RESOURCES_REDACTION {#RESOURCES-REDACTION}
```
public static final int RESOURCES_REDACTION
```


将文本内容隐藏在黑色矩形后面的注释类型

### TEXT_FIELD {#TEXT-FIELD}
```
public static final int TEXT_FIELD
```


文本字段注释类型，表示彩色框内的文本评论

### TEXT_HIGHLIGHT {#TEXT-HIGHLIGHT}
```
public static final int TEXT_HIGHLIGHT
```


突出显示并对所选文本进行评论的注释类型

### TEXT_REDACTION {#TEXT-REDACTION}
```
public static final int TEXT_REDACTION
```


用黑色矩形填充所选文本部分的注释类型。

### TEXT_REPLACEMENT {#TEXT-REPLACEMENT}
```
public static final int TEXT_REPLACEMENT
```


将原始文本替换为其他提供的文本片段的注释类型

### TEXT_STRIKEOUT {#TEXT-STRIKEOUT}
```
public static final int TEXT_STRIKEOUT
```


使用删除线样式标记文本片段的注释类型

### TEXT_UNDERLINE {#TEXT-UNDERLINE}
```
public static final int TEXT_UNDERLINE
```


使用下划线样式标记文本的注释类型

### WATERMARK {#WATERMARK}
```
public static final int WATERMARK
```


在文档页面上添加文字水印的注释类型

### IMAGE {#IMAGE}
```
public static final int IMAGE
```


在文档页面内容上添加图像覆盖层的注释类型

### DROPDOWN {#DROPDOWN}
```
public static final int DROPDOWN
```


仅为 PDF 文档添加下拉组件的组件类型 **only**

### CHECKBOX {#CHECKBOX}
```
public static final int CHECKBOX
```


为 PDF 文档添加复选框的注释类型

### BUTTON {#BUTTON}
```
public static final int BUTTON
```


为 PDF 文档添加按钮的注释类型

### TEXT_SQUIGGLY {#TEXT-SQUIGGLY}
```
public static final int TEXT_SQUIGGLY
```


对所选文本进行波浪线标记并评论的注释类型

### SEARCH_TEXT {#SEARCH-TEXT}
```
public static final int SEARCH_TEXT
```


在文档中搜索文本片段的注释类型

### ALL {#ALL}
```
public static final int ALL
```


全部

### numbers() {#numbers--}
```
public static int[] numbers()
```




**Returns:**
int[]
### getName(int type) {#getName-int-}
```
public static String getName(int type)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 类型 | int |  |

**Returns:**
java.lang.String
