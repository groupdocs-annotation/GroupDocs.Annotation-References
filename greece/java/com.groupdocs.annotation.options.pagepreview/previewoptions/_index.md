---
title: "PreviewOptions"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αναπαριστά τις επιλογές προεπισκόπησης εγγράφου."
type: docs
weight: 11
url: /el/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

Αναπαριστά τις επιλογές προεπισκόπησης εγγράφου.
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Αρχικοποιεί μια νέα παρουσία της κλάσης [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Αρχικοποιεί μια νέα παρουσία της κλάσης [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | Delegate που ορίζει τη μέθοδο για τη δημιουργία ροής προεπισκόπησης εξόδου σελίδας. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Delegate που ορίζει τη μέθοδο για τη δημιουργία ροής προεπισκόπησης εξόδου σελίδας. |
| [getReleasePageStream()](#getReleasePageStream--) | Delegate που ορίζει τη μέθοδο για την αφαίρεση ροής προεπισκόπησης εξόδου σελίδας. |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Delegate που ορίζει τη μέθοδο για την αφαίρεση ροής προεπισκόπησης εξόδου σελίδας. |
| [getWidth()](#getWidth--) | Πλάτος προεπισκόπησης σελίδας. |
| [setWidth(int value)](#setWidth-int-) | Πλάτος προεπισκόπησης σελίδας. |
| [getHeight()](#getHeight--) | Ύψος προεπισκόπησης σελίδας. |
| [setHeight(int value)](#setHeight-int-) | Ύψος προεπισκόπησης σελίδας. |
| [getPageNumbers()](#getPageNumbers--) | Αριθμοί σελίδων που θα προεπισκοπηθούν. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | Αριθμοί σελίδων που θα προεπισκοπηθούν. |
| [getPreviewFormat()](#getPreviewFormat--) | Μορφή εικόνας προεπισκόπησης. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | Μορφή εικόνας προεπισκόπησης. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | Η ιδιότητα που ελέγχει εάν τα σχόλια θα δημιουργηθούν στην προεπισκόπηση. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | Η ιδιότητα που ελέγχει εάν τα σχόλια θα δημιουργηθούν στην προεπισκόπηση. |
| [getRenderAnnotations()](#getRenderAnnotations--) | Η ιδιότητα που ελέγχει εάν οι σημειώσεις θα δημιουργηθούν στην προεπισκόπηση. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | Η ιδιότητα που ελέγχει εάν οι σημειώσεις θα δημιουργηθούν στην προεπισκόπηση. |
| [getWorksheetColumns()](#getWorksheetColumns--) | Στήλες φύλλου εργασίας για δημιουργία. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | Στήλες φύλλου εργασίας για δημιουργία. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


Αρχικοποιεί μια νέα παρουσία της κλάσης [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegate που ορίζει τη μέθοδο για τη δημιουργία ροής προεπισκόπησης εξόδου σελίδας. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


Αρχικοποιεί μια νέα παρουσία της κλάσης [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Delegate που ορίζει τη μέθοδο για τη δημιουργία ροής προεπισκόπησης εξόδου σελίδας. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | Delegate που ορίζει τη μέθοδο για την απελευθέρωση ροής προεπισκόπησης εξόδου σελίδας. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


Delegate που ορίζει τη μέθοδο για τη δημιουργία ροής προεπισκόπησης εξόδου σελίδας.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


Delegate που ορίζει τη μέθοδο για τη δημιουργία ροής προεπισκόπησης εξόδου σελίδας.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


Delegate που ορίζει τη μέθοδο για την αφαίρεση ροής προεπισκόπησης εξόδου σελίδας.

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


Delegate που ορίζει τη μέθοδο για την αφαίρεση ροής προεπισκόπησης εξόδου σελίδας.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Πλάτος προεπισκόπησης σελίδας.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Πλάτος προεπισκόπησης σελίδας.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Ύψος προεπισκόπησης σελίδας.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Ύψος προεπισκόπησης σελίδας.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


Αριθμοί σελίδων που θα προεπισκοπηθούν.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


Αριθμοί σελίδων που θα προεπισκοπηθούν.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


Μορφή εικόνας προεπισκόπησης.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


Μορφή εικόνας προεπισκόπησης.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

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
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


Η ιδιότητα που ελέγχει εάν τα σχόλια θα δημιουργηθούν στην προεπισκόπηση. Προεπιλεγμένη κατάσταση - true. Τώρα υποστηρίζεται μόνο σε έγγραφο MS Word.

**Returns:**
boolean -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


Η ιδιότητα που ελέγχει εάν τα σχόλια θα δημιουργηθούν στην προεπισκόπηση. Προεπιλεγμένη κατάσταση - true. Τώρα υποστηρίζεται μόνο σε έγγραφο MS Word.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


Η ιδιότητα που ελέγχει εάν οι σημειώσεις θα δημιουργηθούν στην προεπισκόπηση. Προεπιλεγμένη κατάσταση - true.

**Returns:**
boolean -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


Η ιδιότητα που ελέγχει εάν οι σημειώσεις θα δημιουργηθούν στην προεπισκόπηση. Προεπιλεγμένη κατάσταση - true.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


Στήλες φύλλου εργασίας για δημιουργία. Η δημιουργία προχωρά με τη συγκεκριμένη σειρά.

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


Στήλες φύλλου εργασίας για δημιουργία. Η δημιουργία προχωρά με τη συγκεκριμένη σειρά.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

