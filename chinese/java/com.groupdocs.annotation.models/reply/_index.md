---
title: "回复"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "表示注释回复。"
type: docs
weight: 14
url: /zh/java/com.groupdocs.annotation.models/reply/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable
```
public class Reply implements System.ICloneable, Cloneable
```

表示注释回复。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [Reply()](#Reply--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getId()](#getId--) | 回复 ID |
| [setId(int value)](#setId-int-) | 回复 ID |
| [getUser()](#getUser--) | 回复创建者 |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | 回复创建者 |
| [getComment()](#getComment--) | 回复评论 |
| [setComment(String value)](#setComment-java.lang.String-) | 回复评论 |
| [getRepliedOn()](#getRepliedOn--) | 回复创建日期 |
| [setRepliedOn(Date value)](#setRepliedOn-java.util.Date-) | 回复创建日期 |
| [getParentReply()](#getParentReply--) | 父级回复 |
| [setParentReply(Reply value)](#setParentReply-com.groupdocs.annotation.models.Reply-) | 父级回复 |
| [deepClone()](#deepClone--) | 返回具有相同值的新实例 |
| [clone()](#clone--) |  |
| [toString()](#toString--) |  |
### Reply() {#Reply--}
```
public Reply()
```


### getId() {#getId--}
```
public final int getId()
```


回复 ID

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


回复 ID

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


回复创建者

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


回复创建者

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### getComment() {#getComment--}
```
public final String getComment()
```


回复评论

**Returns:**
java.lang.String -
### setComment(String value) {#setComment-java.lang.String-}
```
public final void setComment(String value)
```


回复评论

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.lang.String |  |

### getRepliedOn() {#getRepliedOn--}
```
public final Date getRepliedOn()
```


回复创建日期

**Returns:**
java.util.Date -
### setRepliedOn(Date value) {#setRepliedOn-java.util.Date-}
```
public final void setRepliedOn(Date value)
```


回复创建日期

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | java.util.Date |  |

### getParentReply() {#getParentReply--}
```
public final Reply getParentReply()
```


父级回复

**Returns:**
[Reply](../../com.groupdocs.annotation.models/reply) - 
### setParentReply(Reply value) {#setParentReply-com.groupdocs.annotation.models.Reply-}
```
public final void setParentReply(Reply value)
```


父级回复

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [Reply](../../com.groupdocs.annotation.models/reply) |  |

### deepClone() {#deepClone--}
```
public final Object deepClone()
```


返回具有相同值的新实例

**Returns:**
java.lang.Object -
### clone() {#clone--}
```
public Object clone()
```




**Returns:**
java.lang.Object
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
