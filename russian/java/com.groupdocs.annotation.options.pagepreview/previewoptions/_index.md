---
title: "PreviewOptions"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Представляет параметры предварительного просмотра документа."
type: docs
weight: 11
url: /ru/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

Представляет параметры предварительного просмотра документа.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Инициализирует новый экземпляр класса [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Инициализирует новый экземпляр класса [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
## Методы

| Метод | Описание |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | Делегат, определяющий метод для создания выходного потока предварительного просмотра страницы. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Делегат, определяющий метод для создания выходного потока предварительного просмотра страницы. |
| [getReleasePageStream()](#getReleasePageStream--) | Делегат, определяющий метод для удаления выходного потока предварительного просмотра страницы. |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Делегат, определяющий метод для удаления выходного потока предварительного просмотра страницы. |
| [getWidth()](#getWidth--) | Ширина предварительного просмотра страницы. |
| [setWidth(int value)](#setWidth-int-) | Ширина предварительного просмотра страницы. |
| [getHeight()](#getHeight--) | Высота предварительного просмотра страницы. |
| [setHeight(int value)](#setHeight-int-) | Высота предварительного просмотра страницы. |
| [getPageNumbers()](#getPageNumbers--) | Номера страниц, которые будут предварительно просмотрены. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | Номера страниц, которые будут предварительно просмотрены. |
| [getPreviewFormat()](#getPreviewFormat--) | Формат изображения предварительного просмотра. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | Формат изображения предварительного просмотра. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | Свойство, определяющее, будут ли комментарии генерироваться в предварительном просмотре. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | Свойство, определяющее, будут ли комментарии генерироваться в предварительном просмотре. |
| [getRenderAnnotations()](#getRenderAnnotations--) | Свойство, определяющее, будут ли аннотации генерироваться в предварительном просмотре. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | Свойство, определяющее, будут ли аннотации генерироваться в предварительном просмотре. |
| [getWorksheetColumns()](#getWorksheetColumns--) | Колонки листа для генерации. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | Колонки листа для генерации. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


Инициализирует новый экземпляр класса [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Делегат, определяющий метод для создания выходного потока предварительного просмотра страницы. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


Инициализирует новый экземпляр класса [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Делегат, определяющий метод для создания выходного потока предварительного просмотра страницы. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | Делегат, определяющий метод для освобождения выходного потока предварительного просмотра страницы. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


Делегат, определяющий метод для создания выходного потока предварительного просмотра страницы.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


Делегат, определяющий метод для создания выходного потока предварительного просмотра страницы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


Делегат, определяющий метод для удаления выходного потока предварительного просмотра страницы.

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


Делегат, определяющий метод для удаления выходного потока предварительного просмотра страницы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Ширина предварительного просмотра страницы.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Ширина предварительного просмотра страницы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Высота предварительного просмотра страницы.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Высота предварительного просмотра страницы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


Номера страниц, которые будут предварительно просмотрены.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


Номера страниц, которые будут предварительно просмотрены.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


Формат изображения предварительного просмотра.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


Формат изображения предварительного просмотра.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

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
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


Свойство, определяющее, будут ли комментарии генерироваться в предварительном просмотре. Значение по умолчанию — true. Сейчас поддерживается только в документах MS Word.

**Returns:**
boolean -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


Свойство, определяющее, будут ли комментарии генерироваться в предварительном просмотре. Значение по умолчанию — true. Сейчас поддерживается только в документах MS Word.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


Свойство, определяющее, будут ли аннотации генерироваться в предварительном просмотре. Значение по умолчанию — true.

**Returns:**
boolean -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


Свойство, определяющее, будут ли аннотации генерироваться в предварительном просмотре. Значение по умолчанию — true.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


Колонки листа для генерации. Генерация происходит в указанном порядке.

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


Колонки листа для генерации. Генерация происходит в указанном порядке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

