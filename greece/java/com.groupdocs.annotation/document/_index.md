---
title: "Έγγραφο"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αντιπροσωπεύει τις ιδιότητες του εγγράφου"
type: docs
weight: 12
url: /el/java/com.groupdocs.annotation/document/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.io.Closeable
```
public class Document implements Closeable
```

Αντιπροσωπεύει τις ιδιότητες του εγγράφου
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [Document(InputStream stream)](#Document-java.io.InputStream-) | Αρχικοποιεί νέα παρουσία της κλάσης [Document](../../com.groupdocs.annotation/document). |
| [Document(InputStream stream, String password)](#Document-java.io.InputStream-java.lang.String-) | Αρχικοποιεί νέα παρουσία της κλάσης [Document](../../com.groupdocs.annotation/document). |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [setCache(ICache value)](#setCache-com.groupdocs.annotation.cache.ICache-) |  |
| [getName()](#getName--) | Όνομα εγγράφου |
| [setName(String value)](#setName-java.lang.String-) | Όνομα εγγράφου |
| [getStreamSize()](#getStreamSize--) | Μέγεθος εγγράφου |
| [createStream()](#createStream--) | Δημιουργεί ροή εισόδου εγγράφου |
| [getPassword()](#getPassword--) | Κωδικός πρόσβασης εγγράφου |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [getRotation()](#getRotation--) | Περιστροφή εγγράφου |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Περιστροφή εγγράφου |
| [getProcessPages()](#getProcessPages--) | Σελίδες εγγράφου |
| [setProcessPages(int value)](#setProcessPages-int-) | Σελίδες εγγράφου |
| [generatePreview(PreviewOptions previewOptions)](#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-) | Δημιουργεί προεπισκόπηση σελίδων εγγράφου. |
| [getDocumentInfo()](#getDocumentInfo--) | Λαμβάνει πληροφορίες σχετικά με το έγγραφο - τύπο εγγράφου και μέγεθος, αριθμό σελίδων κ.λπ. |
| [close()](#close--) |  |
| [addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)](#addImageToDocument-java.lang.String-java.lang.String-int-int-) | Αλλάξτε την ποιότητα της εικόνας και προσθέστε εικόνα στο έγγραφο |
### Document(InputStream stream) {#Document-java.io.InputStream-}
```
public Document(InputStream stream)
```


Αρχικοποιεί νέα παρουσία της κλάσης [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ροή | java.io.InputStream | Η ροή του εγγράφου. |

### Document(InputStream stream, String password) {#Document-java.io.InputStream-java.lang.String-}
```
public Document(InputStream stream, String password)
```


Αρχικοποιεί νέα παρουσία της κλάσης [Document](../../com.groupdocs.annotation/document).

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ροή | java.io.InputStream | Η ροή του εγγράφου. |
| κωδικός πρόσβασης | java.lang.String | Ο κωδικός πρόσβασης του εγγράφου. |

### setCache(ICache value) {#setCache-com.groupdocs.annotation.cache.ICache-}
```
public final void setCache(ICache value)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [ICache](../../com.groupdocs.annotation.cache/icache) |  |

### getName() {#getName--}
```
public final String getName()
```


Όνομα εγγράφου

**Returns:**
java.lang.String -
### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Όνομα εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getStreamSize() {#getStreamSize--}
```
public final long getStreamSize()
```


Μέγεθος εγγράφου

**Returns:**
long -
### createStream() {#createStream--}
```
public final InputStream createStream()
```


Δημιουργεί ροή εισόδου εγγράφου

**Returns:**
java.io.InputStream
### getPassword() {#getPassword--}
```
public final String getPassword()
```


Κωδικός πρόσβασης εγγράφου

**Returns:**
java.lang.String
### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Περιστροφή εγγράφου

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Περιστροφή εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Σελίδες εγγράφου

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Σελίδες εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### generatePreview(PreviewOptions previewOptions) {#generatePreview-com.groupdocs.annotation.options.pagepreview.PreviewOptions-}
```
public final void generatePreview(PreviewOptions previewOptions)
```


Δημιουργεί προεπισκόπηση σελίδων εγγράφου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| previewOptions | [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions) | Οι επιλογές προεπισκόπησης του εγγράφου |

### getDocumentInfo() {#getDocumentInfo--}
```
public final IDocumentInfo getDocumentInfo()
```


Λαμβάνει πληροφορίες σχετικά με το έγγραφο - τύπο εγγράφου και μέγεθος, αριθμό σελίδων κ.λπ.

**Returns:**
[IDocumentInfo](../../com.groupdocs.annotation/idocumentinfo) - 
### close() {#close--}
```
public void close()
```




### addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality) {#addImageToDocument-java.lang.String-java.lang.String-int-int-}
```
public void addImageToDocument(String dataDir, String jpgFileName, int pageNumber, int imageQuality)
```


Αλλάξτε την ποιότητα της εικόνας και προσθέστε εικόνα στο έγγραφο

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| dataDir | java.lang.String | Καθορίστε τη διαδρομή του εισερχόμενου αρχείου PDF |
| jpgFileName | java.lang.String | Η διαδρομή του αρχείου JPG |
| pageNumber | int | Σελίδα όπου θα εισαχθεί η εικόνα |
| imageQuality | int | Ορίστε την ποιότητα της εικόνας από 1 έως 100, \"1\" - είναι η μικρότερη ανάλυση, \"100\" - είναι η μεγαλύτερη |

