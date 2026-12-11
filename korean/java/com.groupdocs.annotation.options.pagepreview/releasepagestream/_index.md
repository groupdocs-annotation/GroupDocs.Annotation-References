---
title: "ReleasePageStream"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "출력 페이지 미리보기 스트림을 해제하는 메서드를 정의하는 대리자입니다."
type: docs
weight: 12
url: /ko/java/com.groupdocs.annotation.options.pagepreview/releasepagestream/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.Delegate, com.aspose.ms.System.MulticastDelegate
```
public abstract class ReleasePageStream extends System.MulticastDelegate
```

출력 페이지 미리보기 스트림을 해제하는 메서드를 정의하는 대리자입니다.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [ReleasePageStream()](#ReleasePageStream--) |  |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [invoke(int pageNumber, OutputStream pageStream)](#invoke-int-java.io.OutputStream-) |  |
| [beginInvoke(int pageNumber, OutputStream pageStream, System.AsyncCallback callback, Object state)](#beginInvoke-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-) |  |
| [endInvoke(System.IAsyncResult result)](#endInvoke-com.aspose.ms.System.IAsyncResult-) |  |
### ReleasePageStream() {#ReleasePageStream--}
```
public ReleasePageStream()
```


### invoke(int pageNumber, OutputStream pageStream) {#invoke-int-java.io.OutputStream-}
```
public abstract void invoke(int pageNumber, OutputStream pageStream)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| pageNumber | int |  |
| pageStream | java.io.OutputStream |  |

### beginInvoke(int pageNumber, OutputStream pageStream, System.AsyncCallback callback, Object state) {#beginInvoke-int-java.io.OutputStream-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginInvoke(int pageNumber, OutputStream pageStream, System.AsyncCallback callback, Object state)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| pageNumber | int |  |
| pageStream | java.io.OutputStream |  |
| callback | com.aspose.ms.System.AsyncCallback |  |
| state | java.lang.Object |  |

**Returns:**
com.aspose.ms.System.IAsyncResult
### endInvoke(System.IAsyncResult result) {#endInvoke-com.aspose.ms.System.IAsyncResult-}
```
public final void endInvoke(System.IAsyncResult result)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| result | com.aspose.ms.System.IAsyncResult |  |

