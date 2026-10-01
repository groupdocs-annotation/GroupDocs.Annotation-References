---
title: "PreviewOptions"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "문서 미리보기 옵션을 나타냅니다."
type: docs
weight: 11
url: /ko/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

문서 미리보기 옵션을 나타냅니다.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | 새 인스턴스를 초기화합니다 [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) 클래스. |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | 새 인스턴스를 초기화합니다 [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | 출력 페이지 미리보기 스트림을 생성하는 메서드를 정의하는 대리자. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | 출력 페이지 미리보기 스트림을 생성하는 메서드를 정의하는 대리자. |
| [getReleasePageStream()](#getReleasePageStream--) | 출력 페이지 미리보기 스트림을 제거하는 메서드를 정의하는 대리자 |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | 출력 페이지 미리보기 스트림을 제거하는 메서드를 정의하는 대리자 |
| [getWidth()](#getWidth--) | 페이지 미리보기 너비. |
| [setWidth(int value)](#setWidth-int-) | 페이지 미리보기 너비. |
| [getHeight()](#getHeight--) | 페이지 미리보기 높이. |
| [setHeight(int value)](#setHeight-int-) | 페이지 미리보기 높이. |
| [getPageNumbers()](#getPageNumbers--) | 미리보기될 페이지 번호. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | 미리보기될 페이지 번호. |
| [getPreviewFormat()](#getPreviewFormat--) | 미리보기 이미지 형식. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | 미리보기 이미지 형식. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | 미리보기에서 주석이 생성되는지 여부를 제어하는 속성. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | 미리보기에서 주석이 생성되는지 여부를 제어하는 속성. |
| [getRenderAnnotations()](#getRenderAnnotations--) | 미리보기에서 주석이 생성되는지 여부를 제어하는 속성. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | 미리보기에서 주석이 생성되는지 여부를 제어하는 속성. |
| [getWorksheetColumns()](#getWorksheetColumns--) | 생성할 워크시트 열. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | 생성할 워크시트 열. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


새 인스턴스를 초기화합니다 [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) 클래스.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | 출력 페이지 미리보기 스트림을 생성하는 메서드를 정의하는 대리자. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


새 인스턴스를 초기화합니다 [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) 클래스.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | 출력 페이지 미리보기 스트림을 생성하는 메서드를 정의하는 대리자. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | 출력 페이지 미리보기 스트림을 해제하는 메서드를 정의하는 대리자. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


출력 페이지 미리보기 스트림을 생성하는 메서드를 정의하는 대리자.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


출력 페이지 미리보기 스트림을 생성하는 메서드를 정의하는 대리자.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


출력 페이지 미리보기 스트림을 제거하는 메서드를 정의하는 대리자

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


출력 페이지 미리보기 스트림을 제거하는 메서드를 정의하는 대리자

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


페이지 미리보기 너비.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


페이지 미리보기 너비.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


페이지 미리보기 높이.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


페이지 미리보기 높이.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


미리보기될 페이지 번호.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


미리보기될 페이지 번호.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


미리보기 이미지 형식.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


미리보기 이미지 형식.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### getResolution() {#getResolution--}
```
public int getResolution()
```




**Returns:**
int
### setResolution(int value) {#setResolution-int-}
```
public void setResolution(int value)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


미리보기에서 주석이 생성되는지 여부를 제어하는 속성. 기본 상태 - true. 현재 MS Word 문서에서만 지원됩니다.

**Returns:**
boolean -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


미리보기에서 주석이 생성되는지 여부를 제어하는 속성. 기본 상태 - true. 현재 MS Word 문서에서만 지원됩니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


미리보기에서 주석이 생성되는지 여부를 제어하는 속성. 기본 상태 - true.

**Returns:**
boolean -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


미리보기에서 주석이 생성되는지 여부를 제어하는 속성. 기본 상태 - true.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


생성할 워크시트 열. 지정된 순서대로 생성됩니다.

**Returns:**
java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> -
### getWorksheetColumnsInternal() {#getWorksheetColumnsInternal--}
```
public System.Collections.Generic.List<WorksheetColumnsRange> getWorksheetColumnsInternal()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange>
### setWorksheetColumns(List<WorksheetColumnsRange> value) {#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public final void setWorksheetColumns(List<WorksheetColumnsRange> value)
```


생성할 워크시트 열. 지정된 순서대로 생성됩니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 값 | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

