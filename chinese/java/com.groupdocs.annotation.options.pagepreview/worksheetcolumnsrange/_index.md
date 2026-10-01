---
title: "WorksheetColumnsRange"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示指定工作表的列范围"
type: docs
weight: 13
url: /zh/java/com.groupdocs.annotation.options.pagepreview/worksheetcolumnsrange/
---
**Inheritance:**
java.lang.Object
```
public class WorksheetColumnsRange
```

表示指定工作表的列范围
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [WorksheetColumnsRange(int worksheetIndex, int firstColumn, int lastColumn)](#WorksheetColumnsRange-int-int-int-) | 初始化一个新的 [WorksheetColumnsRange](../../com.groupdocs.annotation.options.pagepreview/worksheetcolumnsrange) 类的实例。 |
| [WorksheetColumnsRange(String worksheetName, int firstColumn, int lastColumn)](#WorksheetColumnsRange-java.lang.String-int-int-) | 初始化一个新的 [WorksheetColumnsRange](../../com.groupdocs.annotation.options.pagepreview/worksheetcolumnsrange) 类的实例。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [firstColumn](#firstColumn) |  |
| [lastColumn](#lastColumn) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getWorksheetIndex()](#getWorksheetIndex--) |  |
| [getWorksheetName()](#getWorksheetName--) |  |
### WorksheetColumnsRange(int worksheetIndex, int firstColumn, int lastColumn) {#WorksheetColumnsRange-int-int-int-}
```
public WorksheetColumnsRange(int worksheetIndex, int firstColumn, int lastColumn)
```


初始化一个新的 [WorksheetColumnsRange](../../com.groupdocs.annotation.options.pagepreview/worksheetcolumnsrange) 类的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| worksheetIndex | int | 工作表索引 |
| firstColumn | int | 第一列 |
| lastColumn | int | 最后一列 |

### WorksheetColumnsRange(String worksheetName, int firstColumn, int lastColumn) {#WorksheetColumnsRange-java.lang.String-int-int-}
```
public WorksheetColumnsRange(String worksheetName, int firstColumn, int lastColumn)
```


初始化一个新的 [WorksheetColumnsRange](../../com.groupdocs.annotation.options.pagepreview/worksheetcolumnsrange) 类的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| worksheetName | java.lang.String | 工作表名称 |
| firstColumn | int | 第一列 |
| lastColumn | int | 最后一列 |

### firstColumn {#firstColumn}
```
public final int firstColumn
```


### lastColumn {#lastColumn}
```
public final int lastColumn
```


### getWorksheetIndex() {#getWorksheetIndex--}
```
public int getWorksheetIndex()
```




**Returns:**
int
### getWorksheetName() {#getWorksheetName--}
```
public String getWorksheetName()
```




**Returns:**
java.lang.String
