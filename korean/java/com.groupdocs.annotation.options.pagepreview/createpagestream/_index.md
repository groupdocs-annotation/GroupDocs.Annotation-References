---
title: "CreatePageStream"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "출력 페이지 미리보기 스트림을 생성하는 메서드를 정의하는 대리자입니다."
type: docs
weight: 10
url: /ko/java/com.groupdocs.annotation.options.pagepreview/createpagestream/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.Delegate, com.aspose.ms.System.MulticastDelegate
```
public abstract class CreatePageStream extends System.MulticastDelegate
```

출력 페이지 미리보기 스트림을 생성하는 메서드를 정의하는 대리자입니다.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [CreatePageStream()](#CreatePageStream--) |  |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [invoke(int pageNumber)](#invoke-int-) |  |
| [beginInvoke(int pageNumber, System.AsyncCallback callback, Object state)](#beginInvoke-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) |  |
| [endInvoke(System.IAsyncResult result)](#endInvoke-com.aspose.ms.System.IAsyncResult-) |  |
### CreatePageStream() {#CreatePageStream--}
```
public CreatePageStream()
```


### invoke(int pageNumber) {#invoke-int-}
```
public abstract OutputStream invoke(int pageNumber)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| pageNumber | int |  |

**Returns:**
java.io.OutputStream
### beginInvoke(int pageNumber, System.AsyncCallback callback, Object state) {#beginInvoke-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginInvoke(int pageNumber, System.AsyncCallback callback, Object state)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| pageNumber | int |  |
| callback | com.aspose.ms.System.AsyncCallback |  |
| state | java.lang.Object |  |

**Returns:**
com.aspose.ms.System.IAsyncResult
### endInvoke(System.IAsyncResult result) {#endInvoke-com.aspose.ms.System.IAsyncResult-}
```
public final OutputStream endInvoke(System.IAsyncResult result)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| result | com.aspose.ms.System.IAsyncResult |  |

**Returns:**
java.io.OutputStream
