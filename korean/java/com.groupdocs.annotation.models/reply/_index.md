---
title: "답글"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "주석 회신을 나타냅니다."
type: docs
weight: 14
url: /ko/java/com.groupdocs.annotation.models/reply/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable
```
public class Reply implements System.ICloneable, Cloneable
```

주석 회신을 나타냅니다.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [Reply()](#Reply--) |  |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getId()](#getId--) | 답글 ID |
| [setId(int value)](#setId-int-) | 답글 ID |
| [getUser()](#getUser--) | 답글 작성자 |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | 답글 작성자 |
| [getComment()](#getComment--) | 답글 댓글 |
| [setComment(String value)](#setComment-java.lang.String-) | 답글 댓글 |
| [getRepliedOn()](#getRepliedOn--) | 답글 생성 날짜 |
| [setRepliedOn(Date value)](#setRepliedOn-java.util.Date-) | 답글 생성 날짜 |
| [getParentReply()](#getParentReply--) | 부모 회신 |
| [setParentReply(Reply value)](#setParentReply-com.groupdocs.annotation.models.Reply-) | 부모 회신 |
| [deepClone()](#deepClone--) | 동일한 값을 가진 새 인스턴스를 반환합니다 |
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


답글 ID

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


답글 ID

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


답글 작성자

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


답글 작성자

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### getComment() {#getComment--}
```
public final String getComment()
```


답글 댓글

**Returns:**
java.lang.String -
### setComment(String value) {#setComment-java.lang.String-}
```
public final void setComment(String value)
```


답글 댓글

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.lang.String |  |

### getRepliedOn() {#getRepliedOn--}
```
public final Date getRepliedOn()
```


답글 생성 날짜

**Returns:**
java.util.Date -
### setRepliedOn(Date value) {#setRepliedOn-java.util.Date-}
```
public final void setRepliedOn(Date value)
```


답글 생성 날짜

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.util.Date |  |

### getParentReply() {#getParentReply--}
```
public final Reply getParentReply()
```


부모 회신

**Returns:**
[Reply](../../com.groupdocs.annotation.models/reply) - 
### setParentReply(Reply value) {#setParentReply-com.groupdocs.annotation.models.Reply-}
```
public final void setParentReply(Reply value)
```


부모 회신

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| value | [Reply](../../com.groupdocs.annotation.models/reply) |  |

### deepClone() {#deepClone--}
```
public final Object deepClone()
```


동일한 값을 가진 새 인스턴스를 반환합니다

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
