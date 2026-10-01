---
title: "AnnotationBase"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "所有注释类型的基类"
type: docs
weight: 10
url: /zh/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

所有注释类型的基类
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | 获取或设置注释唯一标识符 |
| [setId(int value)](#setId-int-) | 获取或设置注释唯一标识符 |
| [getCreatedOn()](#getCreatedOn--) | 获取或设置注释创建日期 |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | 获取或设置注释创建日期 |
| [getMessage()](#getMessage--) | 获取或设置注释消息 |
| [setMessage(String value)](#setMessage-java.lang.String-) | 获取或设置注释消息 |
| [getPageNumber()](#getPageNumber--) | 获取或设置要注释的页码 |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | 获取或设置要注释的页码 |
| [getReplies()](#getReplies--) | 表示注释回复集合 |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | 表示注释回复集合 |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | 注释前的文本状态 |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | 注释前的文本状态 |
| [getType()](#getType--) | 获取或设置注释类型 |
| [setType(int value)](#setType-int-) | 获取或设置注释类型 |
| [getUser()](#getUser--) | 获取或设置注释创建者 |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | 获取或设置注释创建者 |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | 使用 IEquatable Equals 方法比较基础注释 |
| [equals(Object obj)](#equals-java.lang.Object-) | 使用标准对象 Equals 方法比较基础注释 |
| [hashCode()](#hashCode--) | 返回 AnnotationBase 的 Message、PageNumber 和 Type 属性的哈希码 |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AnnotationBase() {#AnnotationBase--}
```
public AnnotationBase()
```


### getCounter() {#getCounter--}
```
public static int getCounter()
```




**Returns:**
int
### setCounter(int counter) {#setCounter-int-}
```
public static void setCounter(int counter)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 计数器 | int |  |

### getId() {#getId--}
```
public final int getId()
```


获取或设置注释唯一标识符

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


获取或设置注释唯一标识符

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


获取或设置注释创建日期

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


获取或设置注释创建日期

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


获取或设置注释消息

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


获取或设置注释消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


获取或设置要注释的页码

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


获取或设置要注释的页码

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


表示注释回复集合

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


表示注释回复集合

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


注释前的文本状态

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


注释前的文本状态

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


获取或设置注释类型

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


获取或设置注释类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


获取或设置注释创建者

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


获取或设置注释创建者

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


使用 IEquatable Equals 方法比较基础注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | 用于与当前对象比较的 AnnotationBase 对象 |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


使用标准对象 Equals 方法比较基础注释

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object | 用于与当前对象比较的对象 |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


返回 AnnotationBase 的 Message、PageNumber 和 Type 属性的哈希码

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


返回具有相同值的新实例

**Returns:**
java.lang.Object -
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(ToStringStyle toStringStyle) {#toString-org.apache.commons.lang3.builder.ToStringStyle-}
```
public String toString(ToStringStyle toStringStyle)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
