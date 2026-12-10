---
title: "PreviewOptions"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل خيارات معاينة المستند."
type: docs
weight: 11
url: /ar/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

يمثل خيارات معاينة المستند.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | يُنشئ مثلاً جديدًا من الفئة [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | يُنشئ مثلاً جديدًا من الفئة [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | المندوب الذي يحدد طريقة لإنشاء تدفق معاينة صفحة الإخراج. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | المندوب الذي يحدد طريقة لإنشاء تدفق معاينة صفحة الإخراج. |
| [getReleasePageStream()](#getReleasePageStream--) | المندوب الذي يحدد طريقة لإزالة تدفق معاينة صفحة الإخراج |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | المندوب الذي يحدد طريقة لإزالة تدفق معاينة صفحة الإخراج |
| [getWidth()](#getWidth--) | عرض معاينة الصفحة. |
| [setWidth(int value)](#setWidth-int-) | عرض معاينة الصفحة. |
| [getHeight()](#getHeight--) | ارتفاع معاينة الصفحة. |
| [setHeight(int value)](#setHeight-int-) | ارتفاع معاينة الصفحة. |
| [getPageNumbers()](#getPageNumbers--) | أرقام الصفحات التي سيتم معاينتها. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | أرقام الصفحات التي سيتم معاينتها. |
| [getPreviewFormat()](#getPreviewFormat--) | تنسيق صورة المعاينة. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | تنسيق صورة المعاينة. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | الخاصية التي تتحكم فيما إذا كانت التعليقات ستُنشأ في المعاينة. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | الخاصية التي تتحكم فيما إذا كانت التعليقات ستُنشأ في المعاينة. |
| [getRenderAnnotations()](#getRenderAnnotations--) | الخاصية التي تتحكم فيما إذا كانت التعليقات التوضيحية ستُنشأ في المعاينة. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | الخاصية التي تتحكم فيما إذا كانت التعليقات التوضيحية ستُنشأ في المعاينة. |
| [getWorksheetColumns()](#getWorksheetColumns--) | أعمدة ورقة العمل التي سيتم إنشاؤها. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | أعمدة ورقة العمل التي سيتم إنشاؤها. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


يُنشئ مثلاً جديدًا من الفئة [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | المندوب الذي يحدد طريقة لإنشاء تدفق معاينة صفحة الإخراج. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


يُنشئ مثلاً جديدًا من الفئة [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | المندوب الذي يحدد طريقة لإنشاء تدفق معاينة صفحة الإخراج. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | المندوب الذي يحدد طريقة لإصدار تدفق معاينة صفحة الإخراج. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


المندوب الذي يحدد طريقة لإنشاء تدفق معاينة صفحة الإخراج.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


المندوب الذي يحدد طريقة لإنشاء تدفق معاينة صفحة الإخراج.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


المندوب الذي يحدد طريقة لإزالة تدفق معاينة صفحة الإخراج

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


المندوب الذي يحدد طريقة لإزالة تدفق معاينة صفحة الإخراج

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


عرض معاينة الصفحة.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


عرض معاينة الصفحة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


ارتفاع معاينة الصفحة.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


ارتفاع معاينة الصفحة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


أرقام الصفحات التي سيتم معاينتها.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


أرقام الصفحات التي سيتم معاينتها.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


تنسيق صورة المعاينة.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


تنسيق صورة المعاينة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | int |  |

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
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


الخاصية التي تتحكم فيما إذا كانت التعليقات ستُنشأ في المعاينة. الحالة الافتراضية - true. الآن مدعومة فقط في مستندات MS Word

**Returns:**
boolean -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


الخاصية التي تتحكم فيما إذا كانت التعليقات ستُنشأ في المعاينة. الحالة الافتراضية - true. الآن مدعومة فقط في مستندات MS Word

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


الخاصية التي تتحكم فيما إذا كانت التعليقات التوضيحية ستُنشأ في المعاينة. الحالة الافتراضية - true.

**Returns:**
boolean -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


الخاصية التي تتحكم فيما إذا كانت التعليقات التوضيحية ستُنشأ في المعاينة. الحالة الافتراضية - true.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


أعمدة ورقة العمل التي سيتم إنشاؤها. يتم التوليد وفق الترتيب المحدد.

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


أعمدة ورقة العمل التي سيتم إنشاؤها. يتم التوليد وفق الترتيب المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| قيمة | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

